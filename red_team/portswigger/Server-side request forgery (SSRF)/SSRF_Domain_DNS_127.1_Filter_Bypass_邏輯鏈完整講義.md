# SSRF 實戰講義：Domain Name、DNS Resolution、`127.1`、Blacklist Bypass 與「需要 Loop 猜測嗎？」

> **適用情境**：PortSwigger Web Security Academy 的 SSRF Labs；將原本以 IP 表示的 `stockApi` 改成以 Domain Name 表示時，如何重新分析攻擊鏈。  
> **核心重點**：理解 **Source → Validation → Parsing → Resolution → Connection → Trust Boundary → Impact**，不是死背 Payload。  
> **程度**：Apprentice → Practitioner；Web / API Security、Backend、DevSecOps、Purple Team。  
> **範圍**：僅針對自有系統、PortSwigger 官方 Lab 或明確書面授權的目標進行主動測試。  
> **版本**：2026-11-23。示例中的 `*.example` 為文件示意網域，不是實際可存取的服務。

---

## TL;DR：先回答三個問題

**Q1：正常 `stockApi` 是 `https://stockapi.inventory.example/api/stock`，原本 SSRF 攻擊鏈要改嗎？**  
主要信任邊界不變：使用者輸入若能控制後端 HTTP Client 的目的地，仍可能發生 SSRF。只是正常連線流程要加上 **DNS Resolution**；是否能直接改成內部 IP，取決於使用者控制的欄位以及後端 URL 驗證。

**Q2：要先用 `nslookup` 把 Domain 反解出 IP 嗎？**  
不必然。Domain → IP 是 **正向 DNS 查詢**（Forward Lookup），而 IP → Domain（PTR）才是 Reverse Lookup。當你已能修改完整 URL 時，不需要先知道正常庫存網域的 IP 才能測試 SSRF；更重要的是確認後端會如何處理、解析與連線到你指定的 URL。你的電腦與後端可能使用不同 DNS Resolver（Split-Horizon DNS）。

**Q3：`127.1` 是不是要用 Loop 慢慢猜才會找到？**  
**不是。** `127.1` 不是未知 IP 的猜測，而是某些 URL/IPv4 Parser 可接受的 **等價地址表示法**，會正規化成 `127.0.0.1`。如果懷疑防禦只用字串比對，先選幾個基於解析器特性的已知等價表示法做假設導向測試；需要搜尋「哪一台內網主機有服務」時，才是在做受限範圍的 Host Enumeration。

---

## 1. 用三個模型分開思考：正常業務、SSRF、黑名單繞過

### 模型 A：正常使用 Domain 的庫存查詢

```http
POST /product/stock HTTP/1.1
Host: shop.example
Content-Type: application/x-www-form-urlencoded

stockApi=https%3A%2F%2Fstockapi.inventory.example%2Fapi%2Fstock
```

表單解碼後：

```text
stockApi = https://stockapi.inventory.example/api/stock
```

```mermaid
sequenceDiagram
    autonumber
    participant U as Browser / User
    participant A as Shop Backend / Stock Handler
    participant D as DNS Resolver
    participant S as Stock API
    U->>A: POST /product/stock (stockApi=Domain URL)
    A->>A: Parse / validate URL
    A->>D: Resolve stockapi.inventory.example (A / AAAA)
    D-->>A: Destination IP(s)
    A->>S: HTTPS request (connect to selected IP)
    S-->>A: Stock data
    A-->>U: Stock result
```

**重要區分**：DNS 不一定是應用程式直接呼叫；可能由 HTTP Client、系統 Resolver、代理或服務網格處理。若使用 Proxy，實際名稱解析點也可能改變。

### 模型 B：當使用者能修改完整 URL 時

```text
正常值：stockApi=https://stockapi.inventory.example/api/stock
                ↓（改變 Host / Scheme / Path）
測試值：stockApi=http://127.0.0.1/admin
                ↓
Backend HTTP Client 嘗試接觸新的目的地
                ↓
可能被驗證、網路政策、服務本身授權擋下
                ↓
若限制失效，形成 SSRF 的存取邊界跨越
```

