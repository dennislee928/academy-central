---
title: 數學：Singular Value Decomposition（奇異值分解）
date: 2027-01-02
domain: mathematics
fact_check: jounalist-pass
legal_check: legal-pass
---

# 數學：Singular Value Decomposition（奇異值分解）

- 日期：2027-01-02（第二輪第一天）
- 領域：mathematics（Tier 1，輪替順序 1）
- 主題 slug：singular-value-decomposition
- 先備閱讀：[特徵值與特徵向量](2027-01-01-mathematics-eigenvalues-eigenvectors.md)、[對角化、Markov 穩態與特徵值迭代](2027-01-01-mathematics-laff-week12-eigen-diagonalization.md)

## 1. 主題與為什麼重要

上一輪的特徵值與特徵向量只適用於方陣，而且有些方陣無法對角化。可是資料常常不是方陣：一張衛星影像可以排成「地點 × 波段」，一份監控紀錄可以排成「時間 × 指標」，神經網路的權重矩陣則把一種維度的輸入送到另一種維度的輸出。奇異值分解（Singular Value Decomposition，SVD）讓任何實矩陣都能拆成幾個簡單的步驟，所以適用範圍比特徵分解更廣。Austin 的第 7 章導言和 Dive into Deep Learning（D2L）都從這個缺口切入。

選擇這個主題，是因為它直接沿用昨天學過的對稱矩陣特徵分解，同時不重複已介紹的 Markov 穩態與 PageRank；PCA 在昨天的課程筆記中也已提過，今天只用一小節說明它和 SVD 的關係。

SVD 重要還因為它會把矩陣的組成部分按影響大小排序。MIT 18.065 第 6 講就以此描述 SVD：把矩陣拆成 rank-one 的小塊，並依重要性排列。保留前面幾塊，就能用較少的數字近似原本的大矩陣。

## 2. 核心概念

### 2.1 直覺：一組橢圓就能描述平面上的線性變換

在輸入平面上畫一個單位圓，圓上每個點代表一個長度為 1 的輸入向量。把矩陣 A 作用在整個圓上，通常會得到一個可能傾斜的橢圓；如果矩陣壓掉了一個方向，橢圓會扁成一條線。D2L 用這個幾何圖像說明 SVD。

- 橢圓各條軸的半長，就是奇異值（singular value）σ。最大的 σ₁ 是矩陣能把單位向量拉長的最大倍數。
- 橢圓各條軸所指的方向，是輸出端的左奇異向量（left singular vector）u。
- 輸入端原本落在這些軸上的方向，是右奇異向量（right singular vector）v。這些輸入方向彼此互相垂直，輸出方向也彼此互相垂直。

特徵向量問的是：哪些方向經過 A 之後仍留在原來的直線上？SVD 改問：哪些輸入方向被拉伸得最多或最少，以及它們被送到哪個輸出方向？因此輸入和輸出可以使用兩套不同的座標。上一輪的對角化用同一組特徵向量描述輸入與輸出；SVD 允許兩邊不同，換來的是每個矩陣都存在分解（Austin 7.4）。

### 2.2 名詞解釋

| 名詞 | 意思 |
|---|---|
| transpose（轉置） | 把矩陣的列與行互換，記作 Aᵀ |
| orthonormal（標準正交） | 一組向量長度都是 1，而且兩兩互相垂直 |
| orthogonal matrix（正交矩陣） | 行向量構成標準正交基的方陣 Q，滿足 QᵀQ = I，所以 Q⁻¹ = Qᵀ；它保持長度與角度，可能是旋轉、鏡射或兩者的組合 |
| Gram matrix | G = AᵀA，一定是對稱矩陣 |
| singular value（奇異值） | 描述某個特定輸入方向被拉伸多少倍的非負數 |
| right / left singular vector | 右奇異向量在輸入空間，左奇異向量在輸出空間；名稱來自它們在公式 UΣVᵀ 中的位置 |
| rank（秩） | 矩陣輸出所能張成的空間維度，等於非零奇異值的個數 |
| outer product（外積） | 行向量乘以列向量，u vᵀ 會得到一個秩為 1 的矩陣（u、v 皆非零時） |
| Frobenius norm | 把矩陣所有元素平方相加再取平方根，用來衡量整體誤差 |
| spectral norm | 矩陣對單位向量的最大拉伸倍數，等於 σ₁ |

