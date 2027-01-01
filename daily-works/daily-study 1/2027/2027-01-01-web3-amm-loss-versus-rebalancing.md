# web3：AMM 的 Loss-Versus-Rebalancing（LVR）與流動性提供者的成本（試跑）

- 日期：2027-01-01（每日研讀試跑，批次 D）
- 領域：web3（Tier 2，輪替順序 22）
- 主題 slug：amm-loss-versus-rebalancing

## 1. 主題與為什麼重要

Automated market maker（AMM）讓任何人都能成為 liquidity provider（LP），把兩種代幣存入資金池，賺取交易手續費。Uniswap v2 白皮書說明，每個交易對保存兩種資產的儲備，並維持「儲備乘積不能減少」的 constant product 不變量；交易者支付 30 個基點的手續費，歸 LP 所有。

問題在於 LP 的成本。業界常用 impermanent loss 衡量，但 Milionis、Moallemi、Roughgarden 與 Zhang 的論文〈Automated Market Making and Loss-Versus-Rebalancing〉指出這個指標有缺陷，並提出 loss-versus-rebalancing（LVR）。對熟悉 DeFi 的人，LVR 提供了一個可以隨時間累加、不受起始點任意選擇影響的成本度量，也能直接連到 AMM 的設計改進。

## 2. 核心概念

### 2.1 Constant product AMM

- Uniswap v2：交易對維持 x · y 不減少的不變量（扣除手續費前），價格由儲備比例決定。
- Uniswap 官方文件說明，相對於資金池深度越大的交易，價格移動越多，稱為 price impact；較小的交易則以較接近目前 spot price 的價格成交。
- LP 份額：文件說明 v2 鑄造可互換的 pool token 代表儲備的比例份額；v3 與 v4 中每個 LP 選擇特定價格區間。

### 2.2 Impermanent loss 的問題

LVR 論文指出，impermanent loss 通常定義為 AMM 儲備的目前價值，與在過去某個固定時點持有相同資產的靜態投資組合價值之間的差。它有幾個缺點：不能乾淨地跨時間累加，可能在兩個短區間上都為正，但合併後為零；其數值甚至正負號，都可能因分析者任意選擇起始點而被操弄。

### 2.3 報酬分解與 LVR

LVR 論文在連續時間模型中，把 LP 報酬分解為兩部分：

- beta-like 成分：反映 AMM 所持資產的市場風險暴露，稱為 rebalancing strategy。
- alpha-like 成分：反映微結構因素，等於累積手續費減去被套利者拿走的 adverse selection 損失。

論文說明，它的做法相當於把長時間區間切成許多小區間，在每個小區間計算 impermanent loss 後加總，藉此修正 impermanent loss 的問題。

### 2.4 瞬時 LVR 公式

論文 Lemma 2 給出瞬時 LVR：

    ℓ(σ, P) = (σ² P² / 2) · |x*′(P)|

其中 σ 是價格波動度，P 是價格，|x*′(P)| 是 AMM 在價格 P 的 marginal liquidity。LVR 恆為非負、非遞減且可預測的過程，累積到時間 t 的 rebalancing arbitrageur 利潤等於 LVR。

直覺：CFMM 相對於 rebalancing strategy 系統性虧損，原因是價格滑價；CFMM 的每筆交易都以稍差的價格成交。波動度越高、marginal liquidity 越大，LVR 越大。

對 constant product market maker（Uniswap v2），論文 Example 3 給出：每單位時間的 LVR 除以資金池市值等於 σ² / 8。論文舉例，若 ETH-USDC 的日波動度 σ = 5%，則 LP 資金池每天因 LVR 損失約 σ² / 8 = 3.125 bp 的資金池價值。

## 3. 重點發現與分析

### 3.1 實證結果

LVR 論文把分解應用到 Uniswap v2 ETH-USDC 資金池，發現 LP 報酬變異數中超過 99.991% 由對市場風險的 beta 暴露驅動；以變異數計，未避險 LP 損益的變異中只有 0.009% 來自手續費與 adverse selection。這說明若不先扣除市場風險，很難看出 LP 的微結構損益。

### 3.2 被動 LP 的可行性

McMenamin、Daza 與 Mazorra 的論文〈An Automated Market Maker Minimizing Loss-Versus-Rebalancing〉（Diamond）認為，AMM 以過時價格提供給套利者的成本，使現有形式的 AMM 對被動 LP 而言不是可行的投資選項。他們提出 Diamond：由 block producer 拍賣捕捉 AMM 價格與外部市場價格之間套利的權利，拍賣收益由資金池與 block producer 分享，並證明對 block producer 保持 incentive compatible。

### 3.3 一致與分歧

- 一致：LVR 論文與 Diamond 論文都把 LP 的主要成本歸因於套利者利用 AMM 的過時報價，也就是 adverse selection。
- 觀點差異：LVR 論文把 LVR 定位為衡量成本的工具，並指出在風險中立期望下，impermanent loss 與 LVR 的期望相等，但 LVR 不含市場風險成分；Diamond 論文則以 LVR 為設計目標，嘗試在協議層保留 LVR。
- Uniswap v2 白皮書本身沒有討論 LVR，只在說明任意 ERC20 交易對時提到，兩個相關資產（例如兩個美元穩定幣）組成的交易對，LP 通常承受較少的 impermanent loss。