正常使用 Domain **並不妨礙** SSRF；但「URL 在畫面中看起來像 Domain」也**不等於一定有 SSRF**。決定因素是後端如何處理使用者能控制的資料。

### 模型 C：有黑名單時，研究驗證器與網路客戶端是否理解一致

```mermaid
flowchart TD
    A[使用者控制的 stockApi URL] --> B[Input / URL Validation]
    B --> C{是否通過？}
    C -->|拒絕| D[Blocked]
    C -->|通過| E[HTTP Client / URL Parser]
    E --> F[Normalize Host / Resolve DNS if needed]
    F --> G[Connect to destination]
    G --> H{內部服務是否要求獨立授權？}
    H -->|是| I[Authorization Gate]
    H -->|否或有缺陷| J[Potential SSRF Impact]
```

**錯誤的信任假設**：只要字串中沒有 `127.0.0.1` 或 `localhost`，就沒有到 Loopback 的可能性。這種文字黑名單沒有理解 IP 的不同表示法。

---

## 2. Domain、IP、DNS、HTTP Host 與 TLS SNI：五種不同概念

| 名詞 | 定義 | SSRF 分析中要問的問題 |
|---|---|---|
| Domain Name / Hostname | URL 中的人類可讀主機名稱，如 `stockapi.inventory.example` | 是否允許改變？有沒有 Allowlist？ |
| A / AAAA Record | DNS 把網域名稱對應到 IPv4 / IPv6 | 後端實際解析到哪些 IP？ |
| Destination IP | Socket 最終嘗試連接的地址 | 是公開網路、Loopback、Private、Link-local 或其他特殊位址嗎？ |
| HTTP `Host` / HTTP/2 `:authority` | HTTP 虛擬主機與請求路由相關資訊 | 是否與 URL 目標一致？有無代理或路由轉換？ |
| TLS SNI / 憑證驗證 | HTTPS 握手時選擇主機與驗證身分 | 若鎖定 IP 連線，是否仍保持對原始合法 Domain 的 TLS 驗證？ |

### 正向查詢與反向查詢

```bash
# Forward DNS: Domain -> IP
nslookup stockapi.inventory.example

# Reverse DNS: IP -> PTR domain（只是查詢反向紀錄，不是安全性證據）
nslookup 192.0.2.10
```

`stockapi.inventory.example` 和 `192.0.2.10` 在此僅是示例值，不應期待真的解析成功。

> **何時查 DNS？** 需要研究網域背後的實際連線目的地、DNS 差異或 DNS-based Allowlist 時。**何時不用？** 只是要確認 `stockApi` 是否接受完整 URL、能否被改為另一個已知且授權測試的目標時。

### Split-Horizon / Internal DNS

```text
工程師自己的筆電 DNS：
stockapi.corp.example -> 無法解析 或 公網 IP

App Backend 的內部 DNS：
stockapi.corp.example -> 內網 IP
```

因此，你在本機 `nslookup` 的結果，**不能替代**後端實際連線目的地的證據。企業內部 DNS、服務發現、K8s Service DNS、Service Mesh 都可能讓兩邊結果不同。

---

## 3. 先問「我控制哪個欄位」，再決定測試策略

| 情境 | 後端請求實作概念 | 你控制什麼？ | 推論 |
|---|---|---|---|
| A. 完整 URL | `client.get(stockApi)` | Scheme、Host、Port、Path、Query | 最直觀的 SSRF Entry Point；需要驗證可連線的目的地 |
| B. 可控制 Host | `client.get("https://" + host + "/stock")` | Host | 仍有目的地風險；要研究 Host 解析與輸入規則 |
| C. 固定 Host，可控制 Path | `client.get(BASE + path)` | Path | **不應直接假設**能改 Host；要分析路徑拼接、正規化、重新導向等因素 |
| D. 固定 URL、可控制商品 ID | `client.get(BASE + "/stock?id=" + escape(id))` | ID 值 | 一般情況不是完整 URL SSRF；需另外證明有可改變目的地的路徑 |
| E. 完全由後端固定 | `client.get(FIXED_URL)` | 不控制任何請求目標 | 單靠這個參數無法推出 SSRF |

### Go 例子：一眼看出 Source → Sink

**危險的設計示意**：

