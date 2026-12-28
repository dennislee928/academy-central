# CCSP 考前剩餘弱點背誦表

**依據** 2026/12/27 Pocket 舊錯題重測與 12/28 Historical Gap Repair  
**正式考試** 2027/01/13 12:45（簡體中文）  
**範圍** Residual Risk、ISO 22301、ITIL / COBIT / ISO/IEC 20000-1

本表只收錄 12/28 尚未完整修復的三組弱點。用於原有錯題的延遲重測後複習，不增加新題、不擴張考綱、不設定新 Gate。已通過的 CMDB、MFA、Digital Signature、BIA Sequencing 等維持原有觀察狀態。

## 0. 五分鐘速背總表

| 優先度 | 考場辨識點 | 核心答案 | 關鍵記憶句 |
| --- | --- | --- | --- |
| **P1** | 採取控制後還有多少風險？ | **Residual Risk**（殘餘風險） | 控制降低風險，控制後剩下的就是殘餘風險。 |
| **P1** | 所有風險能否靠監控、稽核或控制保證完全消除？ | **無法保證全部消除** | Mitigation reduces risk. Residual risk may remain. |
| **P1** | 剩餘風險要如何處置？ | 評估、進一步處置或作出授權接受決策 | 先檢查是否可接受，再由授權者決定。 |
| **P1** | 用保險或契約分配責任 | **Transfer**（轉移） | 改變誰承擔損失或責任。 |
| **P1** | 停止產生特定風險的活動 | **Avoidance**（規避） | 停止造成該風險的活動。 |
| **P1-local** | 業務持續運作、營運韌性、BCMS 要求 | **ISO 22301** | BCMS → 22301。 |
| **P2** | IT 服務管理最佳實務、Incident / Problem 等管理活動 | **ITIL** | 服務怎麼管理？ITIL。 |
| **P2** | 全企業 I&T 治理與管理、決策權責及控制目標 | **COBIT** | 企業科技如何治理？COBIT。 |
| **P2** | 服務管理系統的正式要求與符合性 | **ISO/IEC 20000-1** | 服務管理系統須符合哪些要求？20000-1。 |

**只記三組主軸**

1. 風險：控制 → 殘餘風險 → 評估是否可接受 → 授權決策。
2. 標準：22301 業務持續，20000-1 服務管理，27001 資訊安全，31000 風險管理。
3. 框架：ITIL 服務實務，COBIT 企業治理與管理，20000-1 管理系統要求。

---

## 1. Residual Risk（P1，最高優先）

**歷史失分** Mock #1、12/27、12/28 均對「如何確保所有風險完全得到緩解」出現相同判斷錯誤。

**核心修復目標** 分清楚風險處置、持續觀察、稽核確信，以及殘餘風險的接受決策。

### 1.1 風險的前後關係

```mermaid
flowchart TD
    A["Inherent Risk｜固有風險"] --> B["Risk Treatment｜風險處置"]
    B --> C["Residual Risk｜殘餘風險"]
    C --> D{"是否符合必要條件及風險容忍度？"}
    D -->|"符合"| E["依權責決定接受、記錄及監控"]
    D -->|"不符合"| F["進一步處置或提交治理程序"]
    F --> B
```

| 概念 | 繁中／簡中 | 定義與決定性辨識 |
| --- | --- | --- |
| Inherent Risk | 固有風險／固有风险 | 本次考試常用模型中，採取相關控制前的風險。 |
| Risk Treatment / Response | 風險處置／风险处置 | 對已辨識風險選擇並實施適當處置。 |
| Residual Risk | 殘餘風險／剩余风险、残余风险 | 採取控制或風險回應之後仍存留的風險。 |
| Acceptable Risk | 可接受風險／可接受风险 | 落在組織所定可接受範圍內的風險。 |
| Risk Acceptance | 風險接受／风险接受 | 依權責作成的知情決定，承擔特定風險。 |

**最重要的區別**

- Residual Risk 是**處置後的風險狀態**。
- Risk Acceptance 是**承擔風險的治理決策**。
- Risk Tolerance 用來判斷風險是否在容忍範圍內。
- 控制已部署、稽核通過或持續監控，都無法單獨保證所有風險為零。

### 1.2 四種 Risk Treatment 對照

| 處置方式 | 改變什麼 | 代表性情境 | 容易混淆 |
| --- | --- | --- | --- |
| **Avoidance**（規避） | 是否繼續造成該風險的活動 | 停止無法安全運作的雲端服務、放棄造成風險的業務流程 | 移轉活動是否構成規避，仍取決於該風險暴露是否真的被移除。 |
| **Mitigation / Reduction**（降低、緩解） | 風險發生機率或影響 | MFA、隔離、加密、備援等安全控制 | 控制降低風險，仍可能存在殘餘風險。 |
| **Transfer / Sharing**（轉移、分攤） | 損失或責任如何分配 | 保險、適用的賠償條款、契約責任分配 | 轉移財務後果不會自動消除技術風險或原有法定責任。 |
| **Acceptance / Retention**（接受、保留） | 決定承擔多少風險 | 授權人員依評估正式接受剩餘風險 | 沒有採取行動未必等於已正式接受。 |

