# Burp Suite Community Edition：Web 滲透測試實戰操作講義

> 版本：2026-11-23｜語言：繁體中文｜平台：macOS / Burp Suite Community Edition  
> 教學案例：[PortSwigger — Basic SSRF against another back-end system](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-backend-system)  
> 已驗證案例：2026-11-23 在指定 Lab 找到 `192.168.0.190:8080` 管理頁面，並完成 `carlos` 刪除操作；這個 IP **只屬於該次 Lab Instance**，其他 Instance 需重新探測。  
> 適用範圍：僅自己的、取得明確授權的系統，以及 PortSwigger 明確指定的 Lab 目標。禁止把練習用的掃描方式移用到未授權網段。

## 學習目標

完成這份講義後，應能：

1. 解釋 **Browser → Burp Proxy → Web App → Internal Service** 的 HTTP 路徑。
2. 從 **Proxy / HTTP history** 找到真正送出的 Request，送往 **Repeater** 或 **Intruder**。
3. 在 **Repeater** 修改、重送並解析單一 HTTP Request。
4. 在 **Intruder** 設定 `Sniper`、`Numbers`、Payload Position，理解 255 次請求如何生成。
5. 用 **Status / Length / Response Body** 分辨正常回應、錯誤頁、內部管理服務。
6. 正確處理 Burp Community 速率限制、`HTTP/2`、`302`、`Content-Length`、Target 設定，以及 Session Cookie。
7. 根據證據撰寫可重現的 Pentest 紀錄，而不是只截圖顯示 Solved。

---

## 1. 工具定位：Burp 各分頁負責什麼？

| 工具 | 主要職責 | 本次 Lab 的使用時機 |
|---|---|---|
| **Proxy → Intercept** | 暫停／修改經過 Proxy 的 HTTP 訊息 | 初次觀察 Check stock POST |
| **Proxy → HTTP history** | 紀錄已經過 Burp 的 Request/Response | 找出 `POST /product/stock` |
| **Repeater** | 手動修改並重送單一 Request | 驗證候選 IP、完成最後操作 |
| **Intruder** | 對指定位置批次替換 Payload | 枚舉 `192.168.0.1–255` |
| **Target → Site map** | 檢視網站結構、範圍 | 限定 Lab Domain |
| **Decoder** | 編碼／解碼字串 | 檢查 URL Encoding |
| **Comparer** | 比較兩筆訊息差異 | 比較 `500` 與 `200` 回應 |
| **Logger** | 綜合追蹤 Burp 產生的 HTTP 請求 | 除錯與留存證據 |

**核心區分：**

- `Proxy` 是攔截及觀察管線；不是所有 Request 都要在 Intercept 中修改。
- `Repeater` 是手動驗證，不是批次掃描工具。
- `Intruder` 是批次替換輸入值；並非提供更高的網路權限。
- Burp 直接連線的 **Target** 與 SSRF 表單裡的 **內層 URL** 必須分開理解。

## 2. 安裝與安全設定

官方免費版：https://portswigger.net/burp/communitydownload

1. 下載對應 macOS 安裝版本，啟動 Burp。
2. 選擇 `Temporary project`（初學練習即可；結束後不會保留完整專案設定）。
3. 使用預設設定啟動。
4. 前往 `Proxy`，選 **Open browser** 開啟 Burp 內建瀏覽器。
5. **在 Burp 內建瀏覽器開啟目標 Lab**，再點擊商品的 `Check stock`。
6. 如瀏覽器停在載入中，檢查 `Proxy → Intercept`：可設為 `Intercept off` 讓請求繼續流動，仍會被記錄到 HTTP history。
7. 在 Target / Scope（視版本界面）加入本次 Academy Instance；只對該 Lab Host 操作。

> Burp 內建瀏覽器通常已配置代理與 HTTPS 憑證。若使用自己的 Chrome，則還需要手動設定 Proxy 和 Burp CA 憑證；初學階段建議先用內建瀏覽器。

### 2.1 如何避免 Session 外洩

- 截圖或公開 Markdown 時，用 `Cookie: session=<REDACTED>`。
- 不要將整份 Request 直接提交到 GitHub。
- 使用短效 Lab Cookie，若失效就重新從自己的 Lab Browser 取得。
- 不要把 PortSwigger Academy 帳號密碼放進測試程式。

## 3. Request 是怎麼經過 Burp 的？

