# AI / ML（GeoAI）：Location Encoding（位置編碼）與預訓練位置嵌入（試跑）

- 日期：2027-01-01（每日研讀試跑，批次 D）
- 領域：ai-ml（Tier 2，輪替順序 17；本篇偏向 GeoAI）
- 主題 slug：location-encoding-geoai

## 1. 主題與為什麼重要

Location encoding（位置編碼）指把一個地理座標映射到向量空間，讓這個向量能直接餵給 SVM、神經網路等機器學習模型。Mai 等人的綜述把 location encoding 定義為一種 inductive、與任務無關的地理座標編碼技術，並指出它是把點、線、面、圖、raster 等空間資料納入深度學習模型的基礎步驟。

對已經熟悉深度學習的人，這個主題的價值在於它處理的是「座標本身不適合直接當特徵」這個問題。Space2Vec 論文指出，在它之前並沒有通用的空間表示模型，常見做法只是把研究區域切成格子（discretization），或把座標直接丟進 feed-forward network。綜述也提醒，raster 資料可以直接用 CNN，但點資料沒有固定的鄰居結構，不能直接套用 CNN，因此需要專門的編碼方式。

後續的 SatCLIP 把問題再往前推一步：不只編碼「位置在哪裡」，而是用衛星影像預訓練出「這個位置長什麼樣」的嵌入，目標是讓下游模型能外推到沒有標註資料的地區。

## 2. 核心概念

### 2.1 兩類 location encoder

綜述把既有方法分成兩類：

- single point location encoder，Enc(x)：只輸入一個座標 x，輸出嵌入。
- aggregation location encoder，Enc(P, x)：除了 x，還利用一組點集合 P（例如鄰近 POI）的資訊。

綜述並以四個特性比較各方法：是否 parametric、是否 multi-scale、是否 distance preserving、是否 direction aware。

### 2.2 兩個期望性質

- Distance preservation：兩個位置越近，嵌入的內積或相似度越大；綜述把這視為 Tobler's First Law of Geography 在 location encoding 上的反映。
- Direction awareness：方向相近的位置應有相近的嵌入。綜述指出，相較於 distance preservation，如何讓 encoder 具備方向感知的研究少得多。

### 2.3 Space2Vec：多尺度週期表示

Space2Vec（Mai 等人，ICLR 2020 spotlight）借用哺乳類 grid cell 的多尺度週期表示。它的 point space encoder 形式是 Enc(x) = NN(PE(x))，其中 PE(x) 是多個尺度的正弦、餘弦表示串接，再接全連接 ReLU 層。

- theory 版本：在二維平面上取三個彼此夾角 120 度的單位向量 a1、a2、a3，對每個尺度 s 與每個方向 j，計算 cos(<x, aj> / (λmin · g^(s/(S-1)))) 與對應的 sin，其中 g = λmax / λmin。每個尺度產生 6 維，共 6S 維。
- grid 版本：受 Transformer positional encoding 啟發，對 x 的每個座標分量分別做正弦、餘弦編碼。

論文的 Theorem 1（引用 Gao 等人 2019）說明單一尺度的表示具有週期性，因此不能構成全域唯一的位置編碼：可能存在 x ≠ y 但編碼相同。這正是需要疊加多個尺度的原因之一。

論文也設計了兩種 decoder：location decoder 只用位置嵌入重建該點的特徵；spatial context decoder 則用鄰近點的嵌入，透過以空間關係為條件的 multi-head attention 重建中心點特徵。

### 2.4 SatCLIP：用衛星影像預訓練位置嵌入

SatCLIP（Klemmer 等人，arXiv v3，2024-04-12）用 CLIP 式的對比學習目標，把位置座標與該位置的 Sentinel-2 影像配對：location encoder 與 image encoder 同時訓練，讓對應的位置與影像嵌入在共同空間中靠近。

- 預訓練資料 S2-100K：100,000 張 256 × 256 像素、12 波段的 Sentinel-2 影像，取樣接近全球陸地均勻分布。
- Location encoder：Siren(SH)，以 spherical harmonics（球諧函數）作為位置編碼，再接 sinusoidal representation network（Siren）。Legendre 多項式的數量 L 控制空間平滑度，L 越大解析度越細。
- 輸出：256 維的位置嵌入，論文強調 location encoder 很小，不需要 GPU 也能快速編碼座標。

