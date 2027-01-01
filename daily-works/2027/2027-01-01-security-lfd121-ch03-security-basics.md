---
date: 2027-01-01
domain: security
platform: Linux Foundation
course: LFD121 Developing Secure Software
unit: Ch3 Security Basics（Security Fundamentals）
owner: fullstack-工程師
fact_check: jounalist-pass
legal_check: legal-pass
est_minutes: 40
---

# LFD121｜第 3 章 Security Basics

## 1. 學習目標
讀完本單元後，你應該能：
- 用 CIA 三要素加上 I&A、authorization、auditing、non-repudiation，替一個系統列出安全需求。
- 分清楚 security 和 privacy，並說出 GDPR 的 7 個原則和課程列出的 6 項權利（GDPR Art. 15–22 通常整理成 8 項）。
- 說明風險管理的流程，以及 accept、avoid、transfer、control 四種處理方式各適合什麼情況。
- 解釋 defense-in-breadth：安全要放進需求、架構、套件、實作、驗證、部署每個階段。
- 區分 CVE 和 CWE，並說明 timed coordinated disclosure 怎麼運作。

## 2. 概念樹
- 安全需求
  - CIA：confidentiality、integrity、availability
    - availability 很少能做到絕對，目標是撐住過載、能擴充、能快速恢復，並有離線備份
  - 支援機制：I&A（建議 2FA）、authorization（規則本身也要防竄改）、auditing／logging、non-repudiation
  - 描述需求的工具：subject／object、use case／abuse case／misuse case、attacker model、Common Criteria Part 2
  - trust 和 trustworthy 不同：前者是決定依賴，後者是真的值得依賴
- Privacy
  - 最簡單的做法是不收個資；要收就只收必要的，並依法保護
  - 法規：美國依產業或州分散（FERPA、HIPAA、COPPA、FACTA、Privacy Act、CalOPPA、CCPA）；歐盟 GDPR：EU 境內業者一律適用（Art. 3(1)）；非 EU 業者對 EU 境內的人提供服務或監控其行為時適用（Art. 3(2)）；國籍不是判斷標準
  - GDPR：角色（data subject、controller、processor）、7 原則、6 權利（依課程歸納；Art. 15–22 通常整理成 8 項）、合法基礎、profiling
  - telemetry 要讓使用者知道送了什麼、送給誰，並能控制
- 風險管理
  - 流程：規劃、識別、分析（可能性和嚴重度）、處理、監控並持續降低
  - 四種處理：accept、avoid、transfer、control
  - security mindset：先想系統會怎麼被濫用；安全是持續的過程，不是買來的產品
- 開發流程
  - defense-in-breadth 六個階段：需求、架構、可重用元件（供應鏈）、實作、驗證、部署
  - CI、continuous delivery、continuous deployment、DevOps、DevSecOps、GitOps
  - pipeline 裡加安全掃描，但工具取代不了設計和 code review
- Protect／Detect／Respond
  - NIST CSF 1.1 的五個功能（CSF 2.0 於 2024-02 新增 Govern，共六個）濃縮成三個；至少要有 logging（偵測）和備份（恢復）
- 漏洞
  - 定義：沒達成安全需求；backdoor、logic bomb 是刻意的例子
  - timed coordinated disclosure：私下回報、embargo、期限到就公開
  - CVE（具體產品的具體漏洞）vs CWE（漏洞類型）；CNA、NVD；OWASP Top 10、CWE Top 25

## 3. 定義和公式
| 名詞（English） | 中文 | 一句話定義（自己的話） |
|---|---|---|
| Confidentiality | 機密性 | 只有被授權的人看得到資料。 |
| Integrity | 完整性 | 只有被授權的人能新增、修改或刪除資料。 |
| Availability | 可用性 | 系統遭受攻擊時仍能持續提供服務。 |
| Non-repudiation | 不可否認性 | 事後能證明某個動作是誰做的。 |
| Identification & Authentication (I&A) | 識別與鑑別 | 使用者先宣稱身分，再提出證明（密碼、硬體金鑰）。 |
| Authorization | 授權 | 決定每個身分可以做哪些事的規則。 |
| Abuse case | 濫用案例 | 描述行為者如何透過互動傷害系統或利害關係人。 |
| Personal data | 個人資料 | 能識別或連結到特定個人的任何資訊。 |
| Controller / Processor | 控制者／處理者 | 決定為何及如何處理個資的一方／替控制者處理個資的第三方。 |
| Risk management | 風險管理 | 找出、評估、排序風險，再有效分配資源降低其可能性或影響。 |
| Defense-in-breadth | 全流程防禦 | 安全放進開發的每個階段，而不是最後才補一道。 |
| CVE | 公開漏洞編號 | 某個公開發布產品中某個已揭露漏洞的唯一編號。 |
| CWE | 弱點類型 | 一種會在許多產品中重複出現的漏洞類別。 |
| Timed coordinated disclosure | 限時協調揭露 | 先私下通知供應商並給修補期限，期限到再公開細節。 |