### 2.3 形式定義

對任何 m × n 實矩陣 A，都存在

    A = U Σ Vᵀ

其中 U 是 m × m 正交矩陣，V 是 n × n 正交矩陣，Σ 和 A 一樣是 m × n，只有主對角線上可以有非零元素：

    σ₁ ≥ σ₂ ≥ … ≥ 0

把向量 x 依序從右邊算到左邊，可看成三步（D2L 21.5.1）：

1. Vᵀ：把 x 換成以右奇異向量表示的座標。
2. Σ：第 i 個座標乘上 σᵢ，並依矩陣形狀補上零或去掉多出的座標。
3. U：把結果放到輸出空間中對應的左奇異向量方向。

配對關係寫成：

    A vᵢ = σᵢ uᵢ

若 σᵢ = 0，該輸入方向就被送到零向量。

### 2.4 如何從前面學過的特徵分解得到 SVD

關鍵是輸出長度的平方：

    ‖A x‖² = (A x)ᵀ (A x) = xᵀ (AᵀA) x

A 本身不一定是方陣，但 AᵀA 一定是 n × n 對稱矩陣，可以用標準正交的特徵向量對角化。左邊是長度平方，所以特徵值不會是負的。手算步驟如下（Austin 7.4、Nicholson 8.6）：

1. 計算 AᵀA。
2. 求它的特徵值 λᵢ，由大到小排列，並取標準正交的特徵向量 vᵢ。
3. 令 σᵢ = √λᵢ。
4. 對 σᵢ > 0，令 uᵢ = A vᵢ / σᵢ。
5. 若需要完整的 U，再補足其他與前面向量標準正交的方向。

第 4 步直接用 A 產生 uᵢ，可以確保左右兩組向量的正負號配對正確。這些 uᵢ 同時也是 AAᵀ 的特徵向量（MIT 18.065 第 6 講、D2L）。

### 2.5 自製範例：一個 3 × 2 矩陣

以下是本文自訂的矩陣：

    A = | 2  -2 |
        | 2  -2 |
        | 1   1 |

它不是方陣，因此沒有自身的特徵向量。先算

    AᵀA = |  9  -7 |
          | -7   9 |

它的特徵值是 16 與 2，對應的單位特徵向量可取

    v₁ = (1, -1) / √2，   v₂ = (1, 1) / √2

例如 AᵀA 作用在 (1, -1) 上得到 (16, -16)。所以

    σ₁ = 4，   σ₂ = √2

再算輸出方向：

    A v₁ = (4, 4, 0) / √2   ⇒   u₁ = (1, 1, 0) / √2
    A v₂ = (0, 0, 2) / √2   ⇒   u₂ = (0, 0, 1)

也就是輸入端的兩個互相垂直方向，分別被送往輸出空間中的另外兩個互相垂直方向，長度變成 4 倍與 √2 倍。若要寫出完整的 3 × 3 矩陣 U，還可補上 u₃ = (1, -1, 0) / √2；它沒有對應的非零奇異值，因為 Σ 是 3 × 2。

### 2.6 拆成小塊，以及低秩近似

把 UΣVᵀ 逐項展開，可得

    A = σ₁ u₁ v₁ᵀ + σ₂ u₂ v₂ᵀ + … + σᵣ uᵣ vᵣᵀ

每一項都是一個簡單的矩陣。只保留前 k 項，稱為 truncated SVD（截斷 SVD），記作 Aₖ。上例只保留第一項：

    A₁ = 4 u₁ v₁ᵀ = | 2  -2 |
                      | 2  -2 |
                      | 0   0 |

D2L 介紹的 Eckart-Young-Mirsky 定理說明，在所有秩不超過 k 的矩陣中，Aₖ 的誤差最小，對 spectral norm 與 Frobenius norm 都成立：

    ‖A - Aₖ‖₂ = σₖ₊₁
    ‖A - Aₖ‖_F² = σₖ₊₁² + … + σᵣ²

另外，矩陣所有元素的平方和等於所有奇異值的平方和。上例中，4 + 4 + 4 + 4 + 1 + 1 = 18 = 16 + 2。保留第一項後，保留的平方能量比例是 16 / 18 = 8 / 9 ≈ 88.9%，相對 Frobenius 誤差是 √(2 / 18) = 1 / 3。