```go
// 漏洞示意：不可信字串直接作為 HTTP 目的地。
// 本範例僅用於程式碼審查，不可用作安全的生產實作。
target := r.FormValue("stockApi") // Source: attacker-controlled input
resp, err := http.Get(target)       // Sink: server-side network request
_ = resp
_ = err
```

**較好的設計方向**：

```go
// 概念示意：由業務決定目的地主機，使用者只提供資料欄位。
// 生產實作仍需逾時、錯誤處理、服務授權、重導向與出口限制。
const stockBase = "https://stockapi.inventory.example"
productID := r.FormValue("productId")
query := url.Values{"productId": {productID}}
target := stockBase + "/api/stock?" + query.Encode()
```

**注意**：固定 Domain 是重要減風險措施，但還需確認 Redirect、DNS 結果、Proxy、HTTP Client 自動行為與服務間授權。

---

## 4. 為什麼 `127.1` 可以指向 `127.0.0.1`？

### 4.1 先釐清：`127.1` 是「地址表示法」，不是新主機

某些 IPv4/URL Parser 允許少於四段的歷史相容表示法。對符合 WHATWG URL Standard 的 `http:` URL 解析流程：

```text
原始 Host       解析後的 Host / IPv4
127.0.0.1   ->  127.0.0.1
127.1       ->  127.0.0.1
127.2       ->  127.0.0.2   （不是同一個 IP）
2130706433  ->  127.0.0.1
```

所以 **`127.1` 是對 `127.0.0.1` 的特定等價表示法**，並不是「隨便把 IP 縮短都一樣」。

### 4.2 從 32-bit IPv4 整數理解它

IPv4 是 32-bit 整數。正常四段表示法：

```text
127.0.0.1
= 127 × 256³ + 0 × 256² + 0 × 256 + 1
= 2130706433
```

在支援非四段 IPv4 表示法的解析器中，兩段形式 `127.1` 可以理解為：

```text
127.1
= 127 × 256³ + 1
= 2130706433
= 127.0.0.1
```

這與 WHATWG 的 IPv4 parser 對最後一段可以占用剩餘位元組的演算法相符。

### 4.3 可重現、**不對任何服務發送網路請求**的驗證

Node.js（使用 WHATWG URL API）：

```javascript
const candidates = [
  "http://127.0.0.1/",
  "http://127.1/",
  "http://127.2/",
  "http://2130706433/",
  "https://stockapi.inventory.example/api/stock",
];

for (const raw of candidates) {
  const u = new URL(raw);
  console.log({ input: raw, hostname: u.hostname, normalized: u.href });
}
```

示例結果（在 Node.js v22 的 WHATWG URL 實作已驗證）：

```text
http://127.0.0.1/  -> 127.0.0.1
http://127.1/      -> 127.0.0.1
http://127.2/      -> 127.0.0.2
http://2130706433/ -> 127.0.0.1
```

以上只展示 **URL 正規化**，**沒有發生 HTTP Request**，不代表所有語言的 HTTP Client 都會這樣連線。

### 4.4 不同 Parser 真的可能不一樣

以 Python 標準函式庫的嚴格 IP parser 為例：

```python
import ipaddress

for candidate in ("127.1", "127.0.0.1"):
    try:
        print(candidate, "=>", ipaddress.ip_address(candidate))
    except ValueError:
        print(candidate, "=> rejected by strict IP parser")
```

在此示例中，`ipaddress.ip_address("127.1")` 會拒絕，而 `ipaddress.ip_address("127.0.0.1")` 會接受。

**重點是 Parser Differential**：驗證器可能把 `127.1` 當成不含被禁止文字的主機字串；另一個網路元件卻把它解讀為 `127.0.0.1`。

> **切勿過度推論**：`127.1` 不是所有 URL Parser、OS Resolver、代理、HTTP Client 的通用行為。實務上要以目標系統的**實際連線結果**判定。

---

## 5. 為什麼簡單 Blacklist 會被繞過？

假設開發者用了下列**錯誤範例**：

```javascript
function blockedByWeakBlacklist(rawUrl) {
  return rawUrl.includes("localhost") || rawUrl.includes("127.0.0.1");
}
```

