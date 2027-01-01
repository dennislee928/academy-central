# 資安：SLSA 供應鏈完整性、Provenance 與 Build / Source Track（試跑）

- 日期：2027-01-01（每日研讀試跑，批次 D）
- 領域：security（Tier 2，輪替順序 18）
- 主題 slug：slsa-supply-chain-provenance

## 1. 主題與為什麼重要

SLSA（Supply-chain Levels for Software Artifacts）是一套用來提升軟體供應鏈完整性的分級規格。SLSA 1.2 的威脅總覽把完整性定義為防止軟體生命週期任一階段被竄改或未經授權修改，並分成 source integrity 與 build integrity，另有次要的 availability 關注。

對熟悉雲端與 DevSecOps 的工程師，重點不在「要不要簽章」，而在簽章與 provenance 到底能證明什麼、不能證明什麼。SLSA 的分級正是依「攻擊者要偽造 provenance 或逃避驗證有多難」來區分保證強度。

版本說明：slsa.dev 上的 v1.0 頁面標示 Status: Retired，並指向目前版本 1.2。本篇以 1.2 為準。1.2 相較 1.1 的主要變更是加入 Source Track。

## 2. 核心概念

### 2.1 Track 與 Level

SLSA 由多個 track 組成，每個 track 處理不同威脅，有自己的要求。分成 track 的目的，是讓某一方面的進展不必被另一方面卡住，也讓規格可以新增 track 而不使既有等級失效。

### 2.2 Build Track（SLSA 1.2）

Provenance 描述是誰建置了 artifact、用了什麼流程、輸入是什麼。

| 等級 | 要求摘要 | 重點 |
|---|---|---|
| Build L0 | 無要求，代表沒有 SLSA | 不適用 |
| Build L1 | 存在描述如何建置的 provenance | 防止錯誤、文件化 |
| Build L2 | 由 hosted build platform 產生並簽署 provenance | 防止建置後被竄改 |
| Build L3 | 強化的建置平台 | 防止建置過程中被竄改 |

- L1：provenance 可以不完整或未簽署，容易被繞過或偽造；但搭配驗證可以防止發布流程中的錯誤，例如從上游 repo 不存在的 commit 建置。
- L2：建置在專用基礎設施上執行，而不是個人工作站；provenance 由平台本身產生並簽署；consumer 必須驗證 provenance 的真實性。規格說偽造需要明確的攻擊，但這種攻擊可能很容易執行，主要嚇阻不成熟的攻擊者或面臨法律、財務風險的人。
- L3：平台必須防止不同的 build run 互相影響（即使在同一專案內），並防止使用者定義的建置步驟取得簽署 provenance 的秘密資料。規格說 L3 適用於大多數軟體發布，但通常需要對既有建置平台做重大修改。

### 2.3 Source Track（SLSA 1.2 新增）

| 等級 | 要求摘要 | 重點 |
|---|---|---|
| Source L1 | 使用版本控制系統 | 產生可精確引用的離散 source revision |
| Source L2 | 保存變更歷史並產生 source provenance | 透過強制控制與證據確保歷史可靠 |
| Source L3 | 強制執行組織的技術控制 | 讓 consumer 知道有哪些被保證的技術控制 |
| Source L4 | 要求 code review | 提升程式品質並抵抗內部威脅 |

Source Track 規格說明：某個 branch 開始採用或提升等級時，只對該 revision 之後的管理方式做出聲明，不對先前的 revision 做任何聲明。

### 2.4 驗證模型

Build Track 的主要目的，是讓 consumer 能驗證 artifact 是否如預期建置：consumer 需要知道某個套件「預期的 provenance」應該長什麼樣，再與實際 provenance 比對。規格把預期如何定義、接受哪種格式、是否使用 reproducible builds、何時驗證、失敗時怎麼處理等細節，留給各生態系或組織決定。

## 3. 重點發現與分析

### 3.1 威脅對照

SLSA 1.2 威脅總覽列出供應鏈各環節的真實案例，並說明 SLSA 能如何協助：

- Build process：SolarWinds 事件中，攻擊者入侵建置平台並植入在每次建置時注入惡意行為的程式。較高的 Build 等級對建置平台有更強的安全要求。
- Artifact publication：Codecov 事件中，攻擊者用外洩的憑證把惡意 artifact 上傳到 GCS bucket。provenance 可以顯示該 artifact 不是以預期方式從預期的 source repo 建置。
- External build parameters：The Great Suspender 事件中，發布的軟體並非由宣稱的原始碼建置。符合 SLSA 的建置伺服器會產生指出實際使用原始碼的 provenance。
- 規格也明說 SLSA 目前並未處理所有列出的威脅，例如惡意的 producer（閉源軟體）、typosquatting、使用階段的預設憑證問題。

### 3.2 與 NIST SSDF 的關係

NIST SP 800-218 SSDF 1.1（2022 年 2 月）把安全軟體開發實務分成四組：Prepare the Organization (PO)、Protect the Software (PS)、Produce Well-Secured Software (PW)、Respond to Vulnerabilities (RV)。其中 PS.3.2 要求蒐集、保護、維護並分享每個軟體發布所有元件的 provenance 資料，範例提到以 SBOM 形式提供、保護 provenance 的完整性並提供驗證方法。

兩者互補：SSDF 是組織層級的實務框架與共同詞彙，涵蓋需求、角色、工具鏈、環境到漏洞回應；SLSA 則針對 artifact 的來源與建置完整性給出可驗證的分級要求。SSDF 本身沒有定義 SLSA 等級。

### 3.3 簽章工具：Sigstore

