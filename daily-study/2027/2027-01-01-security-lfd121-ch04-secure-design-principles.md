---
date: 2027-01-01
domain: security
platform: Linux Foundation
course: LFD121 Developing Secure Software
unit: Ch4 Secure Design Principles（Secure Design Basics）
owner: fullstack-工程師
fact_check: jounalist-pass
legal_check: legal-pass
est_minutes: 40
---

# LFD121｜第 4 章 Secure Design Principles

## 1. 學習目標
讀完本單元後，你應該能：
- 說出課程介紹的 8 項 Saltzer & Schroeder 設計原則，並各舉一個實作例子。
- 說明 least privilege 的實作方式，以及它和 separation of privilege 的差別。
- 判斷一個安全檢查是不是放在可信任的環境，並指出常見的「可被繞過」警訊。
- 解釋 TOCTOU 競態問題，並說出至少兩種避免方法。
- 說明 hardening、保密、只信任可信通道、資料和控制分離這幾項額外原則。

## 2. 概念樹
- 設計的基本觀念
  - design：把軟體切成合作的元件；會隨功能改變而反覆修改
  - design principle：經驗法則，不保證安全，彼此可能衝突，偶爾有合理例外
  - trust boundary、attack surface、mutually suspicious design、sandbox
- Saltzer & Schroeder 原則（課程列 8 項，沒有寫總數）
  - least privilege、complete mediation、economy of mechanism、open design
  - fail-safe defaults、separation of privilege、least common mechanism、psychological acceptability
  - 反模式：security through obscurity；obfuscation 和 minification 不算安全措施
- 實作 least privilege（課程列 9 種做法）
  - 能不給特權就不給；權限和資料存取最小化；盡早永久放掉特權；放不掉就縮短持有時間
  - 拆模組、縮小 attack surface、驗證所有輸入、用 sandbox、收緊檔案和資源權限
  - 陷阱：例外處理可能跳過放掉特權的程式碼
- 可信任環境的鐵則
  - 必須被信任的程式碼，就得在可信任的環境裡執行
  - 5 個警訊：HTML 驗證、client-side 程式碼、mobile app、client 直連資料庫、可被劫持的網路通道
  - client 端檢查只用來即時提示，所有安全檢查都要在 server 端再做一次
  - 想在不可信的機器上跑可信的程式（homomorphic encryption、SGX、遊戲反作弊）通常效果不佳
- 其他原則（課程列 5 項，也沒有寫總數）
  - 避免 race condition／TOCTOU
  - hardening（例：CSP、ASLR）
  - keep secrets secret
  - 只信任可信的通道（TLS、SSH）
  - 資料和控制分離

## 3. 定義和公式
| 名詞（English） | 中文 | 一句話定義（自己的話） |
|---|---|---|
| Trust boundary | 信任邊界 | 可信任元件和不一定可信的元件之間的分界。 |
| Attack surface | 攻擊面 | 攻擊者碰得到的所有操作入口，例如 API、開著的 port。 |
| Least privilege | 最小權限 | 每個人和每支程式只拿到完成工作所需的最少權限。 |
| Complete mediation | 完全中介 | 每一次存取都要檢查，而且檢查機制不能被繞過。 |
| Economy of mechanism | 機制精簡 | 安全關鍵的部分越小越簡單越好，才容易審查。 |
| Open design | 公開設計 | 假設機制是公開的，安全只靠少數容易更換的秘密。 |
| Fail-safe defaults | 安全預設 | 預設就是安全狀態，不確定時一律拒絕。 |
| Separation of privilege | 權限分離 | 存取需要兩個以上條件同時成立，例如 2FA。 |
| Least common mechanism | 最少共用機制 | 減少不同權限的使用者共用同一套機制或資源。 |
| Psychological acceptability | 心理可接受性 | 安全功能要好用，使用者才會正確地一直用。 |
| TOCTOU | 檢查時和使用時不一致 | 檢查權限之後、真正動作之前，狀態被改掉，造成未授權的操作。 |
| Sandbox | 沙箱 | 刻意限制程式能做什麼的執行環境。 |

本單元沒有公式。