```mermaid
sequenceDiagram
    participant B as Burp Browser
    participant P as Burp Proxy
    participant A as Academy Web App
    participant I as Internal Admin Service
    B->>P: POST /product/stock
    P->>A: 轉送同一個 HTTP Request
    A->>I: GET http://192.168.0.X:8080/admin
    I-->>A: HTTP / HTML（或連線錯誤）
    A-->>P: HTTP Response
    P-->>B: 顯示結果
```

**特別注意**：Burp Intruder 直接對 Academy 網站發出外層 Request，並不是 Burp 從你的 Mac 直接連線到 `192.168.0.X`。

### 3.1 外層 vs 內層：這題最容易搞錯的地方

```text
外層 Burp Target：
https://<YOUR-LAB-ID>.web-security-academy.net

外層 Request：
POST /product/stock

內層 stockApi：
http://192.168.0.190:8080/admin
```

| 欄位 | 所在位置 | 意義 |
|---|---|---|
| `Target` | Burp 上方 Host/URL | **Burp 要連線的 Academy 網站** |
| `Host` | HTTP Request Header | Academy 的 Host |
| `POST /product/stock` | HTTP Request Line | Academy 提供的庫存功能 |
| `stockApi` | Request Body | 要由 **Academy 後端**代為訪問的 URL |
| `192.168.0.190:8080` | `stockApi` 的 URL 中 | 僅該次 Lab 發現的內部服務，非你的 Mac IP |

如果把 Burp `Target` 改成 `http://localhost:80`，Burp 會改向**你的 Mac 本機**送出請求，完全不是原 Lab 的 SSRF 流程。

## 4. Proxy → HTTP history：找到真正的 POST

1. 在 Burp 內建瀏覽器打開新的 SSRF Lab Instance。
2. 打開產品頁 `product?productId=2`（產品編號不重要）。
3. 點 `Check stock`。
4. Burp 主界面 `Proxy → HTTP history`。
5. 用 Path/Method/Host 篩選或手動找到 `POST /product/stock`。
6. 選取該筆，檢視 Request 和 Response。
7. 右鍵 `Send to Intruder` 或 `Send to Repeater`。

例如原始請求的精簡形式：

```http
POST /product/stock HTTP/2
Host: <YOUR-LAB-ID>.web-security-academy.net
Cookie: session=<REDACTED>
Content-Type: application/x-www-form-urlencoded

stockApi=http://stock.example.internal/check?productId=2
```

> 範例 `stock.example.internal` 是示意名稱，不是這個 Lab 的實際後端服務位址。

**原始 Capture 可保留 Header**；不要直接照抄瀏覽器的全部 Headers 當必要條件。真正關鍵是 Host、必要 Cookie（如果伺服器要求）、Content-Type 與 Body。

## 5. Repeater：單一請求驗證

1. HTTP history 選一筆 `POST /product/stock`。
2. 右鍵 → **Send to Repeater**。
3. 進入 **Repeater** 新分頁。
4. 確認右上 **Target** 為 `https://<YOUR-LAB-ID>.web-security-academy.net`。
5. 修改 Body 的 `stockApi`，按左上 **Send**。
6. 查看右側 `Response`，包含狀態碼、Header、Body。
7. 依需求持續修改並再送；每次都記錄差異。

例如驗證已知內部管理位置：

```http
POST /product/stock HTTP/2
Host: <YOUR-LAB-ID>.web-security-academy.net
Cookie: session=<REDACTED>
Content-Type: application/x-www-form-urlencoded

stockApi=http://192.168.0.190:8080/admin
```

> `192.168.0.190` 是本次已完成的 Lab 的實際發現值；其他 Lab Instance 不保證相同。

### 5.1 Repeater 常見誤區

- **不是在 Response Editor 改 URL**：要改的是左側 Request Body。
- **不是只看 `200`**：要看 Response Body 是否出現 Admin HTML。
- **不是開啟 HTTP Redirect 就一定更好**：SSRF Lab 回傳的 `Location` 可能是內網位置，應先保留原始 `302` 作證據，避免把 Browser/Burp 自動導向不需要訪問的內部網址。

## 6. Intruder：批次枚舉 Lab 指定網段

這一節專門對應官方已明確授權的題目：`192.168.0.X:8080/admin`，只探測 `X=1–255`。

### 6.1 配置攻擊 Request

1. 從 HTTP history 將該筆 Request **Send to Intruder**。
2. 確認上方 `Target` 還是 `https://<YOUR-LAB-ID>.web-security-academy.net`。
3. `Attack type` 選 **Sniper attack**。
4. 在 Request Body 改成下面文字（**只有一個** `stockApi=`）：