儲存量：原本 m × n 矩陣有 mn 個數，近似矩陣若分開保存各項，需要 k(m + n + 1) 個數（D2L）。這個 3 × 2 小例子不會因此省空間；只有大型矩陣而且奇異值下降得快時，壓縮才有實際效果。

### 2.7 SVD 還能透露什麼

- **秩與四個基本子空間**：非零奇異值的個數就是 rank。前 r 個 u 是 column space（行空間）的標準正交基，後面的 v 是 null space（零空間）的標準正交基（Austin 7.4）。上例 r = 2，所以兩個輸入方向都沒有被壓成零。
- **最小平方與 pseudoinverse**：若 A x = b 沒有精確解，可用 A⁺ = Vᵣ Σᵣ⁻¹ Uᵣᵀ 得到最小平方解。A 的行向量線性相關時，這個解是所有最小平方解中長度最短的（Austin 7.5）。
- **數值敏感度**：condition number（條件數）κ(A) = σ₁ / σᵣ，其中 σᵣ 是 D2L 所指的最小非零奇異值。對可逆方陣解 A x = b 時，b 的相對誤差最多可被放大 κ 倍。D2L 的例子中，一個矩陣的兩列非常接近，κ 約 4 × 10⁴，右端只改動一點，解就大幅改變。上例 κ = 4 / √2 ≈ 2.83。

## 3. 重點發現與分析

### 3.1 各來源一致的地方

- MIT 18.06 第 29 講、MIT 18.065 第 6 講、Austin、Nicholson 與 D2L 都說，任何實矩陣都有 SVD，形式是正交矩陣、對角拉伸、再一個正交矩陣。
- 手算方式一致：奇異值是 AᵀA 特徵值的平方根，右奇異向量是 AᵀA 的特徵向量，左奇異向量由 A vᵢ = σᵢ uᵢ 配對。
- Austin 7.5 與 D2L 都指出，只留最大的 k 個奇異值所對應的項，可得到最佳的低秩近似。
- 實務計算不靠手算步驟。Nicholson 說明實務上有更專門的數值演算法；D2L 進一步解釋，先形成 AᵀA 會讓條件數平方，浮點運算可能因此失去很小的奇異值，所以數值函式庫直接處理 A。NumPy 文件寫明 numpy.linalg.svd 使用 LAPACK 的 _gesdd。

### 3.2 與特徵值的差別

- 奇異值永遠非負；特徵值可以是負數或複數。若 A 是對稱且 positive semidefinite（半正定），SVD 與特徵分解可以一致。一般方陣的奇異值不一定等於特徵值的絕對值（D2L 21.5.1.4）。
- 本文補充兩個自製例子來對照。D = [[-4, 0], [0, 2]] 的特徵值是 -4 和 2，奇異值是 4 和 2，因為 SVD 把方向反轉吸收到正交矩陣中。R = [[0, -2], [2, 0]] 是旋轉 90 度再放大 2 倍，沒有實特徵值，但奇異值都是 2。
- 若要研究重複作用同一個方陣的長期行為，例如昨天的 Markov 鏈，特徵值仍然比較直接。若只要描述一次變換把輸入送到輸出時拉長了多少，SVD 更一般。這是本文對兩篇前次報告與今天來源的整理。

### 3.3 慣例差異與容易混淆的地方

