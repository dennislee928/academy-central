# 軟體與資料工程：開放表格格式的樂觀並行控制與 Commit 語意（Iceberg 與 Delta Lake）（試跑）

- 日期：2027-01-01（每日研讀試跑，批次 D）
- 領域：software-data-eng（Tier 2，輪替順序 21）
- 主題 slug：open-table-formats-optimistic-concurrency

## 1. 主題與為什麼重要

資料湖常把表格存成雲端物件儲存上的一堆 Parquet 或 ORC 檔案。Delta Lake 論文（VLDB 2020）指出，物件儲存本質上是 key-value store，缺乏跨物件的一致性保證，metadata 操作如列出物件也很昂貴，因此難以達成 ACID 交易與高效能。Iceberg 的 Reliability 文件也指出，Hive 表格同時用 metastore 記錄分區、用檔案系統記錄個別檔案，使得對表格內容的原子變更不可能，而像 S3 這類最終一致的儲存可能因以列出檔案重建表格狀態而回傳錯誤結果。

開放表格格式（open table format）的核心工程問題是：在沒有常駐伺服器、底層儲存又不提供跨物件原子操作的情況下，如何讓多個 writer 安全地同時更新表格，並讓 reader 永遠看到一致的快照。本篇比較 Apache Iceberg 與 Delta Lake 的答案。

## 2. 核心概念

### 2.1 快照與 metadata 樹

- Iceberg 以 snapshot 表示表格在某個時間點的狀態。表格狀態保存在 metadata file 中；每次變更都建立新的 metadata file，並以 atomic swap 取代舊的 metadata。
- snapshot 中的資料檔由一個或多個 manifest file 追蹤，每個 manifest 為每個資料檔保存一列。manifest 可跨 snapshot 重用，避免重寫變動緩慢的 metadata。
- Iceberg 追蹤的是個別資料檔，而不是目錄，因此 writer 可以就地建立資料檔，只在明確 commit 時才把檔案加入表格。

### 2.2 樂觀並行控制

Iceberg 規格的 Optimistic Concurrency 一節：

1. Reader 使用載入 metadata 時的當前 snapshot，在 refresh 之前不受後續變更影響。
2. Writer 樂觀地建立新的 metadata file，假設在 commit 之前當前版本不會改變。
3. Writer 透過把 metadata file 指標從基底版本換成新版本來 commit。
4. 若更新所依據的 snapshot 已不是當前版本，writer 必須以新的當前版本重試。

規格說明，一個寫入成功 commit 所需的條件決定了 isolation level；writer 可以選擇要驗證什麼，從而得到不同的隔離保證。

### 2.3 Atomic swap 的實作方式

Iceberg 規格說，用來 commit metadata 的原子操作取決於表格如何被追蹤，規格本身不做標準化。例子包括：

- File System Tables：以支援 atomic rename 的檔案系統（如 HDFS）實作。規格註明這個方案已 deprecated，將在規格第 4 版移除，而且在物件儲存與本地檔案系統上是 unsafe 的。
- Metastore Tables：在 metastore 或資料庫中保存指標，以 check-and-put 更新；check-and-put 驗證寫入所依據的版本仍是當前版本，再把新 metadata 設為當前版本。

Delta Lake 的做法類似但以 log 為核心：交易記錄存放在表格的 _delta_log 子目錄，以遞增、補零的編號命名。寫入交易讀取版本 r，寫入新資料檔，然後嘗試寫入第 r + 1 筆 log record；這一步必須是原子的，若失敗則交易可以重試。Delta Lake 論文說，所有 metadata 都放在底層物件儲存中，交易透過對物件儲存的樂觀並行協定達成，因此不需要常駐伺服器維護表格狀態。

### 2.4 衝突解決與重試

Iceberg 規格的 Commit Conflict Resolution and Retry 一節：兩個同時發生且基於同一版本的 commit，只有一個會成功。多數情況下，失敗的 commit 可以套用到新的當前版本並重試：

- Append 操作沒有額外要求，總是可以套用（有 constraints 時除外）。
- Replace 操作（例如 compaction）必須驗證要刪除的檔案仍在表格中。
- Delete 操作必須驗證特定要刪除的檔案仍在表格中；基於運算式的刪除（例如 timestamp < X）總是可以套用。
- Schema 與 partition spec 更新必須驗證基底版本與當前版本之間 schema 沒有改變。

Reliability 文件補充，commit 被組織成 assumptions 與 actions：衝突後 writer 檢查當前表格狀態是否滿足 assumptions，滿足就可以重新套用 actions。

## 3. 重點發現與分析

### 3.1 一致的設計思路

- 兩者都把「哪一個版本是當前版本」收斂到單一原子操作：Iceberg 是 metadata 指標的 atomic swap，Delta Lake 是下一筆 log record 的原子寫入。
- 兩者都採樂觀並行：先寫資料檔，再嘗試提交；衝突時重試，並盡量重用已寫好的資料。
- 兩者都讓 reader 讀取某個已提交的快照，不需要鎖。

### 3.2 差異

- Metadata 結構：Iceberg 每次提交產生新的 metadata file，並以 manifest 樹描述 snapshot；Delta Lake 以遞增的交易記錄序列加上 checkpoint 描述版本。
- 串流寫入：Delta Lake 論文提到，串流系統寫入 Delta 表格時需要知道哪些寫入已經提交，以達成 exactly-once；Delta Lake 允許應用程式在 log record 中寫入自訂的 txn action（appId 與 version），並與 add、remove 動作原子地一起提交。
- 版本演進：Iceberg 規格提到 v1 到 v3 使用 manifest list，v4 起改為每個 snapshot 一個 root manifest。

### 3.3 隔離層級的用語

