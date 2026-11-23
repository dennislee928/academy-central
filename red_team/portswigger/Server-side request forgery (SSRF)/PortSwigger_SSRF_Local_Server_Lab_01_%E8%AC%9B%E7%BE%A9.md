# PortSwigger Web Security Academy｜SSRF Lab 01 完整實戰講義

> **Lab**：Basic SSRF against the local server  
> **類別**：Server-Side Request Forgery（SSRF）  
> **難度**：Apprentice  
> **實作狀態**：✅ Solved（已在 PortSwigger 授權靶場驗證）  
> **版本**：2026-11-23  
> **用途**：白帽滲透測試學習、程式安全審查、Purple Team 偵測驗證  
> **適用範圍**：僅在自有或明確授權的實驗環境執行攻擊測試。

---

## 本講義的學習目標

完成後，應能不看解答說明以下問題：

1. Browser、Stock API、Admin 分別是誰？到底是哪一台機器發出第二個 HTTP Request？
2. 為什麼使用者直接訪問 `/admin` 失敗，後端訪問 `localhost/admin` 卻可能成功？
3. 哪個參數是 **Source**？哪個函式是 **Sink**？跨越了什麼 **Trust Boundary**？
4. 為什麼拿到管理介面 HTML 不等於取得管理員帳號或 Shell？
5. 這題如何從「讀到管理頁面」走到「執行刪除操作」？
6. 若由你開發 Go/Node 後端、Reverse Proxy 與 SIEM，應如何修補與偵測？

**一句話核心：** SSRF 是攻擊者讓受害應用程式的**伺服器**代自己發送網路請求，藉由伺服器的可達性、信任關係或權限，存取原本不能直接存取的資源。

---

# 1. 正常業務流程：查庫存是怎麼運作的？

電商頁面的 **Check stock** 看起來只是在查詢商品庫存，但後端可能需要向另一個庫存 API 發送 HTTP Request。

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser（使用者）
    participant S as Shopping App / Stock API
    participant I as Inventory API
    B->>S: POST /product/stock（stockApi=庫存 URL）
    S->>I: GET /product/stock/check?productId=6&storeId=1
    I-->>S: 庫存資料
    S-->>B: 庫存查詢結果
```

### 正常請求（示意）

```http
POST /product/stock HTTP/1.1
Host: lab.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

stockApi=http%3A%2F%2Fstock.example.internal%3A8080%2Fproduct%2Fstock%2Fcheck%3FproductId%3D6%26storeId%3D1
```

表單解碼後的參數：

```text
stockApi = http://stock.example.internal:8080/product/stock/check?productId=6&storeId=1
```

**注意 `stockApi` 的類型不是商品 ID，而是整個 URL**，其中包含 scheme、host、port、path、query。假設後端把它直接交給 HTTP Client，使用者就可能控制後端要連接的目的地。

---

# 2. 這題真正的問題：兩個不同的 HTTP Request

先建立明確的主詞與動作。

| Request | 發送者 | 接收者 | 用途 | 是否由攻擊者直接發出 |
|---|---|---|---|---|
| **A** | Browser | Shopping App 的 `/product/stock` | 告訴後端要查哪個 URL | 是 |
| **B** | Shopping App 的 HTTP Client | `localhost/admin` | 由後端實際存取管理介面 | 否，攻擊者是**間接控制目的地** |

```mermaid
sequenceDiagram
    autonumber
    participant A as Browser / Attacker
    participant S as Stock API（受利用的後端）
    participant M as Local Admin（內部管理頁面）
    Note over A,M: 外部直接訪問管理頁面：被拒絕
    A-xM: GET /admin（受限）
    Note over A,S: Request A：攻擊者控制 stockApi
    A->>S: POST /product/stock（stockApi=http://localhost/admin）
    Note over S,M: Request B：後端替攻擊者發送請求
    S->>M: GET /admin（經由後端可達路徑）
    M-->>S: HTML：管理頁面
    S-->>A: 將管理頁面內容回傳