- **「旋轉」的用語**：MIT 18.065 把 U 和 Vᵀ 簡稱為 rotation。D2L 特別補充，這是正交變換的簡稱，也可能包含鏡射。例如上例可檢查行列式：本文所選的 V 為第一行 v₁ = (1, -1)/√2、第二行 v₂ = (1, 1)/√2，行列式是 (1 + 1) / 2 = 1；若把其中一組向量的方向反轉，行列式就可能變成 -1。
- **reduced SVD 的大小**：Austin 的 reduced SVD 只保留 r 個非零奇異值，D2L 稱之為 compact SVD。D2L 另外區分 thin SVD，保留 min(m, n) 項，其中可能仍有零。NumPy 的 full_matrices=False 回傳的是 thin SVD。
- **程式回傳的是 Vᵀ 而不是 V**：NumPy 回傳 U, S, Vh，其中 Vh 已經是 V 的共軛轉置，S 是一維陣列。重建時要用 (U * S) @ Vh（reduced 形式）。Austin 書中 Sage 的寫法則回傳 U, Sigma, V。不要把 NumPy 的 Vh 再轉置一次。
- **PCA 使用左或右奇異向量**：Austin 的共變異數矩陣寫成 (1/N) A Aᵀ，因此主成分是左奇異向量 U。D2L 規定每一列是一個樣本，共變異數是中心化資料的轉置乘上自身，因此主成分是右奇異向量 V。兩邊只是資料排列方向不同，彼此一致。
- **SVD 與 PCA 不完全相同**：PCA 要先把資料中心化。scikit-learn 的 TruncatedSVD 不會先中心化，所以能有效處理 sparse matrix（稀疏矩陣），在文本的詞頻或 TF-IDF 矩陣上稱為 latent semantic analysis（LSA）。
- **奇異向量不唯一**：D2L 說明奇異值是唯一的，但奇異向量可以成對反號；奇異值重複時，還能在對應子空間內旋轉。Nicholson 以單位矩陣為例，任何正交矩陣都能用來寫它的 SVD。scikit-learn 也提醒 components 的正負號可能隨演算法和亂數種子改變，建議訓練一次後保存同一個模型。

### 3.4 限制與容易出錯的地方

- 保留很高比例的平方能量，不代表誤差很小。D2L 指出，保留 95% 時，相對 Frobenius 誤差仍是 √0.05 ≈ 22%。
- 資料平均值不為零時，第一項可能主要反映平均值。D2L 的照片例子中，未減去平均亮度時，rank 4 就能保留 95% 的能量；減去後需要 rank 8。
- 「最佳」只是在指定的矩陣範數下誤差最小。被捨棄的小奇異值方向仍可能包含使用者關心的細節；壓縮前應檢查重建結果。本文的這個提醒是依上述誤差定義所作的判斷。
- 小矩陣直接儲存完整 SVD 可能比原矩陣更大，先比較 k(m + n + 1) 與 mn。
- 最小平方式子要除以奇異值。若保留非常小的奇異值，該方向的誤差會被放大，這可由 pseudoinverse 公式與條件數看出。
- 教材中的小瑕疵：Austin 7.4 在 Proposition 7.4.8 的一個下標把 V 的最後幾個向量寫成 vₘ，但 V 是 n × n，應為 vₙ；同節 Theorem 7.4.9 寫的是正確的 vₙ。
- 本次 MIT 18.06 與 18.065 頁面讀到的是摘要，沒有取得完整逐字稿內容。

## 4. 與 Dennis 的工作與學習的關聯

- **Geospatial Data Science & AI**：昨天提到多光譜衛星影像可用共變異數矩陣做 PCA。今天可以補上另一種算法：先將資料中心化，再直接對資料矩陣做 SVD，不必另外建立共變異數矩陣。使用 Python 時要先確認資料是每一列一個地點，還是每一行一個地點，才能選對 U 或 V。
- **雲端監控與 backend 資料處理**：若把「時間 × 指標」的監控資料寫成矩陣，可以嘗試用自製或去識別的資料練習低秩近似，觀察奇異值下降得多快。這是延伸練習構想，今天的來源沒有直接討論雲端監控；能否據此做異常偵測，未驗證。Austin 7.5 確認的應用是影像壓縮與去雜訊。
- **軟體實作與 Glasgow MSc Software Development**：比較不同函式庫或測試 SVD 結果時，不要直接比對奇異向量是否逐項相同。較穩妥的測試是重建 UΣVᵀ 是否接近原矩陣、比較奇異值，以及檢查 U、V 的行向量是否標準正交。
- **文字資料與安全紀錄**：scikit-learn 說明 TruncatedSVD 可用於稀疏的文本矩陣（LSA）。後端若要整理技術文件或文字紀錄，可以把它當作降維的入門工具；實際用於安全紀錄的效果未驗證。
- **AI 模型**：D2L 提到深度學習中的 LoRA 用兩個較小矩陣的乘積表示低秩更新，與本篇「用少量向量存下大矩陣」的想法相近；這部分可等熟悉 SVD 後再讀。

## 5. 延伸平台與課程（免費或可免費旁聽）

