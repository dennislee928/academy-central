# 雲端與分散式系統：TrueTime 與 External Consistency（試跑）

- 日期：2027-01-01（每日研讀試跑，批次 D）
- 領域：cloud-distributed（Tier 2，輪替順序 20）
- 主題 slug：truetime-external-consistency

## 1. 主題與為什麼重要

External consistency 是比 serializability 更強的交易保證：系統表現得像所有交易依序執行，而且若交易 T1 在 T2 開始 commit 之前已經完成，任何 client 都不會看到包含 T2 效果卻不包含 T1 效果的狀態。Google Cloud 的 Spanner 文件說，在這種保證下，Spanner 在語意上與單機資料庫無法區分。

這個主題的難點在於時間。單機資料庫可以用全域遞增計數器指派時間戳；但在全球分布的系統中，各伺服器的實體時鐘不可能完全一致。Spanner 的解法是 TrueTime：一個直接暴露時鐘不確定性的時間 API。對熟悉 GCP 的工程師，理解 commit wait 的成本從哪裡來、它換到什麼保證，比記住「Spanner 是強一致」更有價值。

## 2. 核心概念

### 2.1 TrueTime

- Spanner 論文（OSDI 2012）描述 TrueTime 為直接暴露時鐘不確定性的 API。TT.now() 回傳一個帶有界限時間不確定性的區間。
- 論文指出，Google 的實作透過多種現代時鐘參考（GPS 與原子鐘）把不確定性維持在很小的範圍，通常小於 10 ms。
- 論文也討論兩種時間參考的失效模式不同：GPS 有天線與接收器故障、干擾、閏秒處理與 spoofing 等風險，原子鐘則可能以與 GPS 不相關的方式故障。

### 2.2 MVCC 與 proper timestamping

Spanner 使用 multi-version concurrency control（MVCC）：寫入建立新的不可變版本，版本的時間戳是該寫入交易的時間戳；在某個時間戳的 snapshot read 回傳該時間戳當時或之前最近的版本，不需要阻塞寫入。

版本時間戳必須與交易可被觀察到 commit 的順序一致，這稱為 proper timestamping，等價於 external consistency。

### 2.3 Commit wait

Spanner 文件說明：TrueTime 回報帶有小而有界不確定性的目前時間。在交易的 commit 變得可見之前，Spanner 會等到這個不確定性過去，確保交易的時間戳在每台伺服器上都已經成為過去。這個 commit wait 通常只需幾毫秒，而且通常與 replica 之間的通訊重疊，因此延遲成本很小。

論文中的 1-replica 實驗顯示 commit wait 約 5 ms，Paxos latency 約 9 ms。

論文的論證（4.1.2 節）大意是：commit wait 保證 s1 小於 T1 的絕對 commit 時間；若 T1 commit 早於 T2 開始，則 T1 的絕對 commit 時間早於 T2 的絕對開始時間；T2 的時間戳不早於其開始時間；因此 s1 < s2。

### 2.4 相關一致性模型的層級

Jepsen 的一致性模型指南把 strict serializable 視為圖中最強的模型，統一了多物件交易與單物件操作兩個家族：strict serializable 蘊含 serializable 與 linearizable，linearizable 蘊含 sequential，sequential 蘊含 causal。Jepsen 對 linearizability 的說明是：每個操作看起來都原子地發生，且順序與真實時間順序一致；若 A 在 B 開始前完成，B 應在邏輯上晚於 A 生效。

## 3. 重點發現與分析

### 3.1 External consistency 與其他模型的比較

Google Cloud 文件的比較表：

| 模型 | 提供什麼 | 與 external consistency 的關係 |
|---|---|---|
| Serializability | 交易結果等同於某種序列順序 | 較弱：序列順序不必符合交易可被觀察到 commit 的順序 |
| Linearizability | 單一物件上的原子讀寫看起來瞬間生效，且符合真實時間順序 | 較弱：是每個交易只含單一物件單一操作時的特例 |
| Strong consistency | 複寫物件是 linearizable | 較弱：不規範交易行為 |
| Eventual consistency | replica 最終收斂 | 弱很多 |

文件用銀行例子說明 serializability 與 external consistency 的差別：若只有 serializability，即使客戶先完成存款 T1 再執行扣款 T2，系統仍可能把它們重新排序，導致扣款因餘額不足而產生罰款。

### 3.2 名詞上的差異

Spanner 論文寫道，序列化順序滿足 external consistency（or equivalently, linearizability）。Google Cloud 文件則把 linearizability 描述為單一物件操作的模型，並說它是 external consistency 的特例。兩者用語不完全一致：論文把 linearizability 用在交易層級，文件則採用單物件的用法。Jepsen 的層級圖中，同時具備交易序列化與真實時間順序的概念稱為 strict serializable。閱讀不同文獻時，應先確認作者對 linearizability 的適用範圍（此為比較三份來源用語後的整理）。

### 3.3 讀取路徑