```

**不要將這兩個請求混為一談**。攻擊者的瀏覽器沒有直接通過 `/admin` 的限制；成功的是後端代為發出的 Request B。

## `localhost` 是誰的 localhost？

`localhost` 一般解析至 Loopback 位址，例如 IPv4 `127.0.0.1` 或 IPv6 `::1`；它的意義與**執行請求的網路命名空間**有關。

| 在哪裡發出請求 | `localhost` 通常代表 |
|---|---|
| Mac 的 Chrome 直接 `fetch("http://localhost")` | Mac 本機 |
| Docker 容器裡的 HTTP Client | 該容器的網路命名空間 |
| VM 裡的程式 | 該 VM 自己 |
| PortSwigger Lab 的 Stock API 發出的 HTTP Request | Lab 後端 HTTP Client 所在的執行／網路環境 |

你送進 `stockApi` 的 `http://localhost/admin` **只是字串參數**；實際解析 `localhost` 並建立連線的是後端，而不是瀏覽器。

> **容器例外注意**：`localhost` 不一定指整台實體主機；在 Docker／Kubernetes 中通常指當前 Network Namespace。因此不同 Pod/Container 的 `localhost` 不能直接互相連線，除非存在共用 Namespace 等設計。

---

# 3. Lab 攻擊鏈：從發現輸入到成功完成

## 3.1 第一步：確認直接訪問 Admin 受限

瀏覽器嘗試：

```http
GET /admin HTTP/1.1
Host: lab.web-security-academy.net
```

**已知觀察：** 無法透過外部路徑正常使用管理頁面。

**不能從這項觀察直接推論：** `/admin` 不存在、它一定要求 Cookie、或內部也具有相同授權控制。拒絕也可能發生在前置 Reverse Proxy、ACL、應用路由等不同層。

## 3.2 第二步：確認可控制的參數

商品頁面選擇 **Check stock** 後，觀察：

```http
POST /product/stock HTTP/1.1
Content-Type: application/x-www-form-urlencoded

stockApi=<原本的庫存 API URL>
```

關鍵問題：**後端是否限制 `stockApi` 只能連到既定庫存服務？**

這個 Lab 裡可以把它改成：

```text
http://localhost/admin
```

即：

```http
POST /product/stock HTTP/1.1
Content-Type: application/x-www-form-urlencoded

stockApi=http%3A%2F%2Flocalhost%2Fadmin
```

## 3.3 第三步：讀到管理 HTML，確認 SSRF 成立

你觀察到的回傳 HTML 包含：

```html
<div>
  <span>wiener - </span>
  <a href="/admin/delete?username=wiener">Delete</a>
</div>
<div>
  <span>carlos - </span>
  <a href="/admin/delete?username=carlos">Delete</a>
</div>
```

這時可以支持三個結論：

1. `stockApi` 可以影響**後端**發出的網路請求。
2. 後端可以使用這條路徑存取內部 `/admin`。
3. 這個 Lab 會把內部端點的回應內容交還給外部使用者。

這屬於 **Readable / Non-blind SSRF**。並非所有 SSRF 都能直接讀到目標回應；Blind SSRF 可能只留下間接訊號。

## 3.4 第四步：發現具有副作用的端點

由 HTML 發現：

```text
/admin/delete?username=carlos
```

在 Lab 的指定目標下，透過後端請求：

```text
stockApi=http://localhost/admin/delete?username=carlos
```

這不是取得登入憑證，也不是執行作業系統 Shell，而是**利用後端 HTTP Client 的可達性，促使內部 Admin 應用接受一個管理操作**。

Lab 顯示成功後，證明在**這個特定環境**，攻擊鏈能造成未授權使用者刪除。

```mermaid
flowchart TD
    A[外部訪問 /admin 受限] --> B[發現 /product/stock 有 stockApi 參數]
    B --> C[以 localhost/admin 取代庫存 URL]
    C --> D[Stock API 在伺服器端發送請求]
    D --> E[成功回傳內部 Admin HTML]
    E --> F[發現刪除使用者的管理端點]
    F --> G[再次令 Stock API 存取該端點]
    G --> H[Lab 驗證管理操作成功]
```