Sigstore 官方文件說明，它把以金鑰為基礎的簽章轉向以身分為基礎的簽章。keyless 簽章時，用戶端產生臨時金鑰對，以可驗證的 OIDC 身分向憑證機構 Fulcio 申請憑證；簽章後，artifact 的 digest、簽章與憑證寫入 append-only 的透明日誌 Rekor。這解決的是「誰簽的、簽章是否公開可稽核」，而 SLSA 關心的是 provenance 內容是否可信、建置平台是否能防止竄改。兩者常一起使用，但回答的是不同問題（此區分為根據兩份文件內容的整理）。

### 3.4 限制與容易誤解之處

- 等級不等於整體安全：L1 的 provenance 可被偽造；L2 能防止建置後竄改，但規格承認偽造 L2 的攻擊可能很容易。
- 驗證責任在 consumer：若 consumer 不驗證，或沒有定義預期的 provenance，產生 provenance 本身不會帶來保護。
- Source Track 不追溯：提升等級不會為先前的 revision 提供保證。
- 版本差異：舊版規格使用單一的 SLSA 1 到 4 級；閱讀舊文章時要注意等級定義已改變。

## 4. 與 Dennis 的工作與學習的關聯

- DevSecOps：Build L2 到 L3 的差別，正好對應 CI/CD pipeline 中「平台代簽」與「簽章金鑰對建置步驟不可見、run 之間隔離」的設計要求，可作為檢視既有 pipeline 的清單。
- 雲端平台工程：hosted build platform 的要求與雲端 CI 服務的隔離、身分與秘密管理直接相關。
- CCSP 準備：供應鏈安全是雲端安全治理的一部分；SSDF 提供與採購、供應商溝通的共同詞彙。

## 5. 延伸平台與課程（免費或可免費旁聽）

| 名稱 | 連結 | 存取 | 登入 |
|---|---|---|---|
| SLSA 規格 1.2 | [slsa.dev](https://slsa.dev/spec/v1.2/) | free | 不需要 |
| Sigstore 官方文件 | [docs.sigstore.dev](https://docs.sigstore.dev/about/overview/) | free | 不需要 |
| OpenSSF / Linux Foundation LFD121 Developing Secure Software | [課程頁](https://training.linuxfoundation.org/training/developing-secure-software-lfd121/) | free（頁面資料標示 price 0） | 報名需登入 Linux Foundation portal |
| Linux Foundation LFS182 Securing Your Software Supply Chain with Sigstore | [課程頁](https://training.linuxfoundation.org/training/securing-your-software-supply-chain-with-sigstore-lfs182/) | free（頁面資料標示 price 0） | 報名需登入 Linux Foundation portal |

LFD121 與 LFS182 的頁面都標示 Experience Level: Beginner，對 Dennis 可能偏基礎，適合作為系統性複習，而不是深入教材。

## 6. 學習路徑

1. 讀 SLSA 1.2 的 Tracks 與 Build Track Basics，理解 L1 到 L3 的保證差異。
2. 讀 Threats overview，把每個案例對應到能緩解它的等級。
3. 讀 Source Track requirements，理解 Source L1 到 L4。
4. 讀 NIST SSDF 1.1 的 PS.2 與 PS.3，對照 provenance 與完整性驗證在組織實務中的位置。
5. 讀 Sigstore 文件的 Signing 與 Verifying 章節，理解 keyless signing、Fulcio 與 Rekor。
6. 實作：在自己的 repo 產生並驗證建置 provenance，檢查 consumer 端需要哪些預期條件。

## 7. 自我測驗

1. Build L2 與 Build L3 的關鍵差別是什麼？
2. 為什麼 L1 的 provenance 仍有價值？
3. SLSA 1.2 的 Source L4 要求什麼？
4. Source Track 的等級聲明是否涵蓋過去的 revision？
5. Sigstore 的 keyless signing 中，Fulcio 與 Rekor 分別扮演什麼角色？

### 答案

1. L2 要求 hosted build platform 產生並簽署 provenance，防止建置後竄改；L3 進一步要求平台防止 run 之間互相影響，並讓使用者定義的建置步驟無法取得簽章秘密，以防止建置過程中被竄改。
2. 它可以記錄精確的原始碼版本與建置流程，協助除錯、重建與盤點，搭配驗證也能防止發布流程中的錯誤，但不提供防竄改保證。
3. 要求 code review。
4. 不會。聲明只從採用或提升等級的 revision 之後開始。
5. Fulcio 是憑證機構，依可驗證的 OIDC 身分為臨時公鑰簽發憑證；Rekor 是 append-only 的透明日誌，保存 digest、簽章與憑證以供公開稽核。

## 8. 來源清單

| 來源 | 連結 | 類型 |
|---|---|---|
| SLSA Specification 1.2, Build track basics | [slsa.dev](https://slsa.dev/spec/v1.2/build-track-basics) | 規格（一手） |
| SLSA Specification 1.2, Tracks | [slsa.dev](https://slsa.dev/spec/v1.2/tracks) | 規格（一手） |
| SLSA Specification 1.2, Source requirements | [slsa.dev](https://slsa.dev/spec/v1.2/source-requirements) | 規格（一手） |
| SLSA Specification 1.2, Threats overview 與 What's new | [威脅總覽](https://slsa.dev/spec/v1.2/threats-overview)、[變更說明](https://slsa.dev/spec/v1.2/whats-new) | 規格說明（一手） |
| NIST SP 800-218, Secure Software Development Framework (SSDF) Version 1.1 | [CSRC](https://csrc.nist.gov/pubs/sp/800/218/final) | 官方指引（一手） |
| Sigstore Documentation, Overview | [docs.sigstore.dev](https://docs.sigstore.dev/about/overview/) | 官方文件 |

以上來源都在 2027-01-01 實際開啟並閱讀。SLSA v1.0 的 Security levels 頁面也有開啟，但因已標示 Retired，內容以 1.2 為準。