**四個動詞速背** STOP → Avoid；REDUCE → Mitigate；SHIFT/SHARE → Transfer；RETAIN → Accept。

### 1.3 專門修復反覆錯誤的對照

| 題幹語意 | 對應概念 | 為什麼 |
| --- | --- | --- |
| 降低可能性、降低影響 | Mitigation | 處置風險本身。 |
| 持續追蹤威脅、控制效能與風險變化 | Monitoring | 提供持續可見性，支援後續處置。 |
| 獨立評估控制與證據 | Audit / Assurance | 提供與稽核範圍相符的確信或評估結論。 |
| 控制後仍有風險 | Residual Risk | 描述控制後的風險狀態。 |
| 風險在容忍度內，經授權決定承擔 | Risk Acceptance | 完成授權治理決策。 |
| 全部、完全、保證消除所有風險 | 重新檢查題目假設 | 風險管理通常無法作出所有風險永久歸零的保證。 |

**歷史題庫的關鍵語意** 遇到「ensure all risk is fully mitigated」並提供「risk is never fully mitigated」作為選項時，應掌握題目在檢驗殘餘風險與風險處置的限制。持續監控不是全部風險已被完全消除的保證。

**實務精確度** 特定風險可藉由停止相關活動或有效處置而消除，監控也可以和有實際防護效果的控制結合。考試辨識重點是風險緩解不保證所有風險歸零，避免把題庫的絕對措辭背成普世定律。

### 1.4 BEST / MOST 題保留一條判斷規則

| 順序 | 動作 |
| --- | --- |
| 1 | 確認題目要求與不可違反的條件，例如法規、合約、業務復原要求與風險容忍度。 |
| 2 | 排除違反必要條件或不可行的方案。 |
| 3 | 在合格方案中依題目指定目標進行成本效益比較。 |
| 4 | 提交前確認最後所選項仍屬於合格方案。 |

上述為考場選項篩選法。各必要條件可以共同檢查，並無必須照抄的通用五步排序。風險接受也須有適當授權，不能自行豁免法律或具約束力的合約義務。

**One-line rule**

> Controls reduce risk. Assess remaining risk, then treat or accept it through the authorized process.

---

## 2. ISO 22301 Recognition（P1-local）

**歷史失分** 對業務持續管理系統的需求，再次誤認為其他管理系統標準。目標是建立用途與編號的雙向辨識。

### 2.1 四個標準只背用途

| 標準 | 系統或性質 | 主要目的 | 題幹常見中文／英文 |
| --- | --- | --- | --- |
| **ISO 22301** | **BCMS** — Business Continuity Management System | 業務持續管理系統的正式要求，支援組織因應中斷並維持或恢復優先業務。 | 業務持續／业务连续性、重大中斷、Business Continuity、Resilience |
| ISO/IEC 20000-1 | **SMS** — Service Management System | 服務管理系統的正式要求，涉及服務規劃、交付與改善。 | 服務管理／服务管理、ITSM、Service Management System Requirements |
| ISO/IEC 27001 | **ISMS** — Information Security Management System | 資訊安全管理系統的正式要求，管理資訊安全風險。 | 信息安全管理体系、Information Security、ISMS |
| ISO 31000 | Risk Management Guidelines | 適用於組織不同類型風險的管理原則與指引。 | 風險管理／风险管理、Enterprise Risk Management、Guidelines |

### 2.2 先找管理的對象，再配標準

| 管理的主要對象 | 選哪個 |
| --- | --- |
| 重大中斷下的關鍵業務持續能力 | **22301** |
| 服務規劃、提供與管理系統 | **20000-1** |
| 資訊安全管理與相關風險 | **27001** |
| 跨領域的組織風險管理指引 | **31000** |

**最短背誦句**

> BCMS = 22301；SMS = 20000-1；ISMS = 27001；Risk Management = 31000。

**辨識提醒**

- 四者均可能涉及風險、計畫、監控與持續改善。優先看題目要管理的對象。
- 22301 適用於組織的業務持續管理，涵蓋 IT 之外的關鍵業務與依賴。
- 20000-1 是管理系統要求標準。ITSM 是服務管理的領域，SMS 是支援其運作的管理系統。
- 本輪不背年份、章節、完整標題或近似數字干擾。能從合理選項依用途辨認 22301 即可。

---

## 3. ITIL vs COBIT vs ISO/IEC 20000-1（P2）

**歷史失分** 12/27 選錯框架；12/28 選項已正確，但排除理由仍有偏差。

### 3.1 三者的主要目的、產物及適用問題