---

# 4. 為什麼來自 localhost 的請求可能被信任？

教材提出的是**可能的實作成因**，不是這個 Lab 已經公開揭露的內部部署事實。你要區分**已驗證現象**與**合理架構假設**。

## 假設 A：授權檢查只存在前置 Reverse Proxy

```mermaid
flowchart LR
    Browser[外部使用者] --> Proxy[Reverse Proxy / Gateway]
    Proxy -->|拒絕外部 /admin| Block[Access denied]
    App[Stock API / 後端 HTTP Client] -->|直接內部呼叫| Admin[Admin Service]
```

外部請求可能被 Nginx、Gateway、WAF 或 ACL 擋掉，但內部後端呼叫採取不同路徑，因而繞過前置控制。**根因**是沒有在真正執行管理操作的地方執行一致的授權檢查。

## 假設 B：系統對 Loopback 來源做特權處理

一些舊系統可能認為：`127.0.0.1` 或 `::1` 的請求一定來自本機管理員，因此省略驗證（例如復原管理用途）。

```text
設計假設：Loopback → 可信任
實際攻擊：外部使用者 → SSRF → 後端 Loopback 請求
結果：攻擊者的意圖被包含在看似可信任的內部請求中
```

這是**把網路來源誤當成身分／授權**。

## 假設 C：管理服務只綁定內部位址或不同 Port

```text
外部使用者             → 127.0.0.1:8081  （不是對方伺服器，無法直接連）
Lab 後端 HTTP Client → 127.0.0.1:8081  （如果同網路命名空間且服務存在，可能可達）
```

只綁定 `127.0.0.1` 可以降低直接暴露面，但如果同一執行環境中存在 SSRF Sink，仍可能遭到間接使用。

## 最重要的分辨

- **已觀察到：** 外部直接訪問管理介面失敗；Stock API 指向 `localhost/admin` 成功；內部操作成功。
- **尚未證明：** 到底是 Reverse Proxy 規則、Loopback 白名單、不同 Port，還是其他授權／網路架構導致這種差異。

這種嚴格區分在正式滲透測試報告中很重要。

---

# 5. Source → Sink → Trust Boundary → Impact

把漏洞分析轉換成工程師熟悉的資料流：

```mermaid
flowchart TB
    U[Untrusted input：stockApi] --> P[POST /product/stock]
    P --> H[Dangerous sink：HTTP Client]
    H -->|受使用者控制的目的地| N[Loopback / Internal Network]
    N --> M[Admin Service]
    M --> R[機敏內容或管理操作]
```

| 名詞 | 這題中的對應 | 必須理解的問題 |
|---|---|---|
| **Entry Point** | `POST /product/stock` | 攻擊者從哪裡輸入？ |
| **Source** | `stockApi` 表單值 | 哪個資料是不可信任的？ |
| **Sink** | 後端 HTTP Client | 哪個敏感操作消費了輸入？ |
| **Trust Boundary** | 外部輸入 → 後端的內部網路能力 | 跨越什麼安全假設？ |
| **Impact** | 管理 HTML 洩漏與未授權管理操作 | 最終造成什麼可驗證損害？ |

**SSRF 不是必然的 Remote Code Execution（RCE）**。它的影響程度依後端能連到的服務、服務授權設計、可用 HTTP 方法與回應是否可讀而定。

---

# 6. Chrome DevTools 與 Burp Repeater：你實際用了什麼？

## 6.1 正確的 JavaScript 呼叫

在 PortSwigger Lab 網站自己的 Chrome DevTools Console 執行同源請求：

```javascript
fetch('/product/stock', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  credentials: 'include',
  body: new URLSearchParams({
    stockApi: 'http://localhost/admin',
  }),
})
  .then(async (response) => {
    const html = await response.text();
    console.log('HTTP Status:', response.status);
    console.log('Response:', html);
    return html;
  })
  .catch((error) => console.error('Request failed:', error));
```

### 原先遇到的兩個 JavaScript 問題