以支援該 IPv4 表示法的 HTTP Client 為前提：

| 輸入 | 弱黑名單判斷 | 正規化後的主機 | 結果 |
|---|---|---|---|
| `http://127.0.0.1/` | 拒絕 | `127.0.0.1` | 被擋 |
| `http://localhost/` | 拒絕 | DNS/Resolver 依環境處理 | 被擋 |
| `http://127.1/` | 放行 | `127.0.0.1` | 可能繞過 |

**失效的根本原因不是「黑名單漏掉某個字串」這麼簡單，而是：**

```text
Security Validator 對原始文字進行判斷
                ≠
HTTP Client 對 URL 的標準化及連線決策
```

此現象可稱為 **Validation–Interpretation Mismatch** 或 **Canonicalization / Normalization Inconsistency**。

### Loopback 不只 `127.0.0.1`

IANA 將整個 `127.0.0.0/8` 登記為 IPv4 Loopback 範圍。防禦上應以正規化後的地址與 IP 範圍判斷，而不是只封鎖一個 IP 字串。

*補充：* `127.0.0.2` 是 Loopback 範圍，但目標服務如果只綁定 `127.0.0.1`，不表示用 `127.0.0.2` 就能成功連線。

---

## 6. 實務上要不要用 Loop 慢慢猜？先分清「猜什麼」

### A. Host Discovery / Enumeration：**找未知主機**

你已完成的另一題官方 Lab 要求找出 `192.168.0.X:8080` 中哪一台有 Admin 服務。此時變動的是**不同的目的地 IP**，使用受限範圍的逐筆探測具有明確目的。

```text
問題：內部 192.168.0.X 哪個 IP 有 Admin？
變數：X = 1...255（僅限官方 Lab 指定範圍）
觀察：狀態碼、回應長度、內容差異
歸類：Internal Host / Service Discovery
```

### B. Representation / Validation Bypass：**同一主機的不同寫法**

這題 `127.1` 的目標依然是 Loopback，並不是找另一台主機。

```text
問題：後端是否只封鎖字串 "127.0.0.1"？
假設：可能未正規化 IPv4 表示法
測試：少量已知的等價表示法
驗證：回應與實際連線行為
歸類：Input Validation / Parser Differential
```

### C. Domain Enumeration：**找哪個子網域存在**

這又是另一個問題，例如不同服務的 Hostname。它通常涉及授權的資產清單、DNS 紀錄、憑證透明度或企業內部資產盤點，不等同於 Loopback 變形。**不能因為發現 SSRF，就視為已獲准掃描任意內部網域。**

### 決策表：哪種情況要 Loop？

| 目標 | 建議方法 | 是否先 Loop？ |
|---|---|---|
| 想知道 `127.1` 代表什麼 | 讀規格、離線 Parser 比較 | **不用** |
| 想確認 `127.0.0.1` 是否被文字黑名單擋住 | 先做 Baseline，再少量已知等價寫法 | **不用** |
| 想找官方 Lab 指定網段的未知主機 | 在明確範圍內用工具列舉 | **可以** |
| 使用者輸入只能改商品 ID | 先看後端資料流，確認是否能控制 URL 目的地 | **不要先 Loop** |
| 想知道 Domain 在後端解析成什麼 | DNS / 後端觀測 / 連線日誌，必要時受控驗證 | **通常不用掃 IP** |
| 發現 IP/Path 的過濾規則很複雜 | 分析 Parser、正規化與單一控制變數 | **先小型、假設導向測試** |

### 推薦的 Hypothesis-driven Workflow

```mermaid
flowchart TD
    A[確認輸入可控制範圍] --> B[記錄正常請求 Baseline]
    B --> C{想回答什麼問題?}
    C -->|未知內部主機| D[確認明確授權的網段及服務]
    D --> E[受限 Host Enumeration]
    C -->|已知目標被字串封鎖| F[推測過濾與 URL 解析不一致]
    F --> G[少量等價表示法對照]
    C -->|只有 Domain| H[分析 DNS / Host Allowlist / Redirect]
    E --> I[比對 Response / 實際連線證據]
    G --> I
    H --> I
    I --> J[形成 Root Cause 與可修補建議]
```