| 比較 | **ITIL** | **COBIT** | **ISO/IEC 20000-1** |
| --- | --- | --- | --- |
| 性質 | 服務管理最佳實務框架 | 企業資訊與科技治理及管理框架 | 服務管理系統要求標準 |
| 核心問題 | 如何有效管理、交付及改善服務？ | 如何治理與管理企業 I&T，使其支持企業目標？ | 管理系統必須符合哪些正式要求？ |
| 詞彙 | ITSM、Service Management、Practices、Service Value、Continual Improvement | Governance、Management Objectives、Accountability、Alignment、Evaluate / Direct / Monitor | SMS、Requirements、Conformity、Management System |
| 典型用途 | Incident、Problem、Change Enablement 等服務管理實務 | 決策權責、業務與科技目標連結、治理與管理控制 | 建立、運作、維護及改善 SMS，並評估其符合性 |
| 考場判斷 | **服務管理方法 → ITIL** | **企業治理與管理 → COBIT** | **服務管理系統要求 → 20000-1** |

### 3.2 為什麼另一個選項可能也有合理成分？

| 易混淆的共同點 | 正確判別方式 |
| --- | --- |
| 三者均可談 continual improvement。 | 持續改善本身不足以唯一辨識框架，回看所管理的對象及題目要求。 |
| ITIL 也可涉及治理及價值創造。 | 題目強調企業層級 I&T 治理與管理架構時，COBIT 的核心定位更直接。 |
| COBIT 有管理與控制目標，可涉及服務管理。 | 題目著重 ITSM 的操作實務或服務提供方式時，ITIL 的核心定位更直接。 |
| ITIL 與 ISO 20000 都重視服務管理。 | 實務指導偏向 ITIL，要求與符合性偏向 ISO/IEC 20000-1。 |
| 三者可以同時採用。 | 組織能使用 COBIT 建立治理與管理安排、用 ITIL 指導服務管理實務、用 ISO/IEC 20000-1 建立及評估 SMS。 |

### 3.3 對照歷史 ITIL 題幹

| 已出現的題幹方向 | 直接辨識 |
| --- | --- |
| 更新 IT best practices、service strategy，將 cloud practices 納入服務管理 | ITIL |
| 將 IT 及雲端投資與企業目標對齊，確立企業決策權責 | COBIT |
| 建立符合服務管理系統要求的正式管理制度 | ISO/IEC 20000-1 |

此處為歷史考點的辨識提示。單憑 best practices、cloud 或 improvement 等共通詞彙，仍需結合題幹的主要目的。

**One-line rule**

> ITIL guides service management practices. COBIT guides enterprise I&T governance and management. ISO/IEC 20000-1 specifies SMS requirements.

---

## 4. 考前最後一頁 · 遮住右欄即可口頭回憶

以下是背誦用對照，無須計分或再設 Gate。

| 看到左欄 | 應能說出右欄 |
| --- | --- |
| Reduce likelihood / impact | Mitigation |
| Risk remaining after controls | Residual Risk |
| Observe risk changes | Monitoring |
| Independent assurance | Audit |
| Accept remaining risk with authority | Risk Acceptance |
| Stop the risk-generating activity | Avoidance |
| Shift financial consequences / liability | Transfer |
| Guarantee elimination of all risks | 無法保證；注意殘餘風險 |
| Business Continuity Management System | ISO 22301 |
| Service Management System requirements | ISO/IEC 20000-1 |
| Information Security Management System | ISO/IEC 27001 |
| General risk management guidelines | ISO 31000 |
| IT service management best practices | ITIL |
| Enterprise I&T governance and management | COBIT |
| Continual improvement | 先看管理對象及主要目的；三者皆可能涉及。 |

### 12/29 使用方式

- 前 20 分鐘先完成 Pocket 過往錯題的延遲重測，避免先看本表。
- 20–30 分鐘檢討真正再次出錯的核心概念。
- 30–35 分鐘使用本表第 0 節與第 4 節。Residual Risk 約 3 分鐘，ISO 22301 約 1 分鐘，ITIL Framework 約 1 分鐘。
- 若仍需要完整修復，可改用整份筆記約 16 分鐘（Risk 10、Standards 3、Framework 3），安排在當日複習時間內或下一次正常複習。避免因一次失誤延長當天課程。

**停止條件** 完成上述複習即收工。無須為了清除標記而立即重測，也不需用本表評估正式考試通過率。

## 5. 參考來源

以下官方資料用於核對概念範圍及標準名稱；個人優先級依 12/27–12/28 的歷史錯題紀錄整理。

- [NIST CSRC — Residual Risk](https://csrc.nist.gov/glossary/term/residual_risk)
- [NIST CSRC — Risk Response](https://csrc.nist.gov/glossary/term/risk_response)
- [NIST CSRC — Acceptable Risk](https://csrc.nist.gov/glossary/term/acceptable_risk)
- [ISO — ISO 22301, Business Continuity Management Systems](https://www.iso.org/standard/22301)
- [ISO — ISO/IEC 20000-1, Service Management System Requirements](https://www.iso.org/standard/70636.html)
- [ISO — ISO/IEC 27001, Information Security Management Systems](https://www.iso.org/standard/27001)
- [ISO — ISO 31000, Risk Management Guidelines](https://www.iso.org/standard/31000)
- [PeopleCert — ITIL Framework](https://www.peoplecert.org/Frameworks-Professionals/ITIL-framework)
- [ISACA — COBIT Governance & Management Objectives](https://www.isaca.org/store2/product/CB19FGM)