**錯誤 1：提早以分號結束 Promise Chain**

```javascript
fetch('/product/stock', options); // ❌ 語句已結束
.then(/* ... */);                // ❌ Unexpected token '.'
```

正確寫法：

```javascript
fetch('/product/stock', options)
  .then(/* ... */);
```

**錯誤 2：使用 `response.json()` 解析 HTML**

如果回應是 HTML 頁面，應使用：

```javascript
const html = await response.text();
```

不是：

```javascript
const data = await response.json(); // ❌ 通常會因不是 JSON 而解析失敗
```

此外，`fetch()` 只有在網路層錯誤等情況通常會 reject；HTTP 403/500 通常仍會進入 `.then()`，應自行檢查 `response.ok` 與 `response.status`。

## 6.2 Burp Repeater 的優勢

Burp Repeater 更適合滲透測試，因為能直接觀察與重播完整 HTTP Request/Response：

```http
POST /product/stock HTTP/1.1
Host: <你的 PortSwigger Lab Host>
Content-Type: application/x-www-form-urlencoded
Cookie: session=<由 Burp 內保留的 Lab Session>

stockApi=http%3A%2F%2Flocalhost%2Fadmin
```

實務分析時，觀察至少以下欄位：

- Request Path 與 Method。
- Form Body 的參數與 URL Encoding。
- HTTP Status Code。
- `Content-Type`、Response Body。
- 更改 `stockApi` 之後，Response 是否跟著改變。
- 是否存在 Redirect、Error Message 或其他存取控制行為。

**注意：** 不要把自己的 Session Cookie 寫進公開 GitHub Repo、Issue 或報告。

---

# 7. 這題與其他常見漏洞的差異

| 類型 | 被利用的元件／條件 | 核心問題 |
|---|---|---|
| SSRF | 伺服器端 HTTP Client | 不可信輸入決定後端連線目的地 |
| CSRF | 已授權使用者的 Browser/Session | 誘使瀏覽器帶著使用者權限發出非預期請求 |
| IDOR / BOLA | 物件層級授權 | 改變資源 ID 後，後端沒有驗證可否操作該物件 |
| SQL Injection | SQL Interpreter | 未安全處理輸入，使其改變 SQL 語意 |
| Command Injection | Shell 或 Command Execution | 輸入影響作業系統命令解譯 |
| Path Traversal | Filesystem Path Resolution | 輸入使路徑跳出允許目錄 |

**不要因為最後刪除了使用者，就把這題誤認為 IDOR。** 這次核心突破口是讓後端代理請求內部 Admin。管理端點可能另有授權設計問題，但要獨立驗證。

---

# 8. 為什麼 GET 就能刪除使用者？

HTML 指向：

```html
<a href="/admin/delete?username=carlos">Delete</a>
```

這暗示刪除動作由 URL 的 GET 請求觸發。按照 HTTP 語意，GET 應是 **safe method**，不應用來觸發刪除這種狀態變更。

但請牢記：

1. **把 GET 改成 POST 不等於修好 SSRF**：攻擊者若還能控制後端其他請求方法或服務，仍有風險。
2. **加入 CSRF Token 不等於修好 SSRF**：兩者是不同的攻擊面。
3. **管理端點仍須執行身分驗證、權限判斷與審計**：不能只靠來源 IP。

---

# 9. 以 Go Code Review 的角度辨識與修補 SSRF

## 9.1 易受攻擊的示意程式碼（僅用於說明根因）

```go
func stockHandler(w http.ResponseWriter, r *http.Request) {
    targetURL := r.FormValue("stockApi") // 不可信來源

    resp, err := http.Get(targetURL)      // 危險 Sink
    if err != nil {
        http.Error(w, "stock request failed", http.StatusBadGateway)
        return
    }
    defer resp.Body.Close()

    io.Copy(w, resp.Body)                 // 將內部回應帶給外部使用者
}
```

問題不在 Go 本身，而在程式將外部可控制的**完整 URL** 無限制交給網路請求函式。上例也缺乏 Timeout、Response Size Limit 等一般 HTTP Client 安全控制，不能當作生產程式碼。