## 3. 重點發現與分析

### 3.1 Space2Vec 的實驗結果

- POI 資料：拉斯維加斯 POI，座標先投影到 NAD83/Conus Albers。baselines 包括 direct（直接用 feed-forward net）、tile（格子離散化）、wrap（Mac Aodha 等人的座標 wrap）、rbf。
- 位置建模：theory（λmin = 50）在 context decoder 下的測試 MRR 為 0.144、HIT@5 為 20.0；wrap 為 0.119 與 15.8；direct 為 0.090 與 11.3。
- 尺度分析：論文把 POI 類型依分布尺度分組，結論是 tile 與 rbf 這類帶有尺度參數的方法只能在某一個尺度表現好，其他尺度表現差；多尺度表示則能同時處理不同尺度的分布。
- 影像分類：在 BirdSnap 與 NABirds 上，結合影像預測與空間先驗後，grid 與 theory 都優於先前方法；theory 在 NABirds 優於 grid，但在 BirdSnap 沒有勝過 grid。

### 3.2 SatCLIP 的實驗結果

- 九個下游任務中，SatCLIP（L = 10 或 L = 40）在七個任務以明顯差距取得最佳成績。例外是只涵蓋加州的 California Housing 與只涵蓋美國本土的 Median Income，這兩個任務上以美國為主的 MP-16 資料訓練的 GeoCLIP 表現相當或更好。
- 地理外推：在整個洲被保留為測試集的設定下，SatCLIP L = 10 在亞洲與非洲合計取得 8 項最佳，L = 40 為 5 項，GeoCLIP 為 4 項。
- 解析度取捨：L = 40 在區域性任務較好，但較容易 overfitting；L = 10 較平滑，較適合地理外推。

### 3.3 各來源一致與分歧之處

- 一致：三篇論文都認為直接把經緯度丟進神經網路不足以捕捉空間分布，也都採用「非參數位置編碼 PE 加上小型神經網路」的共同形式。SatCLIP 論文明確把 location encoder 寫成 fc = NN(PE(c))。
- 分歧或演進：2022 年的綜述把「球面位置編碼」列為未來方向，指出當時沒有能保留球面距離的 location encoder，並以 wrap 為例說明它不是 spherical distance-preserved encoder。2024 年的 SatCLIP 則採用專為球面座標設計的 spherical harmonics 編碼。這顯示球面編碼是這段期間的進展方向（此為根據兩篇文獻時間與內容的比較，非原文直接陳述）。
- 目標不同：Space2Vec 主要從點資料本身以 unsupervised 方式學習空間分布；SatCLIP 則引入衛星影像作為位置的語意內容。SatCLIP 論文也指出，只用原始座標的模型只能依賴空間相依性，無法反映地表條件。

### 3.4 限制

- Space2Vec 的 POI 實驗使用投影座標（平面），不是球面座標；論文未來工作提到社群網路分析與海表面溫度預測等更複雜的 GIS 任務。
- SatCLIP 自列三項限制：只用 Sentinel-2 影像作為位置的內容來源；預訓練權重的空間尺度受 L 限制，對極高解析度或局部現象需要進一步研究；時間被邊緣化，S2-100K 橫跨兩年並包含季節差異，但沒有直接建立 f(lat, lon, time) 的時空編碼。
- 下游評估都是在凍結的位置嵌入上訓練 MLP，結果反映的是嵌入加上簡單下游模型的組合，不能直接推論到任意下游架構。

## 4. 與 Dennis 的工作與學習的關聯

- GeoAI MSc 轉系：location encoding 是 GeoAI 的基礎表示問題，綜述標題即直接以 GeoAI 為對象。SatCLIP 的地理外推實驗，與空間資料常見的「訓練區與預測區不同」問題直接相關。
- GeoContext Live：該專案處理 IP 定位的不確定性。位置嵌入提供另一種思路：與其把座標當精確點，不如把位置表示成帶有空間尺度的向量。不過今天的來源沒有討論 IP 定位，這只是概念上的連結。
- 工程面：SatCLIP 釋出 PyTorch 預訓練模型，location encoder 小到不需 GPU，適合在一般環境做下游實驗。