```text
stockApi=http://192.168.0.1:8080/admin
```

5. 只用滑鼠反白最後一段 IP 的 `1`。
6. 點 **Add §**，讓 Intruder 自動建立 Payload Position。
7. 正確畫面會顯示：

```text
stockApi=http://192.168.0.§1§:8080/admin
```

> **不要僅靠手動打入 `§`**；本次你曾在編輯器中看似有符號，但右下角仍顯示 `0 payload positions`，所以不能 Start attack。

### 6.2 配置 Payloads

| 設定 | 值 |
|---|---|
| Attack type | `Sniper` |
| Payload type | `Numbers` |
| Type | `Sequential` |
| From | `1` |
| To | `255` |
| Step | `1` |
| Base | `Decimal` |
| 有效 Payload Positions | `1` |
| 預計 Request count | `255` |

檢查畫面右下角是 `1 payload position`，右側顯示 `Request count: 255`。如果 `Request count: 0`，先不要開始。

### 6.3 Community Edition 的通知

若看到 Burp Intruder Community/demo 提示，代表免費版功能或速率受限制，**不是網路掃描錯誤**。按 `OK` 繼續；不需要為了完成這題立即購買 Professional。

### 6.4 查看 Results

建議觀察：

| 欄位 | 功能 |
|---|---|
| `Payload` | 最後一段 IP（例如 `190`） |
| `Status code` | **外層 Stock API** 返回的 HTTP Status |
| `Length` | HTTP 回應長度，可用於辨識異常回應 |
| `Error` / `Timeout` | 請求或網路問題的信號 |
| `Response` | 真正要確認的 HTML / 錯誤訊息 |

本次真實觀察：

```text
Payload 58–76 等候選：HTTP 500；Length 2581（看起來像同一錯誤頁）
Payload 190：         HTTP 200；Length 3378；Response 內有 Admin HTML
```

第一個 `200` 是**候選**而非最終證據；打開右下 Response，確認存在 `Users`、`carlos`、`/admin/delete?username=carlos` 才能判定為 Admin。

### 6.5 從 Intruder 正確轉往 Repeater

1. 結果中選 `Payload=190, Status=200`。
2. 在該筆 Request 上右鍵 **Send to Repeater**。
3. 回 Burp 主視窗，切換 **Repeater**。
4. 將 Body 修改為（本次 Instance 的確認值）：

```text
stockApi=http://192.168.0.190:8080/admin/delete?username=carlos
```

5. `Target` 保持 Academy Lab HTTPS Domain。
6. `Send`；檢視回應並回到題目頁確認 `Solved`。

**注意**：此步不需要重新使用 Intruder；在你的截圖中第二次 Intruder 因為沒有 Payload Position 且 Target 變成 `localhost:80` 而顯示設定錯誤。

## 7. 你最後拿到的 HTTP/2 302 Found 意味著什麼？

你的實際 Repeater Response 顯示：

```http
HTTP/2 302 Found
Location: http://192.168.0.190:8080/admin
Content-Length: 0
```

這個回應代表：應用程式回傳**重新導向**，Location 指向內部 Admin 頁。許多 Web 應用程式在成功執行操作後會重新導向到列表頁，例如採用 Post/Redirect/Get 類似的流程；不過**單憑 302 不能推定刪除一定成功**。

你另外提供的官方 Lab 頁面已顯示 **Solved**，因此對**這次 Lab Instance** 可以判定「指定操作成功完成」。證據鏈為：

1. Intruder `Payload=190` 回應 `200` 且包含 Admin HTML。
2. HTML 提供 `carlos` 刪除端點。
3. Repeater 對 Stock API 送出含該端點的 `stockApi`。
4. 回應 `302` 到 `/admin`。
5. **Lab Solved** 提供獨立的最終成功驗證。

> 特別不要把 `Location: http://192.168.0.190...` 當作「你的 Mac 已可直接訪問內網」。這仍是後端回傳的標頭；不等於你的 Mac 具有該網段的路由。

## 8. 常見錯誤排查表（來自本次實作）

