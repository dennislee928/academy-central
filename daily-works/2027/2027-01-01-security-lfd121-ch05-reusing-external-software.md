---
date: 2027-01-01
domain: security
platform: Linux Foundation
course: LFD121 Developing Secure Software
unit: Ch5 Reusing External Software（Using External Software Securely）
owner: fullstack-工程師
fact_check: jounalist-pass
legal_check: legal-pass
est_minutes: 45
---

# LFD121｜第 5 章 Reusing External Software

## 1. 學習目標
讀完本單元後，你應該能：
- 說明外部軟體（dependency、transitive dependency、extension）為什麼會大幅影響產品的安全。
- 用 OpenSSF Concise Guide 的幾大類問題，評估一個開源套件值不值得引入。
- 在下載和安裝前辨認 typosquatting，確認拿到的是正確的套件。
- 說明持續更新 dependency 的做法，以及為什麼要避免 local fork。
- 說明為什麼要避開或替換 deprecated／obsolete interface，以及自己淘汰介面時該怎麼過渡。

## 2. 概念樹
- 外部軟體的範圍
  - OS、container runtime、framework、library、extension／plugin／theme、開發工具
  - 挑選外部軟體可以看成設計的一部分，也可以看成 supply chain 的一部分
  - 每多一個 dependency（包含它自己的 transitive dependency），attack surface 就變大
- 選擇階段：OpenSSF Concise Guide for Evaluating Open Source Software
  - 課程沒有寫總數；頁面上分 7 類
  - Initial Assessment、Maintenance & Sustainability、Security Practices、Usability & Security、Adoption & Licensing、Practical Testing、Code Evaluation
  - 課程說大部分問題也適用 closed source 軟體
  - 反模式：hype-driven development（因為流行或大公司在用就選）
- 下載和安裝階段
  - 確認名稱完全正確，防 typosquatting（課程列 a、b、c 三項檢查：名稱是否有誤導性的改動、熱門程度、發布日期）
  - 從可信的來源取得，忽略廣告搜尋結果
  - SBOM：拿來評估元件，也提供給自己的使用者；跨生態系的格式有 SPDX、SWID、CycloneDX
- 更新階段（課程列 6 項做法，沒有寫總數）
  - 用 package manager、版本控制、build tool、自動化測試追蹤和更新元件
  - 只依賴有文件、有支援的介面
  - 把元件和底層平台的更新都當成常態流程
  - 避免 local fork，需要的修改回饋給 upstream
  - 元件保持合理的新版本
  - 監控所有使用中版本的已知漏洞（後面章節會談 SCA）
- 調整使用方式
  - 能做到就避開或替換 obsolete interface
  - 自己淘汰介面時，新舊版本並存一段夠長的過渡期，逼太快反而讓使用者延後更新
- 總結：每一個 dependency 都要當成自己安全邊界的一部分

## 3. 定義和公式
| 名詞（English） | 中文 | 一句話定義（自己的話） |
|---|---|---|
| Dependency | 相依套件 | 產品執行或建置時要用到、由別人寫的軟體。 |
| Transitive dependency | 間接相依 | 你的 dependency 自己又依賴的套件，你可能根本沒直接選過它。 |
| Supply chain | 軟體供應鏈 | 從別人的程式碼、工具到你交付的產品之間，所有會經手的環節。 |
| Typosquatting | 仿冒名稱攻擊 | 用和熱門套件或網域很像的名字發布惡意內容，等人打錯或看錯。 |
| SBOM | 軟體物料清單 | 列出一個軟體由哪些元件組成、元件又包含什麼的清單。 |
| Assurance case | 安全論證文件 | 說明一個軟體為什麼可以被認為安全的文件。 |
| LTS（Long Term Support） | 長期支援版 | 維護者承諾在較長時間內持續修補的版本。 |
| Local fork | 本地分支 | 自己改過、沒有回饋上游的開源專案副本，之後很難合併上游的安全修補。 |
| Deprecated interface | 已淘汰介面 | 元件已經有替代、或預計移除的介面，有時淘汰原因就是安全問題。 |
| SCA（Software Composition Analysis） | 軟體組成分析 | 找出專案用了哪些元件、並比對已知漏洞的做法；本章只提到名字。 |

本單元沒有公式。

## 4. 例題
**題目：** 你要在 Go 寫的 API server 加 YAML 解析。搜尋後找到兩個候選：A 套件有 3 位來自不同公司的 maintainer，最近 12 個月有持續 commit 和 release，版本 v3.x，有 OpenSSF Scorecard 分數；B 套件名字和 A 只差一個字母，版本 0.2.1，半年前才出現，只有 1 位 maintainer，README 要你執行一段安裝腳本。請用本章的方法判斷該選哪個，並說明引入之後要做什麼。