| 名稱 | 連結 | 提供者 | 程度 | 存取類型 | 是否需登入 | 語言 | 適合度 |
|---|---|---|---|---|---|---|---|
| MIT 18.06 Lecture 29: Singular value decomposition | [MIT OCW](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/lecture-29-singular-value-decomposition/) | MIT OpenCourseWare | Undergraduate | free | 不需要 | English | 高。接續昨天的 18.06，既有課程的後續講次 |
| MIT 18.065 Matrix Methods in Data Analysis, Signal Processing, and Machine Learning（Lecture 6） | [MIT OCW](https://ocw.mit.edu/courses/18-065-matrix-methods-in-data-analysis-signal-processing-and-machine-learning-spring-2018/resources/lecture-6-singular-value-decomposition-svd/) | MIT OpenCourseWare | Undergraduate | free | 不需要 | English | 高。從資料分析角度教 SVD，下一講是低秩近似 |
| MIT 18.06SC Singular Value Decomposition | [MIT OCW](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/pages/positive-definite-matrices-and-applications/singular-value-decomposition/) | MIT OpenCourseWare | 未標示（自學版線性代數課程） | free | 不需要 | English | 中高。同一主題的自學版本，附講義摘要與練習 |
| Understanding Linear Algebra（David Austin）7.4、7.5 | [LibreTexts 7.4](https://math.libretexts.org/Bookshelves/Linear_Algebra/Understanding_Linear_Algebra_(Austin)/07%3A_The_Spectral_Theorem_and_singular_value_decompositions/7.04%3A_Singular_Value_Decompositions) | Grand Valley State University | 大學入門 | free | 不需要 | English | 高。延續昨天讀過的同一本書，從幾何慢慢推導 |
| Linear Algebra with Applications（Nicholson）8.6 | [LibreTexts](https://math.libretexts.org/Bookshelves/Linear_Algebra/Linear_Algebra_with_Applications_(Nicholson)/08%3A_Orthogonality/8.06%3A_The_Singular_Value_Decomposition) | University of Calgary 作者，LibreTexts 收錄 | 大學線性代數 | free | 不需要 | English | 中高。證明與計算步驟完整 |
| Dive into Deep Learning 21.5 Singular Value Decomposition and Low-Rank Approximation | [D2L](https://d2l.ai/chapter_mdl-linear-algebra/mdl-svd-low-rank.html)、[中文版](https://zh.d2l.ai/chapter_mdl-linear-algebra/mdl-svd-low-rank.html) | D2L.ai | 中階，需基礎線性代數 | free | 不需要 | English；另有簡體中文版 | 高。數學與 NumPy 程式並重 |
| Mathematical Foundations for Machine Learning，Week 4 | [NPTEL](https://nptel.ac.in/courses/106108702) | IISc Bangalore（NPTEL） | 未標示；先備為中學與大學基礎數學 | free-to-audit | auditing 不需要帳號；保存進度需免費帳號 | English | 中高。第二套講法，含 SVD 的解釋 |

## 6. 學習路徑

1. 複習：矩陣轉置、內積、標準正交向量，以及昨天對角化筆記中「實對稱矩陣可用正交矩陣對角化」這一點。
2. 建立幾何直覺：讀 Austin 7.4 前半，理解單位圓與最大、最小拉伸。
3. 手算：照 2.5 節自己重算一次，再改一個矩陣元素，用 NumPy 核對。
4. 看講課：MIT 18.06 第 29 講，或 MIT 18.065 第 6 講。想聽另一種講法可選 NPTEL 第 4 週。
5. 學應用：Austin 7.5，接著 MIT 18.065 第 7 講（Eckart-Young）與第 9 講（最小平方）。
6. 深入數值問題：D2L 21.5 的條件數部分；需要更嚴謹的證明時讀 Nicholson 8.6。
7. 小練習：自己產生一張灰階矩陣或使用自製資料，比較不同 k 的重建誤差與儲存量。

## 7. 自我測驗

1. 為什麼 SVD 適用於比特徵分解更多的矩陣？
2. 矩陣 A = [[-3, 0], [0, 0]] 的特徵值、奇異值與 rank 分別是什麼？
3. 一個矩陣的奇異值為 6、3、2。只保留前兩項的近似，Frobenius 誤差是多少？保留了多少比例的平方能量？
4. 對 1000 × 800 的矩陣做 rank 10 近似，分開保存各項需要多少個數？與原矩陣相比如何？
5. 兩次計算同一個矩陣的 SVD，得到的 v₁ 方向完全相反，是否代表其中一次算錯？

### 答案

1. SVD 對輸入和輸出各用一組標準正交座標，任何 m × n 實矩陣都存在。特徵分解只適用於部分方陣，需要足夠的線性獨立特徵向量。
2. 特徵值為 -3 與 0。AᵀA = [[9, 0], [0, 0]]，所以奇異值為 3 與 0，rank 為 1。
3. Frobenius 誤差是 2。保留比例為 (36 + 9) / (36 + 9 + 4) = 45 / 49 ≈ 91.8%。
4. 10 × (1000 + 800 + 1) = 18,010 個數；原矩陣有 800,000 個數，約為原來的 2.25%。
5. 不一定。若對應的 u₁ 也一起反號，乘積不變。應檢查重建結果、奇異值與正交性。

## 8. 來源清單

| 來源 | 連結 | 類型 |
|---|---|---|
| David Austin, Understanding Linear Algebra, Chapter 7 導言 | [LibreTexts](https://math.libretexts.org/Bookshelves/Linear_Algebra/Understanding_Linear_Algebra_(Austin)/07%3A_The_Spectral_Theorem_and_singular_value_decompositions) | 開放教科書（一手教材） |
| David Austin, Understanding Linear Algebra, 7.4 Singular Value Decompositions | [LibreTexts](https://math.libretexts.org/Bookshelves/Linear_Algebra/Understanding_Linear_Algebra_(Austin)/07%3A_The_Spectral_Theorem_and_singular_value_decompositions/7.04%3A_Singular_Value_Decompositions) | 開放教科書（一手教材） |
| David Austin, Understanding Linear Algebra, 7.5 Using Singular Value Decompositions | [LibreTexts](https://math.libretexts.org/Bookshelves/Linear_Algebra/Understanding_Linear_Algebra_(Austin)/07%3A_The_Spectral_Theorem_and_singular_value_decompositions/7.05%3A_Using_Singular_Value_Decompositions) | 開放教科書（一手教材） |
| W. Keith Nicholson, Linear Algebra with Applications, 8.6 The Singular Value Decomposition | [LibreTexts](https://math.libretexts.org/Bookshelves/Linear_Algebra/Linear_Algebra_with_Applications_(Nicholson)/08%3A_Orthogonality/8.06%3A_The_Singular_Value_Decomposition) | 開放教科書（一手教材） |
| MIT 18.06 Linear Algebra, Lecture 29: Singular value decomposition（Gilbert Strang） | [MIT OCW](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/lecture-29-singular-value-decomposition/) | 大學課程講次摘要（一手教材） |
| MIT 18.065, Lecture 6: Singular Value Decomposition (SVD)（Gilbert Strang） | [MIT OCW](https://ocw.mit.edu/courses/18-065-matrix-methods-in-data-analysis-signal-processing-and-machine-learning-spring-2018/resources/lecture-6-singular-value-decomposition-svd/) | 大學課程講次摘要（一手教材） |
| Dive into Deep Learning, 21.5 Singular Value Decomposition and Low-Rank Approximation | [D2L](https://d2l.ai/chapter_mdl-linear-algebra/mdl-svd-low-rank.html) | 開放互動教科書 |
| NumPy, numpy.linalg.svd | [NumPy 文件](https://numpy.org/doc/stable/reference/generated/numpy.linalg.svd.html) | 官方軟體文件 |
| scikit-learn, TruncatedSVD | [scikit-learn 文件](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.TruncatedSVD.html) | 官方軟體文件 |

以上來源都在 2027-01-02（台北時間）實際開啟並閱讀。第 5 節另外列出的 MIT 18.06SC、NPTEL 與 D2L 中文版只用於確認課程或頁面資訊，不當成主要研讀內容。MIT 頁面的免費與免帳號條件另以 [MIT OCW About Us](https://ocw.mit.edu/about/) 確認；D2L 的免費線上閱讀另以 [D2L 首頁](https://d2l.ai/) 確認。範例與自我測驗均為本文自製。Eckart-Young 的原始論文本次沒有開啟，定理內容引自 D2L。