| 問題 | 真正原因／可能原因 | 建議排查 |
|---|---|---|
| `No payload positions defined` | 沒有建立 Burp 內部的 Payload 標記 | 選取最後的 `1` → `Add §` → 確認為 1 個 Position |
| `stockApi=stockApi=http://...` | 表單欄位名稱重複 | 刪掉其中一個 `stockApi=` |
| `Target: http://localhost:80` | 外層 Request 指向自己的 Mac | 設回 Academy Lab HTTPS Domain |
| `Preset payload list is empty` | 選到 `Simple list`，卻沒有加入項目 | 枚舉 IP 改用 `Numbers: 1..255` |
| `HTTP/2 500` | Academy 回傳伺服器錯誤；內層可能連線失敗等 | 比較 Body / Length，不要逕自認定 IP 不存在 |
| Chrome `ERR_HTTP2_PROTOCOL_ERROR` | 瀏覽器到 Lab 的 HTTP/2 傳輸失敗 | 用 Burp Repeater / Intruder 看原始請求與錯誤，檢查 Lab 是否仍有效 |
| `302 Found` | 伺服器要求重新導向 | 先看 Location、不要盲目 Follow，搭配業務狀態驗證 |
| `Content-Length` 不一致 | 手動修改 Body 後長度不同 | 通常由 Burp 自動更新；必要時檢查工具設定 |
| `401/403` | 某個授權檢查拒絕請求 | 檢查是否為同一個有效 Lab、Session 與預期端點 |
| Cookie 過期 | Lab 重開或 Session 改變 | 重新透過 Burp Browser 捕捉 Request |

## 9. 用 Burp 做比較嚴謹的測試

**控制變數：**

- 同一個 Academy Host。
- 同一個 `/product/stock`。
- 同一組有效 Cookie（若需要）。
- 一次只改 `stockApi` 的 IP 最後一段。
- 將回應 Status、Length、HTML 特徵與時間並列分析。

**錯誤判斷：**

- `500` 不等於 Host 必定關閉。
- `200` 不等於 Admin 必然存在。
- `302` 不等於操作必然成功。
- 內部 URL 出現在 Response，不等於使用者可直接路由到內網。

### 9.1 練習結束後的最小交付物

```text
lab: Basic SSRF against another back-end system
scope: PortSwigger 指定 Lab Instance
entry_point: POST /product/stock
parameter: stockApi
range: 192.168.0.1-255:8080（僅官方指定）
observed_admin: 192.168.0.190:8080（本次 Instance）
proof: 200 + Admin HTML + carlos delete link
execution: Repeater 對 Stock API 送出指定管理 URL
final_response: 302 Location: .../admin
verification: Academy Lab Solved
root_cause: untrusted URL -> server-side HTTP client -> internal network
```

## 10. 學習自測（答案在後面）

1. Burp `Target` 和 Request Body 的 `stockApi` 分別由誰連線？
2. 如果 Intruder 顯示 `Payload count=255`、`Request count=0`，可能少了什麼？
3. 為什麼 `192.168.0.190` 只對這個 Lab Instance 有意義？
4. 為何看到 `HTTP 500` 不能證明 IP 沒有服務？
5. 為什麼 Repeater 的 `302 Location` 不是最後成功的唯一證據？
6. 本題對應哪種常見弱點？信任邊界在哪裡？

<details>
<summary>參考答案</summary>

1. Burp 連 Academy Host；Academy 後端再連 stockApi 指定的內部主機。
2. 有效的 Payload Position（需 Add §）。
3. Academy Lab Instance 的內部配置會變動，不能把測得 IP 當固定值。
4. 可能是內層連線失敗造成外層應用程式錯誤，也可能是其他後端例外；需結合 Response 證據。
5. 302 只代表重新導向；官方 Solved、業務狀態變化等可證明操作完成。
6. CWE-918 SSRF；使用者控制 `stockApi`，後端 HTTP Client 跨向內網信任邊界。

</details>

## 11. 官方參考資料（2026-11-23 查核）

- [Getting started with Burp Suite](https://portswigger.net/burp/documentation/desktop/getting-started)
- [Proxy HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history)
- [Working with HTTP messages in Repeater](https://portswigger.net/burp/documentation/desktop/tools/repeater/http-messages)
- [Intruder — Getting started](https://portswigger.net/burp/documentation/desktop/tools/intruder/getting-started)
- [Intruder Payload Positions](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/positions)
- [Testing for SSRF with Burp](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/ssrf/testing-for-ssrf)
- [Official Lab: Basic SSRF against another back-end system](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-backend-system)

---

**一句話總結：** `Proxy` 取得真實 Request → `Intruder` 批次改參數 → `Results` 判別內部 Admin → `Repeater` 做單一驗證 → 用 `Lab Solved` 確認最終成功；整個過程中 Burp 的 Target 一直是 Academy，而不是內部 IP。