## 9.2 最推薦的修補：不要接受完整目的地 URL

較好的業務 API 設計：

```json
{
  "productId": 6,
  "storeId": 1
}
```

後端從固定設定選擇庫存服務：

```go
const inventoryBaseURL = "https://inventory.internal.example"

// 驗證 productId、storeId 後，使用固定的 Inventory Service Host。
// Query Parameter 透過 url.Values 編碼；使用受限 HTTP Client。
// 不使用外部使用者提供的 Host/Port 作為目的地。
```

這消除了 `stockApi` 控制任意主機的能力。

## 9.3 業務必須接受 URL 時的多層防護

例如 Webhook、URL Preview、Remote Import 服務。

**應用層：**

- 若可行，採用精確的 Host Allowlist，而不是只做 Denylist。
- 限制允許的 scheme（通常僅 HTTPS）、port、方法、redirect。
- 使用標準 URL Parser，避免字串比對造成繞過。
- 解析 DNS 並驗證最終**實際連線 IP**；防範 DNS Rebinding / TOCTOU。
- 重新導向的每一跳都要重新驗證目的地。
- 處理 IPv4、IPv6、IPv4-mapped IPv6 及各種受限制位址段。
- 設定 Timeout、Response Size Limit，並避免傳遞內部認證資訊。

**網路層：**

- 對 Fetch Service 實施最小權限 Egress Policy。
- 阻止不應到達的 Loopback、Link-local、內部管理網段或 Cloud Metadata 目的地。
- 將需要任意抓取外部 URL 的工作放到隔離服務。

**管理服務層：**

- 即便請求源自 Loopback／內網，也必須經過正確 AuthN/AuthZ。
- 敏感狀態變更操作具有適當的 HTTP Method、防 CSRF 策略及審計記錄。
- 不依賴來源 IP 作為唯一授權憑證。

**反面教材：**

```go
if strings.Contains(targetURL, "localhost") {
    return
}
```

這種單一字串封鎖非常脆弱，因為網域、IP、DNS、IPv6、重導向、格式解析等都可能改變實際目的地。

---

# 10. Purple Team：如何把這個 Lab 延伸成攻防驗證？

在你的自建測試環境中，可由攻擊模擬、後端紀錄與 SIEM 偵測形成閉環。

```mermaid
flowchart LR
    X[授權測試請求] --> A[Web / Stock API]
    A --> B[Outbound HTTP Telemetry]
    B --> C[SIEM / Detection Rule]
    C --> D[Alert / Triage]
    D --> E[修補 Allowlist / AuthZ]
    E --> F[Regression Test]
```

## 建議收集的 Telemetry

| 資料來源 | 想要觀察什麼 | 限制 |
|---|---|---|
| Web Access Log | `/product/stock` 的訪問量、狀態碼 | 不一定有 Form Body |
| Application Audit Log | `stockApi`、請求 Context/Trace ID | 必須做好敏感資料遮罩 |
| HTTP Client Telemetry | 解析後目的地主機、IP、Port、Redirect | 需自行埋點或使用適合的代理 |
| Admin Audit Log | 管理端點操作與身分 | 若未記錄，難以還原 |
| Host / eBPF / Firewall | 應用程式的連線目標 | Loopback 流量不一定被 NIDS 看到 |
| SIEM Correlation | 原始 Web Request ↔ 後端 HTTP Request ↔ Admin Action | 需要共同 Trace/Correlation ID |

## 一組概念性偵測條件

```yaml
# 示意規格，不是可直接套用所有 SIEM 的 Sigma 規則
rule_id: SSRF_INTERNAL_DESTINATION
source: application_http_client
conditions:
  request_origin: user_controlled
  destination_ip_class:
    - loopback
    - link_local
    - private
  action: alert
context:
  - trace_id
  - application
  - route
  - destination_host
  - destination_ip
  - http_status
```

對經授權允許的內網服務需另外建置低誤報的例外策略，不宜一律把所有私有 IP 流量視為攻擊。