**解法：**
1. Initial Assessment：先問是不是真的需要新套件（標準函式庫或現有 dependency 能不能做）。需要的話，B 名字和 A 幾乎一樣、又很新，符合 typosquatting 的三個警訊（名稱很像、熱門度低、發布日期新），要先排除。
2. Maintenance & Sustainability：A 有多位不同組織的 maintainer、12 個月內有活動和 release，版本號不是 0 開頭；B 全部不符合。
3. Code Evaluation：B 要求執行安裝腳本，正是惡意程式常見的藏身處，不該在主機上直接跑。
4. 結論選 A，並在 `go.mod` 固定版本、讓 `go.sum` 驗證內容、在 CI 跑測試，加上已知漏洞監控（例如 Go 官方的 `govulncheck`），定期更新，不要自己 fork 修改。

**結論：** 選套件先確認「真的需要、名字正確、有人維護」，引入後把更新和漏洞監控排進日常流程。

## 5. 自我檢測（5 題，自己出題）
1. 為什麼說每增加一個 dependency，attack surface 就變大？請提到 transitive dependency。
2. 套件 `requests` 和 `reqeusts`、`request5` 同時出現在搜尋結果裡，你會用哪三項檢查確認誰是正牌？
3. 某團隊為了修一個小 bug，把開源 library 複製進自己的 repo 修改，之後一直沒更新。依本章，這有什麼風險？比較好的做法是什麼？
4. SPDX、SWID、CycloneDX 共同的用途是什麼？對提供軟體的一方和使用軟體的一方各有什麼好處？
5. 你維護的 API 要淘汰舊的 `/v1/login`，因為它有安全缺陷。依本章，應該怎麼安排過渡？

<details>
<summary>答案</summary>

1. 因為你的系統會執行 dependency 的程式碼，而 dependency 又會帶進它自己依賴的套件。其中任何一個被入侵或藏有漏洞，都可能危及你的系統，所以每多一個，攻擊者可下手的地方就多一些。
2. 看名稱有沒有誤導性的改動（字母調換、數字代替字母、大小寫、外觀相似的 Unicode 字元）、比較熱門程度（下載量、被多少套件依賴），以及看發布日期（正牌通常存在比較久）。同時忽略廣告搜尋結果。
3. 這是 local fork：上游之後發布的安全修補很難合併回來，團隊等於自己接手維護卻沒有追蹤漏洞。比較好的做法是把修改回饋給 upstream，之後用正常的方式更新版本。
4. 它們都是 SBOM 格式，用來描述一個軟體由哪些元件組成。提供方可以交給使用者一份元件清單；使用方可以據此評估元件，並在出現已知漏洞時查出自己有沒有受影響。
5. 先推出新介面，新舊兩個版本並存一段足夠長的過渡期，清楚公告淘汰時程和遷移方式。逼使用者太快改，反而可能讓他們拒絕或延後更新。因為舊介面有安全缺陷，過渡期間也要評估風險、盡量縮短暴露時間。

</details>

## 6. 和既有領域的連結
- **COMPSCI5018P MVP**：Go module 的 `go.mod`／`go.sum` 就是鎖版本和驗證內容；README 的 license 表已經標明「verified against go.mod (Go deps)」，對應本章 Adoption & Licensing 的 license clarity。之後可以評估加入 `govulncheck` 和產出 SBOM（屬於 post-MVP，不是現在的範圍）。
- **CCSP**：supply chain 風險、第三方和開源元件管理、SBOM 屬於 Domain 4（Cloud Application Security）；供應商和第三方風險也會出現在 Domain 6（Legal, Risk and Compliance）。
- **App Support／Junior Backend 面試**：「怎麼選一個開源套件」、「log4j 這類事件發生時你怎麼查自己有沒有中」都是常見題，例題和第 4 題可以當回答骨架。

## 7. 來源
- 原課程單元：[LFD121 Ch5 Using External Software Securely](https://trainingportal.linuxfoundation.org/learn/course/developing-secure-software-lfd121/reusing-external-software/using-external-software-securely?page=1)（需登入 LF 帳號，免費報名）
- [OpenSSF Concise Guide for Evaluating Open Source Software](https://best.openssf.org/Concise-Guide-for-Evaluating-Open-Source-Software)
- [OpenSSF Scorecard](https://scorecard.dev/)、[deps.dev](https://deps.dev/)
- SBOM 格式：[SPDX](https://spdx.dev/)、[CycloneDX](https://cyclonedx.org/)、[SWID（NIST）](https://csrc.nist.gov/projects/software-identification-swid)
- [Go 漏洞管理與 govulncheck](https://go.dev/doc/security/vuln/)（例題用，非課程內容）