### 不要把「產生 200」當成攻擊成功

驗證時至少分開記錄：

1. 外層 Browser/Burp → Web App 的 HTTP Status。
2. 後端 HTTP Client → 目標服務的連線是否建立。
3. 目標服務實際回應的內容與身份。
4. 是否確實跨越了原本的授權界線。
5. 狀態變更操作是否真的成功（官方 Lab 的 `Solved` 可作為額外證據）。

例如 `302 Found` 可能是成功操作後的重新導向，也可能是登入跳轉；**不能只憑狀態碼判定影響**。

---

## 7. 與你的 PortSwigger Lab 03 完整串起來

官方 Lab：**SSRF with blacklist-based input filter**，兩道過濾：

1. `127.0.0.1` / Loopback 相關目的地的阻擋。
2. `/admin` 相關路徑的阻擋。

官方教學中的分段觀察：

| 階段 | 測試目標（示意） | 要驗證的假設 |
|---|---|---|
| 1 | `http://127.0.0.1/` | 正規 Loopback 表示法遭阻擋 |
| 2 | `http://127.1/` | 縮寫形式是否能通過文字黑名單 |
| 3 | `http://127.1/admin` | Host 通過後，Path 是否另有檢查 |
| 4 | `http://127.1/%2561dmin` | 路徑檢查與後續解碼處理是否存在差異 |
| 5 | 官方 Lab 指定管理操作 | 驗證實際影響（僅於授權 Lab） |

> 本文重點是網域與 IP 表示法的邏輯。`%2561` 的完整 Double URL Encoding / 表單編碼細節，請參考你已完成的 SSRF Lab 03 獨立講義；它和 `127.1` 的主機正規化是**兩個不同的繞過層**。

### 與 Domain 情境結合

```text
正常：
stockApi=https://stockapi.inventory.example/api/stock
           │
           ├─若使用者只能選 productId → 先分析資料流，未必有 SSRF
           │
           └─若可控制完整 URL → 可改變後端的目標目的地
                                    │
                                    ├─Domain：通常會進入 DNS 解析流程
                                    │
                                    └─IP Literal / 特殊 IPv4 表示法：
                                       可能由 Parser 直接正規化為 IP
                                            │
                                            ▼
                                    驗證器與 HTTP Client 可能理解不同
                                            │
                                            ▼
                                     SSRF 防護可能失效
```

**最重要的因果關係**：`stockApi` 原本是不是 Domain，不會決定 `127.1` 有效與否；**後端接不接受被修改的值，以及連線端如何解析它**，才是決定因素。

---

## 8. Domain Allowlist 比 Blacklist 強，但也不是只比對字串就好

### 常見風險點

- 只用 `strings.Contains(host, "trusted.example")`：可能把不受信任的主機名稱誤認成被允許的主機。
- 只檢查最初的 URL，不處理 HTTP Redirect 後的目的地。
- 驗證時 DNS 得到公網地址，但連線時重新解析成不允許的內網地址（典型 TOCTOU / DNS Rebinding 風險）。
- 只檢查 IPv4，不處理 IPv6、IPv4-mapped IPv6 或特殊用途地址。
- 安全控制與實際 HTTP Client 使用不同解析邏輯、不同代理或不同 DNS。
- 內部 Admin 不做獨立的身分／角色授權，而單靠網路隔離。

### 建議的防禦架構

```mermaid
flowchart LR
    U[Untrusted Input] --> P[Strict Parse / Canonicalize]
    P --> A[Scheme + Exact Host Allowlist]
    A --> D[Resolve A + AAAA]
    D --> I[Validate Every Resolved IP]
    I --> C[Connect to Validated IP]
    C --> T[Preserve TLS SNI / Host / Cert Verification]
    T --> R[Response]
    C -. No unvalidated redirect .-> A
```

落地要求：