## 建議的六個驗收情境

| Scenario | 測試條件 | 應驗收的結果 |
|---|---|---|
| S1 | 合法庫存查詢 | 正常運作，不產生高風險警報 |
| S2 | `stockApi` 指向 Loopback | 被阻止或產生高信心偵測 |
| S3 | `stockApi` 指向未授權內網位址 | 拒絕連線、留存事件 |
| S4 | URL Redirect 至不允許目的地 | Redirect 每一跳均受驗證 |
| S5 | DNS 解析結果不符 Allowlist | 實際連線前被阻止 |
| S6 | 修補後重放已知 SSRF 測試 | 不再取得 Admin HTML，庫存查詢仍正常 |

**量化指標：** Valid Request Success Rate、Attack Block Rate、Detection Coverage、False Positive Rate、Time to Detect、Regression Pass Rate。

---

# 11. 觀察證據與合理推論：滲透測試報告必須分開寫

| 項目 | 此次證據狀態 |
|---|---|
| 瀏覽器直接訪問 Admin 受限 | **已觀察** |
| `stockApi` 可讓後端存取 `localhost/admin` | **已驗證** |
| 回傳 HTML 包含使用者與刪除 URL | **已驗證** |
| 經 SSRF 完成 Lab 指定刪除操作 | **已驗證** |
| 前置 Nginx / Reverse Proxy 配置細節 | **未知** |
| 後端是否依來源 Loopback 直接放行 | **可能，但未證實** |
| Admin 是否有獨立身分驗證機制 | **原始碼未知** |
| 其他內網主機、Cloud Metadata 是否可被存取 | **未測試，不能推論** |

安全研究常見錯誤是把「可能的原因」當成「已證實的部署事實」。避免此類推論跳躍能大幅提高報告可信度。

---

# 12. 正式 Pentest Finding 模板（英文）

```markdown
## Finding: Server-Side Request Forgery in Stock Check API

**Identifier:** SSRF-01  
**CWE:** CWE-918  
**Affected Endpoint:** POST /product/stock  
**Affected Parameter:** stockApi  
**Severity:** High (lab-specific qualitative assessment; not a calculated CVSS score)

### Description
The application accepts a user-controlled URL in the `stockApi` parameter and
performs a server-side HTTP request to that destination without sufficient
restrictions. The backend can therefore be induced to request resources that
are not directly accessible to external users.

### Steps to Reproduce
1. Confirm that direct access to `/admin` is restricted.
2. Intercept a legitimate stock-check request.
3. Replace the `stockApi` value with `http://localhost/admin`.
4. Observe that the stock-check endpoint returns internal admin HTML.
5. In the authorized lab only, validate the impact using the lab's specified
   administrative test action.

### Observed Impact
Internal administration content was disclosed, and an unauthorized
administrative action succeeded in the training environment.

### Root Cause
Unrestricted server-side URL fetching combined with an internal access-control
trust boundary that can be crossed through the backend request path.

### Remediation
- Remove user control over the HTTP destination where possible.
- Enforce approved destinations and validate resolved connection targets.
- Apply network egress restrictions.
- Enforce authentication and authorization at internal administrative endpoints.
- Re-test the stock-check workflow and maintain telemetry for rejected targets.

### Evidence
- Sanitized request and response
- Admin HTML excerpt (no credentials)
- Lab success status
- Date and test environment
```

對真實專案不可直接套用 `High` 或任意 CVSS 數值；必須依資產、前提、影響及官方計分準則計算。

---

# 13. 自我測驗（先回答，再看答案）

**Q1.** `stockApi=http://localhost/admin` 的 `localhost` 是瀏覽器所在的電腦，還是發起後續 HTTP 請求的後端？說明原因。

**Q2.** 攻擊者有沒有直接通過 `/admin` 的原始外部訪問控制？什麼證據能支持你的回答？

**Q3.** 回應中的 HTML 包含 `carlos` 使用者與刪除連結，這證明了哪三件事？它**沒有**證明哪兩件事？