本單元沒有公式。

## 4. 例題
**題目：** 你在做一個政策判斷 API，每次 Check 都同步寫一筆 audit 紀錄到 Postgres，寫不進去就拒絕請求（fail-closed）。請判斷這個設計主要服務哪些安全需求，又犧牲了哪一項。

**解法：**
1. 每筆決策都留下「何時、哪把 key、做了什麼」的紀錄，這支援 auditing 和可追究性。但這還不等於 non-repudiation：`subject` 是 client 自己填的欄位，身分只認到 API key 的角色（check 或 admin），認不到個人；append-only 也只是應用程式慣例，DB 沒有 trigger 擋 UPDATE 或 DELETE。
2. 寫不進紀錄就拒絕，代表寧可不服務也不留下無紀錄的決策，保住 integrity 和可追究性。
3. 代價是資料庫一掛，整個 API 就停擺，這會傷到 availability，延遲也會受同步寫入影響。

**結論：** 這個設計優先 auditing、可追究性和 integrity，接受 availability 與延遲的代價。它還做不到完整的 non-repudiation，因為缺少個人層級的身分驗證和防竄改的紀錄（例如 DB trigger 或簽章），這兩項都列在 post-MVP。這題剛好示範 auditing 和 non-repudiation 的差別。這些取捨本身就是風險管理中的 accept，應該寫進文件讓利害關係人知道。

## 5. 自我檢測（5 題，自己出題）
1. 一個電商網站被 DDoS 打掛 20 分鐘，之後自動恢復。這影響的是 CIA 哪一項？課程為什麼說這一項很少能做到絕對？
2. 公司把登入交給外部 IdP（例如 Google SSO），從風險管理的角度，這屬於 accept、avoid、transfer、control 的哪一種？
3. 一位住在台灣的台灣公民，在德國出差時使用一個 EU 公司的 app。GDPR 保護他的資料嗎？判斷依據是什麼？
4. CVE-2014-0160 和 CWE-125 差在哪裡？請用一句話說明兩者的關係。
5. 只做 protection、不做 detection 和 response，會有什麼問題？

<details>
<summary>答案</summary>

1. Availability。財力足夠的攻擊者用 DDoS 總能讓網站暫時失效，所以目標是撐住過載、暫時擴充並快速恢復，而不是保證永不中斷。
2. Transfer。把鑑別的責任轉給另一個系統；同時仍要控管和 IdP 的整合設定。
3. 保護。依據是 Art. 3(1)：這是 EU 公司的 app，controller 在 EU 有據點，不管資料主體在哪裡都適用。國籍不是判斷標準。
4. CVE-2014-0160 是 OpenSSL 的一個具體漏洞（Heartbleed），CWE-125 是一整類弱點（Out-of-bounds Read，越界讀取），NVD 把 Heartbleed 的 Primary 歸為這一類；CVE 是具體事件，CWE 是它所屬的類別。
5. 攻擊者一旦突破防護，就能在系統裡不受察覺地行動，團隊也無法追查或恢復；恢復本身也要先能偵測到事件。

</details>

## 6. 和既有領域的連結
- **CCSP**：CIA、I&A、logging、GDPR 角色與原則、風險處理四選項，對應 Domain 1（Cloud Concepts, Architecture and Design）、Domain 5（Cloud Security Operations，logging 與事件回應）和 Domain 6（Legal, Risk and Compliance）。這章可以當 CCSP 考前的快速複習。
- **COMPSCI5018P MVP**：例題就是這個 MVP 的同步 fail-closed audit 設計；架構稿 §20 的 STRIDE 分析（spoofing、tampering、repudiation）和本章的 I&A、integrity、non-repudiation 一一對應；其中 repudiation 目前列為殘留風險（R1）。
- **SLSA／供應鏈**：defense-in-breadth 的「可重用元件」階段就是 LFS182 Sigstore 要處理的問題，下一門課會接著讀。

## 7. 來源
- 原課程單元：[LFD121 Ch3 Security Fundamentals](https://trainingportal.linuxfoundation.org/learn/course/developing-secure-software-lfd121/security-basics/security-fundamentals?page=1)（需登入 LF 帳號，免費報名）
- 課程頁：[LFD121 Developing Secure Software](https://trainingportal.linuxfoundation.org/courses/developing-secure-software-lfd121)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [GDPR 官方條文（EUR-Lex）](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [NVD CVE-2014-0160](https://nvd.nist.gov/vuln/detail/CVE-2014-0160)、[NIST CSF 2.0 發布公告](https://www.nist.gov/news-events/news/2024/02/nist-releases-version-20-landmark-cybersecurity-framework)
- [CVE](https://www.cve.org/)、[CWE](https://cwe.mitre.org/)、[OWASP Top 10](https://owasp.org/www-project-top-ten/)