1. 最佳情況是只接受 `productId`、`storeId`，由後端決定固定服務位置。
2. 若必須接受外部 URL，採用精確的 Allowlist；不依賴簡單子字串封鎖。
3. 解析 A/AAAA 並驗證 IP 類型；檢查實際連線目的地，避免「驗證的地址」與「連線的地址」不同。
4. 在選定已驗證 IP 連線時，保留原始 Domain 的 HTTP Host、TLS SNI 與憑證檢查，不要為了安全政策而關閉 TLS 驗證。
5. 對 Redirect、Retry、Fallback 及代理轉送套用相同目的地政策。
6. 使用 Egress Firewall / Network Policy，限制 Web App 的網路可達性。
7. Admin 介面必須具備獨立身分驗證與授權；不能把來源為 Loopback 視為萬能 Admin 憑證。

OWASP SSRF Prevention Cheat Sheet 明確建議結合允許清單、DNS/IP 驗證及連線時的目的地控制，而不是只做關鍵字過濾。

---

## 9. White-hat 實務工作流程：如何把這件事寫成報告？

### Finding：Potential SSRF via user-controlled stock API URL

| 欄位 | 報告內容要點 |
|---|---|
| Entry Point | `POST /product/stock` |
| Source | `stockApi` 參數 |
| Expected Behavior | 僅查詢合法庫存服務 |
| Untrusted Control | 完整 URL / Host / Path / Query（依實際可控性填寫） |
| Sink | 後端 HTTP Client 發送請求 |
| Parser Observation | 文字檢查與地址正規化可能不一致 |
| Resolution Evidence | 若為 Domain，記錄後端實際 DNS 與連線目的地；不要套用本機 DNS 作唯一證據 |
| Observed Impact | 實際成功接觸哪些未授權服務；不要只寫「可能」就當成已利用 |
| Suggested Fix | 固定目的地；精確 Allowlist；連線時 IP 控制；Admin 授權；Egress Policy |

### Evidence Ladder：從懷疑到證明

```text
Level 0 看到 URL 參數                     → 疑似攻擊面
Level 1 確認能改變 URL                     → 可控輸入
Level 2 觀察到後端對目標發出 HTTP Request   → SSRF 核心能力
Level 3 成功存取原本受限制的內部資源      → 信任邊界失效
Level 4 在授權範圍內驗證真實影響          → 可重現的漏洞結論
```

**工程工作者的加值**：別只會重播 Payload；若有授權且可取得日誌，可以將 Web Access Log、HTTP Client Span、DNS Query、Socket Destination、Admin Audit Event 串成同一個 Trace ID，驗證防禦與偵測是否同時有效。

---

## 10. 常見誤解與正確修正

| 誤解 | 正確理解 |
|---|---|
| 「Domain 先 nslookup 才能 SSRF」 | 不一定；先確認是否可控完整 URL、後端如何解析 |
| 「nslookup Domain 是反向 DNS」 | Domain → IP 是正向；IP → PTR 是反向 |
| 「`127.1` 是另一台內網主機」 | 在支援相容表示法的 Parser 中，它可能代表 `127.0.0.1` |
| 「`127.1` 一定要用 brute force 找出來」 | 不需要；可從 URL/IPv4 Parser 行為推導 |
| 「127.x 都等於 127.0.0.1」 | 不對，整個 `/8` 是 Loopback；但不同地址不等於同一地址 |
| 「Chrome 的 `URL()` 正規化了，Go/Python 就一定一樣」 | 不對；應分別驗證各語言與 HTTP Client |
| 「Blacklist 沒寫 127.1，加上字串就修好」 | 不夠；應對正規化後的目的地與實際連線 IP 做控制 |
| 「HTTP 200 一定代表找到內部 Admin」 | 不一定；需檢查內容及實際操作結果 |
| 「使用 Domain Allowlist 就不會有 DNS Rebinding」 | 不一定；仍需確保驗證與連線使用一致目的地 |
| 「SSRF 一定能拿到內部 Response」 | 不對；存在 Blind SSRF 與不回傳結果的情境 |

---

## 11. 自測題（先回答，再看答案）

**Q1.** 原始值是 `https://stockapi.inventory.example/stock`。若你只能控制 `productId=5`，可以直接推論存在 SSRF 嗎？為什麼？

**Q2.** 為什麼 `nslookup stockapi.inventory.example` 在你的 Mac 上的結果，不能完全代表 Web Backend 最後的目的地 IP？

**Q3.** 在符合 WHATWG 的 HTTP URL Parser 中，`127.1` 通常正規化為什麼？`127.2` 又如何？