## 4. 例題
**題目：** 一個 Next.js 管理後台，前端在「刪除使用者」按鈕上用 JavaScript 檢查登入者是不是 admin，不是就把按鈕藏起來；後端的 `DELETE /api/users/:id` 只檢查有沒有登入。請指出違反了哪些原則，並提出修正。

**解法：**
1. 權限檢查放在瀏覽器，而瀏覽器由使用者控制。任何已登入的人都能直接打 API 刪人，這違反 complete mediation，也踩到課程的「client-side 程式碼」警訊。
2. 後端只檢查「有沒有登入」，沒檢查「能不能刪」，一般使用者等於拿到了刪除權限，違反 least privilege。
3. 修正：後端每次收到刪除請求都檢查角色是不是 admin，不是就拒絕（fail-safe defaults）。前端隱藏按鈕可以保留，但只當作介面提示。執行刪除的資料庫帳號也只授予必要的權限。

**結論：** 安全檢查要放在可信任的 server 端，而且每次都檢查。前端檢查只是使用體驗，不算安全控制。

## 5. 自我檢測（5 題，自己出題）
1. 一個服務需要綁定 443 port，所以用 root 啟動。依課程的 least privilege 做法，啟動之後應該怎麼處理？
2. 某系統要求「主管核准 + 申請人本人操作」才能調高額度。這是 least privilege 還是 separation of privilege？
3. 一個產品把加密演算法寫成自家秘密，拒絕公開，說這樣比較安全。這違反哪一項原則？安全應該建立在什麼上？
4. 以下 Python 片段有什麼問題？`if os.access(path, os.W_OK): f = open(path, "w")`
5. 為什麼課程說在 server 上用 CSP 禁止 inline script，是「資料和控制分離」的例子？

<details>
<summary>答案</summary>

1. 綁定 port 之後立刻永久放掉 root 權限，改用專用的低權限帳號繼續執行。如果放不掉，至少縮短持有特權的時間。
2. Separation of privilege：需要兩個條件同時成立，只破一個不夠。
3. 違反 open design，也就是依賴 security through obscurity。安全應該只依賴少數容易更換的秘密，例如金鑰，而不是演算法保密。
4. TOCTOU：`access()` 檢查完到 `open()` 之間，檔案可能被換掉（例如換成 symlink）。應該直接 `open()` 讓系統在開檔時檢查；建立新檔時用獨佔模式（Python 的 `"x"` 或 `O_EXCL`），暫存檔用 `tempfile`。
5. CSP 讓注入頁面的 inline script 不被執行，script 只能從指定的可信來源載入，所以攻擊者塞進來的內容沒辦法變成可執行的程式碼。

</details>

## 6. 和既有領域的連結
- **COMPSCI5018P MVP**：API key 分 check 和 admin 兩種角色是 least privilege；每次 Check 都驗 key 是 complete mediation；寫不進 audit 就拒絕是 fail-safe defaults；server 強制 TLS 對應「只信任可信的通道」。
- **CCSP**：least privilege、separation of duties、defense in depth 是 Domain 3（Cloud Platform & Infrastructure Security）和 Domain 4（Cloud Application Security）反覆出現的考點；secure SDLC 的設計階段也在 Domain 4。
- **App Support／Junior Backend 面試**：「前端驗證夠不夠」、「為什麼服務不要用 root 跑」都是常見題，例題和第 1 題可以直接當回答骨架。

## 7. 來源
- 原課程單元：[LFD121 Ch4 Secure Design Basics](https://trainingportal.linuxfoundation.org/learn/course/developing-secure-software-lfd121/secure-design-principles/secure-design-basics-1?page=1)（需登入 LF 帳號，免費報名）
- Saltzer & Schroeder, "The Protection of Information in Computer Systems"（1975）：[線上版（MIT）](https://web.mit.edu/Saltzer/www/publications/protection/)。原文在 8 項原則之外，另列 work factor 和 compromise recording 兩項「適用不完全」的原則，課程沒有收進這 8 項。
- [CWE-276 Incorrect Default Permissions](https://cwe.mitre.org/data/definitions/276.html)、[CWE-362 Race Condition](https://cwe.mitre.org/data/definitions/362.html)、[CWE-377 Insecure Temporary File](https://cwe.mitre.org/data/definitions/377.html)
- [MDN Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)