Iceberg 規格把目標寫為 Serializable isolation：讀取與並行寫入隔離，永遠使用已提交的 snapshot；寫入在單一操作中新增與移除檔案，不會部分可見；reader 不取得鎖。但規格也說，寫入成功 commit 所需的驗證條件決定 isolation level。因此「Iceberg 提供 serializable isolation」應理解為格式提供達成此保證的基礎，實際保證仍取決於 writer 在衝突時驗證了什麼（此為根據規格兩處文字的整理）。

### 3.4 與串流處理 exactly-once 的關係

Trofimov 等人的論文指出，exactly-once 這個概念沒有被正式定義，而且若系統狀態沒有與輸入、輸出保持一致，就不能得到正確結果。論文證明，在非確定性且包含非交換操作的系統中，exactly-once 需要在輸出依賴的結果送出前保存狀態快照，因此延遲下界與快照週期有關；若系統具有輕量的 determinism，就可以用很低的成本提供 exactly-once。這與表格格式的關聯在於：exactly-once sink 需要知道哪些寫入已提交，而原子提交與交易識別正是表格格式提供的基礎。

### 3.5 限制

- 衝突率高時，樂觀控制會導致重試；Iceberg 透過讓 append 的 manifest 可在重試間重用等方式降低重試成本。
- 原子操作依賴 catalog 或儲存系統提供的能力，且不同實作方式的安全性不同，例如已 deprecated 的檔案系統方案在物件儲存上不安全。
- Snapshot 與歷史版本需要維護與清理，否則 metadata 與資料檔會持續累積；今天沒有深入閱讀維護程序的細節（未驗證）。

## 4. 與 Dennis 的工作與學習的關聯

- 資料工程與 backend：樂觀並行控制、compare-and-swap 與重試條件，與後端系統中常見的併發更新問題相同，只是底層換成物件儲存。
- 雲端平台：物件儲存的一致性特性會影響表格 commit 的正確性，選擇 catalog 實作時需要確認其原子操作保證。
- GeoContext Live：專案使用 PostgreSQL/PostGIS，交易由資料庫本身管理；表格格式則是在物件儲存上重建類似的交易語意，兩者對照有助於理解 lakehouse 的設計取捨。

## 5. 延伸平台與課程（免費或可免費旁聽）

| 名稱 | 連結 | 存取 | 登入 |
|---|---|---|---|
| Apache Iceberg 官方文件 | [文件](https://iceberg.apache.org/docs/latest/) | free | 不需要 |
| Apache Iceberg 規格 | [Spec](https://iceberg.apache.org/spec/) | free | 不需要 |
| Designing Data-Intensive Applications 書籍介紹頁（書籍本身需購買，不列為免費教材） | [頁面](https://dataintensive.net/) | 僅介紹頁 | 不需要 |

本領域今天沒有找到並確認內容完整免費的專門課程；上表只列官方文件。

## 6. 學習路徑

1. 讀 Iceberg Reliability 文件，理解 Hive 表格在 S3 上的正確性問題。
2. 讀 Iceberg 規格的 Overview、Optimistic Concurrency、Commit Conflict Resolution and Retry。
3. 讀 Delta Lake 論文第 2 節與第 3.2 節，比較 log 式設計與 metadata swap 式設計。
4. 讀 Trofimov 等人關於 delivery、consistency、determinism 的論文，理解 exactly-once 與狀態一致性的關係。
5. 實作：在本機建立 Iceberg 或 Delta 表格，模擬兩個 writer 同時提交，觀察衝突與重試行為。

## 7. 自我測驗

1. Iceberg 的 writer 如何判斷自己的 commit 是否與其他 writer 衝突？
2. 為什麼 compaction 在衝突後重試時需要驗證？
3. Delta Lake 如何讓串流寫入達成 exactly-once？
4. 為什麼檔案系統式的 atomic rename commit 在物件儲存上不安全？
5. 為什麼非確定性串流系統提供 exactly-once 時會有延遲代價？

### 答案

1. 透過 atomic swap 或 check-and-put：若基底版本已不是當前版本，交換失敗，表示有其他 writer 先提交。
2. 因為 compaction 會刪除來源檔案；若衝突的 commit 已刪除其中某個來源檔案，重試會造成資料錯誤，所以必須確認來源檔案仍在表格中。
3. 透過在 log record 中寫入自訂的 txn action，記錄應用程式的 appId 與 version，並與資料變更原子提交，讓串流工作在當機後知道從哪個 offset 重播。
4. 規格註明該方案已 deprecated，並在物件儲存與本地檔案系統上 unsafe。
5. 因為非確定性系統必須在輸出依賴的非交換操作結果送出前保存狀態快照，延遲下界與快照週期及快照時間有關。

## 8. 來源清單

| 來源 | 連結 | 類型 |
|---|---|---|
| Apache Iceberg Table Spec（含 Optimistic Concurrency、Commit Conflict Resolution and Retry） | [Spec](https://iceberg.apache.org/spec/)、[原始 Markdown](https://raw.githubusercontent.com/apache/iceberg/main/format/spec.md) | 規格（一手） |
| Apache Iceberg 文件，Reliability | [文件](https://iceberg.apache.org/docs/latest/reliability/) | 官方文件（一手） |
| Armbrust et al., Delta Lake: High-Performance ACID Table Storage over Cloud Object Stores, VLDB 2020 | [PDF](https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf) | 論文（一手） |
| Trofimov, Kuralenok, Marshalkin, Novikov, Delivery, consistency, and determinism: rethinking guarantees in distributed stream processing | [arXiv:1907.06250](https://arxiv.org/abs/1907.06250) | 論文 |

以上來源都在 2027-01-01 實際開啟並閱讀。Iceberg 規格網頁版內容由前端載入，因此改讀官方 GitHub 上的規格原始檔。