**Q4.** 「掃 192.168.0.1–255 找 Admin」和「測試 127.1 是否繞過 127.0.0.1 黑名單」，本質差別在哪？

**Q5.** 如果字串黑名單先檢查原始 URL，但 HTTP Client 之後正規化 Host，可能產生什麼安全問題？

**Q6.** 如果 URL Domain 在驗證時解析到公網 IP，連線時卻解析到內網 IP，屬於哪一類風險？該在哪個階段做控制？

**Q7.** 為什麼僅把管理服務綁定 `127.0.0.1` 還不夠？

**Q8.** 在證據報告中，為什麼「能修改 stockApi」不等同於「已證明可未授權存取內網」？

<details>
<summary>參考解答（完成後展開）</summary>

1. **不能。** 控制商品 ID 未必能改變後端請求目的地；要先追資料流。
2. Backend 可能使用不同 DNS、Resolver、代理、K8s Service Discovery 或 Split-Horizon DNS。
3. `127.1 → 127.0.0.1`；`127.2 → 127.0.0.2`。不是所有 Parser 都支援。
4. 前者是**未知主機的 Discovery**；後者是**已知目的地的表示法／驗證繞過**。
5. **Validation–Interpretation Mismatch**；黑名單允許了最終指向受限制地址的請求。
6. DNS Rebinding / TOCTOU；必須在**實際連線時**驗證並約束 IP，Redirect / Retry 同理。
7. 後端 SSRF 可以利用相同網路環境的 Loopback 可達性；Admin 仍需獨立授權。
8. 完整利用要證明後端真的請求、目標可達且原有存取邊界失效，不能只因參數可改就下結論。

</details>

---

## 12. 推薦的延伸練習（不需掃描真實服務）

1. 用 Node.js `new URL()` 離線比較 `127.0.0.1`、`127.1`、`127.2` 與單一十進位形式的 `hostname`。
2. 用 Python `ipaddress.ip_address()` 驗證嚴格 IP Parser 與 URL Parser 的差異。
3. 自行畫出 Web App → DNS → HTTP Client → Stock Service 的 sequence diagram，指出哪段是信任邊界。
4. 在自有 Docker Lab 實作一個只用 `includes("127.0.0.1")` 的**故意脆弱**檢查器，再將它重構為固定目標或 Allowlist 設計，對照輸入與目的地判斷。
5. 為自建 App 記錄 `rawURL`、`normalizedHost`、`resolvedIPs`、`connectedRemoteAddr`，觀察不同解析層是否一致；正式系統須去敏與保護個資。

---

## 參考來源（官方／標準）

1. [PortSwigger — SSRF with blacklist-based input filter](https://portswigger.net/web-security/ssrf/lab-ssrf-with-blacklist-filter)：官方 Lab 將 `127.1` 與 `%2561` 作為兩道不同過濾的觀察／繞過。
2. [WHATWG URL Standard — Host parsing / IPv4 parsing](https://url.spec.whatwg.org/#concept-ipv4-parser)：定義 Host Parser、IPv4 Parser 與非四段數字的處理。
3. [OWASP — Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)：Domain/IP Allowlist、DNS 與連線時的驗證、Redirect 與防護策略。
4. [IANA — IPv4 Special-Purpose Address Space](https://www.iana.org/assignments/iana-ipv4-special-registry)：`127.0.0.0/8` 為 Loopback。

---

## 一頁記憶卡

**實務 SSRF = 控制後端的「目的地」，不是單純得到一個 URL。**

```text
Domain URL 是否導致 SSRF？
  └─ 先判斷是否能控制 Host / Scheme / Port / Path
       └─ 若是 Domain，理解 Backend DNS Resolution
            └─ 若被擋，研究 Validation 與 Parser 的落差
                 ├─ 127.0.0.1 → 127.1：等價地址表示法（不是猜主機）
                 ├─ /admin → 編碼路徑：另一個獨立的檢查層
                 └─ 最終必須以實際連線與可重現影響為證據
```

**遇到防禦先提假設、驗證小量變體；只有遇到「未知主機／未知資產」且已取得明確測試授權，才考慮範圍受限的列舉。**