### 3.4 限制

- LVR 是連續時間模型下的結果，依賴價格動態的模型假設；實際鏈上區塊是離散的，套利也受 gas、區塊時間與 MEV 影響。今天的來源沒有完整討論這些離散因素（未驗證）。
- σ² / 8 的簡潔公式適用於 constant product 且權重均等的情況；論文指出對其他加權幾何平均做市商，比例為 θ(1 - θ) σ² / 2。
- Diamond 是研究提案，其實際部署情況今天沒有查證（未驗證）。
- 手續費收入是否足以補償 LVR，取決於交易量與波動度；LVR 本身只衡量成本面。

## 4. 與 Dennis 的工作與學習的關聯

- web3 / DeFi 興趣：LVR 是評估 LP 策略與 AMM 設計的核心指標，比 impermanent loss 更適合做跨期間比較。
- 資料工程：計算 LVR 需要高頻價格與資金池狀態資料，屬於鏈上資料分析的典型工作負載。
- 安全背景：套利與 MEV 涉及交易排序與區塊建構，與系統安全、激勵設計相關；Diamond 的拍賣設計就是一個例子。

## 5. 延伸平台與課程（免費或可免費旁聽）

| 名稱 | 連結 | 存取 | 登入 |
|---|---|---|---|
| Stanford CS251 Blockchain Technologies（Fall 2026），課程頁含講義與作業 | [課程頁](https://cs251.stanford.edu/) | free（公開頁面） | 不需要 |
| Uniswap 開發者文件，How Uniswap Works | [文件](https://docs.uniswap.org/contracts/v2/concepts/protocol-overview/how-uniswap-works) | free | 不需要 |
| a16z crypto，LVR: Quantifying the Cost of Providing Liquidity to Automated Market Makers | [文章](https://a16zcrypto.com/posts/article/lvr-quantifying-the-cost-of-providing-liquidity-to-automated-market-makers/) | free | 不需要 |

## 6. 學習路徑

1. 讀 Uniswap v2 Core 白皮書，掌握 constant product 不變量、手續費與價格預言機設計。
2. 讀 Uniswap 文件 How Uniswap Works，比較 v2、v3、v4 的 LP 部位表示方式。
3. 讀 a16z 的 LVR 解說文章，建立直覺。
4. 讀 LVR 論文第 2、3 節與 Example 3，推導 σ² / 8。
5. 讀 Diamond 論文，了解以協議設計降低 LVR 的思路。
6. 實作：用歷史價格與資金池資料，計算某資金池在一段期間的累積 LVR，並與手續費收入比較。

## 7. 自我測驗

1. impermanent loss 作為損失指標有哪些缺點？
2. LVR 如何修正這些缺點？
3. 對 Uniswap v2 類型的 constant product AMM，單位時間 LVR 佔資金池價值的比例是多少？
4. 為什麼分析 LP 損益時要先扣除 beta 暴露？
5. Diamond 如何嘗試把 LVR 留在資金池？

### 答案

1. 不能乾淨地跨時間累加，且數值與正負號可能因任意選擇起始點而改變。
2. 把長區間切成許多小區間，在每個小區間計算 impermanent loss 後加總，並以 rebalancing strategy 作為基準，分離出市場風險。
3. σ² / 8，其中 σ² 是瞬時變異數。
4. 因為 LP 報酬變異數幾乎都來自市場風險；LVR 論文在 ETH-USDC 資金池中發現超過 99.991% 的變異數由 beta 暴露驅動。
5. 由 block producer 拍賣捕捉資金池與外部價格之間套利的權利，拍賣收益由資金池與 block producer 分享。

## 8. 來源清單

| 來源 | 連結 | 類型 |
|---|---|---|
| Milionis, Moallemi, Roughgarden, Zhang, Automated Market Making and Loss-Versus-Rebalancing（arXiv v6） | [arXiv:2208.06046](https://arxiv.org/abs/2208.06046) | 論文（一手） |
| Adams, Zinsmeister, Robinson, Uniswap v2 Core（2020 年 3 月） | [PDF](https://app.uniswap.org/whitepaper.pdf) | 白皮書（一手） |
| McMenamin, Daza, Mazorra, An Automated Market Maker Minimizing Loss-Versus-Rebalancing | [arXiv:2210.10601](https://arxiv.org/abs/2210.10601) | 論文 |
| Uniswap Developers, How Uniswap Works | [文件](https://docs.uniswap.org/contracts/v2/concepts/protocol-overview/how-uniswap-works) | 官方文件 |
| a16z crypto, LVR: Quantifying the Cost of Providing Liquidity to Automated Market Makers | [文章](https://a16zcrypto.com/posts/article/lvr-quantifying-the-cost-of-providing-liquidity-to-automated-market-makers/) | 解說文章 |

以上來源都在 2027-01-01 實際開啟並閱讀。Uniswap 文件與 a16z 文章主要用於確認概念與作為延伸閱讀，公式與數據以論文為準。