- 文件指出，TrueTime 時間戳有兩種用途：作為寫入交易的 proper timestamp，不需要全域通訊；以及作為 strong read 的時間戳，讓 strong read 即使跨多台伺服器也能在一輪通訊內完成。
- 論文說明 read-only transaction 分兩階段：先指派時間戳 s_read，再以該時間戳做 snapshot read。若選 s_read = TT.now().latest，可保持 external consistency，但可能需要等待；為減少阻塞，應選擇仍能保持 external consistency 的最舊時間戳。
- 傳統使用單版本儲存與 strict two-phase locking 的資料庫也能提供 external consistency，但 strong read 需要取得 read lock，會阻塞寫入；Spanner 以 MVCC 與 TrueTime 避免這種阻塞。

### 3.4 限制與代價

- 保證依賴時鐘不確定性的界限：論文指出，若不確定性變大，Spanner 會放慢以等待不確定性過去。因此 TrueTime 的工程品質直接影響寫入延遲。
- commit wait 是寫入路徑上的固定等待，雖然通常與複寫通訊重疊，但在 replica 少或網路快的情況下仍是可觀察的成本。
- Jepsen 指出 linearizability 在網路分區時無法保持 total availability 或 sticky availability，部分或全部節點將無法前進。強一致性模型與可用性之間的取捨仍然存在。

## 4. 與 Dennis 的工作與學習的關聯

- GCP 經驗：Spanner 是 GCP 的全球分散式資料庫，TrueTime 與 external consistency 是理解其交易語意與延遲特性的關鍵。
- 多雲架構：在選擇資料庫時，區分 serializable、strict serializable 與 external consistency，有助於判斷應用是否依賴真實時間順序，例如跨帳戶轉帳或權限變更後的讀取。
- Glasgow MSc：MIT 6.5840 課程排程中有 Consistency and Linearizability 與 Spanner 兩講，可作為研究所前的系統性複習。

## 5. 延伸平台與課程（免費或可免費旁聽）

| 名稱 | 連結 | 存取 | 登入 |
|---|---|---|---|
| MIT 6.5840 Distributed Systems（Spring 2026），含排程、論文與 labs | [課程頁](https://pdos.csail.mit.edu/6.824/) | free | 不需要 |
| Cambridge Concurrent and Distributed Systems（2023-24）課程教材頁 | [教材頁](https://www.cl.cam.ac.uk/teaching/2324/ConcDisSys/materials.html) | free | 不需要 |
| Jepsen Consistency Models 參考指南 | [jepsen.io](https://jepsen.io/consistency/models) | free | 不需要 |

## 6. 學習路徑

1. 讀 Jepsen Consistency Models 的層級圖，釐清 linearizable、sequential、serializable、strict serializable 的關係。
2. 讀 Google Cloud〈TrueTime and external consistency〉，掌握 MVCC、proper timestamping 與 commit wait 的直觀說明。
3. 讀 Spanner 論文第 2、4 節，理解 TrueTime API、commit wait 的證明與 read-only transaction 的時間戳選擇。
4. 對照 MIT 6.5840 的 Consistency and Linearizability 與 Spanner 兩講。
5. 延伸：比較其他資料庫提供的 isolation level 與一致性保證（Spanner 文件連到 isolation levels overview）。

## 7. 自我測驗

1. 什麼是 commit wait？它保證了什麼？
2. 為什麼 serializability 不足以排除銀行例子中的重新排序？
3. Spanner 如何讓 strong read 不阻塞寫入？
4. 若 TrueTime 的不確定性變大，會發生什麼？
5. 論文與 Google Cloud 文件對 linearizability 的用法有何不同？

### 答案

1. 在交易 commit 變得可見之前，等待 TrueTime 不確定性過去，確保交易時間戳在所有伺服器上都已成為過去，從而維持 proper timestamping。
2. 因為 serializability 只要求結果等同於某種序列順序，不要求該順序符合交易可被觀察到 commit 的真實時間順序。
3. 使用 MVCC 保存多個不可變版本，snapshot read 讀取指定時間戳的版本，不需要取得會阻塞寫入的 read lock。
4. Spanner 會等待更久以度過不確定性，寫入延遲上升。
5. 論文把 external consistency 稱為等同於 linearizability；文件則把 linearizability 視為單一物件操作的模型，是 external consistency 的特例。

## 8. 來源清單

| 來源 | 連結 | 類型 |
|---|---|---|
| Corbett et al., Spanner: Google's Globally-Distributed Database, OSDI 2012 | [PDF](https://static.googleusercontent.com/media/research.google.com/en//archive/spanner-osdi2012.pdf) | 論文（一手） |
| Google Cloud Spanner 文件，TrueTime and external consistency | [文件](https://cloud.google.com/spanner/docs/true-time-external-consistency) | 官方文件（一手） |
| Jepsen, Consistency Models | [jepsen.io](https://jepsen.io/consistency/models) | 技術參考 |
| Jepsen, Linearizability | [jepsen.io](https://jepsen.io/consistency/models/linearizable) | 技術參考 |
| MIT 6.5840 Distributed Systems schedule | [排程](https://pdos.csail.mit.edu/6.824/schedule.html) | 大學課程 |

以上來源都在 2027-01-01 實際開啟並閱讀。MIT 排程只用來確認課程涵蓋 Consistency and Linearizability 與 Spanner，未閱讀講義內容。