## 5. 延伸平台與課程（免費或可免費旁聽）

| 名稱 | 連結 | 存取 | 登入 |
|---|---|---|---|
| SatCLIP 官方 PyTorch 實作與預訓練模型 | [GitHub](https://github.com/microsoft/satclip) | free | 不需要 |
| TorchGeo：PyTorch 地理空間資料集、sampler 與預訓練模型 | [文件](https://torchgeo.readthedocs.io/en/stable/) | free | 不需要 |
| The New Science of Maps：GeoAI Learning Path（只列其中免費文章與影片） | [頁面](https://www.thenewscienceofmaps.com/learning-journeys/geoai) | 部分 free | 不需要 |

注意：The New Science of Maps 的學習路徑中，兩門課程與書籍的完整內容連到 Gumroad，頁面只說各有免費 sample，因此不列為免費課程，只參考其中標示為免費的文章與影片。

## 6. 學習路徑

1. 讀綜述〈A Review of Location Encoding for GeoAI〉第 2 節與第 4 節，掌握 single point 與 aggregation encoder、distance preservation、direction awareness 與 multi-scale 的分類。
2. 讀 Space2Vec 第 4 節，手算 theory 與 grid 兩種 PE 在不同 λmin 下的差異。
3. 讀 SatCLIP 第 2 節與第 4 節，理解對比學習目標、spherical harmonics 與 L 的作用，以及插值與外推評估的差別。
4. 實作：用 SatCLIP 預訓練模型產生位置嵌入，接到簡單 MLP，並用空間區塊切分（而非隨機切分）評估外推能力。
5. 延伸：綜述列出的時空點編碼與區域（polygon）表示學習。

## 7. 自我測驗

1. 為什麼單一尺度的週期性位置編碼不能當作全域唯一的位置編碼？
2. Space2Vec 的 theory 版本與 grid 版本在編碼方式上有何不同？
3. SatCLIP 的 L = 10 與 L = 40 各適合什麼情境？
4. 為什麼 SatCLIP 在 California Housing 與 Median Income 上沒有勝過 GeoCLIP？
5. 綜述提出的兩個期望性質是什麼？

### 答案

1. 因為正弦與餘弦具有週期性，可能存在 x ≠ y 但編碼相同的情況（Space2Vec Theorem 1 後的說明）。
2. theory 版本用三個夾角 120 度的方向投影座標，模擬 grid cell 的六角模式；grid 版本則對每個座標分量分別做正弦、餘弦編碼，類似 Transformer 的 positional encoding。
3. L = 40 解析度較細，在區域性任務較好但較易 overfitting；L = 10 較平滑，較適合跨地區的地理外推。
4. 這兩個資料集只涵蓋加州或美國本土，而以美國為主的 MP-16 資料訓練的 GeoCLIP 在這種區域性任務上表現相當或更好。
5. Distance preservation 與 direction awareness。

## 8. 來源清單

| 來源 | 連結 | 類型 |
|---|---|---|
| Mai, Janowicz, Yan, Zhu, Cai, Lao, Multi-Scale Representation Learning for Spatial Feature Distributions using Grid Cells（Space2Vec），ICLR 2020 | [arXiv:2003.00824](https://arxiv.org/abs/2003.00824) | 論文（一手） |
| Klemmer, Rolf, Robinson, Mackey, Rußwurm, SatCLIP: Global, General-Purpose Location Embeddings with Satellite Imagery（arXiv v3） | [arXiv:2311.17179](https://arxiv.org/abs/2311.17179) | 論文（一手） |
| Mai, Janowicz, Hu, Gao, Yan, Zhu, Cai, Lao, A Review of Location Encoding for GeoAI: Methods and Applications | [arXiv:2111.04006](https://arxiv.org/abs/2111.04006) | 綜述論文 |
| microsoft/satclip 程式庫頁面 | [GitHub](https://github.com/microsoft/satclip) | 官方程式庫 |
| TorchGeo 文件 | [TorchGeo](https://torchgeo.readthedocs.io/en/stable/) | 官方文件 |

以上來源都在 2027-01-01 實際開啟並閱讀。SatCLIP 與 TorchGeo 頁面只確認其公開可讀與內容定位，報告中的技術細節以論文為準。