**Q4.** 即使把 `/admin/delete` 改為 POST，為何仍不能視為完成 SSRF 修補？

**Q5.** 為何只使用 `strings.Contains(url, "localhost")` 防禦不夠？

**Q6.** 請自己畫出 Browser、Stock API、Admin 的 Sequence Diagram，指出 Request A 和 Request B。

**Q7.** 如果你在 Nginx 設了 `/admin` 的 403，但後端 HTTP Client 仍可直接呼叫 Admin，這反映哪種安全設計缺陷？

**Q8.** 如果透過 SSRF 發送了請求，但 Response Body 沒有提供內部 HTML，能否立刻判定不是 SSRF？

<details>
<summary>展開參考答案</summary>

1. 後端。`stockApi` 是 Browser 交給 Stock API 的表單資料，後續建立連線的是後端 HTTP Client。
2. 沒有。外部直接存取受限，而透過 Stock API 的間接內部請求成功。
3. 證明可控 URL 造成後端請求、可到達內部 Admin、回應可讀；不證明拿到管理員憑證、不證明取得 Shell 或其他內網全域權限。
4. SSRF 是後端任意目的地請求問題；改 Method 沒有限制目的地，也沒有確保內部管理授權。
5. 字串檢查不等於正規化解析與實際連線目的地檢查；還涉及 DNS、IP 表示形式、Redirect 等。
6. Request A：Browser → Stock API；Request B：Stock API → Admin。
7. 授權檢查只覆蓋部分網路請求路徑；內部敏感服務缺乏獨立的強制授權。
8. 不能。可能屬 Blind SSRF，需用授權測試環境的適當方法確認伺服器端請求行為。

</details>

---

# 14. 最終記憶卡：SSRF 攻擊的七步邏輯鏈

```text
1. 正常功能：商品庫存查詢
      ↓
2. 可控參數：stockApi 是完整 URL
      ↓
3. 危險 Sink：後端會使用該 URL 發送 HTTP Request
      ↓
4. 對照觀察：Browser 直接進 /admin 被拒絕
      ↓
5. 信任邊界跨越：讓後端以自己的網路可達性訪問 localhost/admin
      ↓
6. 成功驗證：內部 Admin HTML 被回傳，並暴露操作入口
      ↓
7. 影響驗證：後端對內部管理端點發送請求，Lab Solved
```

### 你必須牢記的三件事

1. **不是瀏覽器直接去 Server 的 localhost**，而是後端替你去。
2. **SSRF 的權限來自後端的網路可達性與內部服務的信任設計**，不是自動取得管理員 Session。
3. **最佳修補是減少可控目的地、限制 Egress、在敏感服務本身執行授權**，而非只擋住 `localhost` 這個字串。

### 此次學習成果

```yaml
lab_id: SSRF-01
lab_name: Basic SSRF against the local server
platform: PortSwigger Web Security Academy
level: Apprentice
status: solved
verified:
  - internal_admin_html_accessible_via_stock_api
  - lab_authorized_admin_action_succeeded
concepts:
  - server_side_request_forgery
  - loopback_networking
  - trust_boundary_bypass
  - source_to_sink
  - non_blind_ssrf
  - defense_in_depth
next_step:
  - repeat_without_walkthrough
  - document_root_cause_and_mitigation
  - implement_local_detection_validation
```

---

## 延伸閱讀

- [PortSwigger — Server-side request forgery (SSRF)](https://portswigger.net/web-security/ssrf)
- [PortSwigger — SSRF attacks against the server](https://portswigger.net/web-security/ssrf#ssrf-attacks-against-the-server)
- [PortSwigger — All labs](https://portswigger.net/web-security/all-labs)
- [OWASP SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [MITRE CWE-918 — Server-Side Request Forgery](https://cwe.mitre.org/data/definitions/918.html)

> **完成標準**：你能不看教學，把兩次 HTTP Request 畫出來、指出 Source/Sink/Trust Boundary、解釋 localhost 為什麼不同，以及提出可被回歸測試的防禦措施。這比單純將 Lab 標記為 Solved 更能證明實戰理解。
