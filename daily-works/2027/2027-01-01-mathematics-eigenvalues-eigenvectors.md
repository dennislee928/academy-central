# 數學：Eigenvalues and Eigenvectors（特徵值與特徵向量）

- 日期：2027-01-01（每日研讀試跑）
- 領域：mathematics（Tier 1，輪替順序 1）
- 主題 slug：eigenvalues-eigenvectors

## 1. 主題與為什麼重要

線性代數把矩陣看成一種「作用」：輸入一個向量 x，輸出另一個向量 Ax。大多數向量經過這個作用後會改變方向。特徵向量（eigenvector）是少數例外：它們經過矩陣作用後仍然留在原本的直線上，只是被拉長、縮短、反向或變成零。對應的縮放倍數就是特徵值（eigenvalue）。

這個主題重要，是因為它把「乘以矩陣」這種較複雜的運算，在特定方向上簡化成「乘以一個數」。Austin 的開放教科書指出，特徵向量重要的原因正是可以把矩陣乘法換成純量乘法。3Blue1Brown 也認為，比起直接讀矩陣的各個元素，特徵向量與特徵值往往更能看出一個線性變換真正在做什麼，而且比較不受座標選擇影響。MIT 18.06 的 Gilbert Strang 在第 21 講說，這一講先回答特徵值與特徵向量是什麼，後面幾講才談它們的用途。

## 2. 核心概念

### 2.1 直覺

想像把一張畫在橡膠膜上的圖拉伸或扭轉。大多數箭頭會被轉到別的方向。但有些箭頭只會沿著自己的方向伸長或縮短，這些方向就是特徵方向。

幾個來源共同使用的例子：

- 投影（projection）：Strang 用投影到一個平面的矩陣說明。已經在平面上的向量投影後不動，所以是特徵向量，特徵值為 1；垂直於平面的向量投影後變成零向量，特徵值為 0。
- 置換（permutation）：交換兩個分量的矩陣，對 (1, 1) 不動（特徵值 1），對 (-1, 1) 則變成相反方向（特徵值 -1）。
- 三維旋轉：3Blue1Brown 指出，三維旋轉的特徵向量（若存在）就是旋轉軸，而且因為旋轉不拉伸，特徵值為 1。

### 2.2 名詞解釋

| 名詞 | 意思 |
|---|---|
| vector（向量） | 有方向與長度的量，可用一組座標表示 |
| matrix（矩陣） | 排成方格的數，代表一個線性變換 |
| linear transformation（線性變換） | 保持向量加法與純量乘法的變換，可用矩陣表示 |
| scalar（純量） | 單純的數，用來縮放向量 |
| eigenvalue（特徵值） | 特徵向量被縮放的倍數，符號通常是 λ（lambda） |
| eigenvector（特徵向量） | 滿足 Av = λv 的非零向量 |
| eigenspace（特徵空間） | 某個特徵值對應的所有特徵向量，加上零向量，形成的子空間 |
| null space（零空間） | 被矩陣送到零向量的所有向量 |
| determinant（行列式） | 方陣的一個數值；行列式為 0 代表矩陣不可逆（singular） |
| characteristic polynomial（特徵多項式） | det(A - λI)，它的根就是特徵值 |
| trace（跡） | 方陣對角線元素的總和 |
| identity matrix（單位矩陣） | 對角線為 1、其餘為 0 的方陣，符號 I |

### 2.3 形式定義

設 A 是 n × n 方陣。若存在非零向量 v 與純量 λ，使得

    A v = λ v

則 v 是 A 的特徵向量，λ 是對應的特徵值。Margalit 與 Rabinoff 特別強調兩點：特徵向量必須是非零向量，因為零向量對任何 λ 都滿足等式，無法決定特徵值；特徵值可以是 0。他們也說明，eigen 這個德文字首大致有「自身」或「特徵」的意思。

### 2.4 怎麼找特徵值與特徵向量

Strang 與 LibreTexts 的做法一致：

1. 把 Av = λv 改寫成 (A - λI) v = 0。
2. 要有非零解，A - λI 必須是 singular，也就是 det(A - λI) = 0。這就是特徵方程式。
3. 先解出 λ。
4. 對每個 λ，求 A - λI 的零空間，得到特徵向量。

以 Strang 第 21 講的例子 A = [[3, 1], [1, 3]] 來說，特徵多項式是 λ² - 6λ + 8 = (λ - 4)(λ - 2)，特徵值是 4 與 2。對應的特徵向量分別可取 (1, 1) 與 (-1, 1)。Strang 也指出，2 × 2 的特徵多項式可寫成 λ² 減去 trace 乘以 λ 再加上 determinant。

### 2.5 有用的性質

- 特徵值的總和等於 trace（Strang 第 21 講）。
- 特徵值的乘積等於 determinant（Strang 在同一講提到）。
- n × n 矩陣最多有 n 個特徵值（Margalit 與 Rabinoff）。
- 同一個特徵值的特徵向量，乘上任何非零純量後仍是特徵向量（Margalit 與 Rabinoff）。
- 把 A 加上 cI，特徵向量不變，特徵值都加上 c（Strang 用加 3I 示範）。
- 三角矩陣的特徵值就是對角線元素（Margalit 與 Rabinoff 的 5.2 節目標；Strang 用三角矩陣示範）。

## 3. 重點發現與分析

### 3.1 各來源一致的地方

- 定義一致：四個來源都用「矩陣作用後仍在同一條直線上」來描述特徵向量，也都要求特徵向量非零。
- 負特徵值：Strang、3Blue1Brown、Austin 都把負特徵值理解為反向但仍在同一直線上。
- 計算步驟一致：Strang、LibreTexts 5.2、3Blue1Brown 都先用 det(A - λI) = 0 找 λ，再解零空間找向量。
- 幾何例子一致：90 度旋轉沒有實特徵向量；shear（推移）只有一條特徵方向。Austin 與 3Blue1Brown 都舉了這兩類例子，Strang 也用 90 度旋轉說明複數特徵值。

### 3.2 需要注意的差異與細節

- 特徵多項式的寫法：Margalit 與 Rabinoff 定義為 det(A - λI)，並指出首項是 (-1)ⁿ λⁿ。有些教材寫 det(λI - A)，兩者只差一個正負號，根相同。閱讀不同教材時要注意這個慣例差異（此點為一般慣例說明，今天讀的頁面以 det(A - λI) 為準）。
- 實數與複數：3Blue1Brown 說 90 度旋轉「沒有特徵向量」，是在實數範圍內討論。Strang 則算出特徵方程式 λ² + 1 = 0，得到複數特徵值 i 與 -i，並指出實矩陣的複數特徵值會以共軛成對出現。兩者不矛盾，差別在是否允許複數。
- 對稱矩陣：Strang 說對稱矩陣的特徵值是實數，且例子中的特徵向量互相垂直；離對稱越遠，越可能出現複數特徵值。

### 3.3 限制與容易出錯的地方

- 特徵值重複不一定有足夠的特徵向量。Strang 用 [[3, 3], [0, 3]] 說明：特徵值 3 重複，但只有一條特徵方向，因此特徵向量無法構成完整的基底。Austin 也指出 shear 矩陣 [[2, 1], [0, 2]] 的特徵向量無法組成 R² 的基底。
- 特徵值不能直接相加。Strang 特別提醒：一般情況下，A + B 或 AB 的特徵值不等於 A 與 B 特徵值的和或乘積，因為兩個矩陣的特徵向量通常不同。只有加上單位矩陣的倍數時才有簡單規則。
- 特徵值只對方陣定義（Margalit 與 Rabinoff）。
- 高次多項式求根不容易。Strang 提到 n 較大時要解 n 次方程；實務上大型矩陣通常改用數值方法，但今天的來源沒有展開這部分（未驗證細節）。
- 來源中的小瑕疵：LibreTexts 5.2 的 Example 3 在計算特徵向量時，中間步驟寫成 A - (3 + √2)I，但該特徵值是 3 + 2√2，看起來是排版筆誤；最終給出的特徵空間結果本身沒有在此重新驗算。

## 4. 與 Dennis 的工作與學習的關聯

- 研究所準備：線性代數是機器學習與 GeoAI 的基礎。3Blue1Brown 提到，若一組特徵向量足以張成整個空間，就能換到以特徵向量為基底的座標（eigenbasis），讓變換變成對角矩陣，矩陣的高次方也變得容易計算。這是之後理解 diagonalization 與 PCA 的入口。PCA 本身今天沒有讀原始來源，細節留待之後（未驗證）。
- 重複作用的系統：Austin 用租車公司兩個據點之間的車輛流動示範，把每天的狀態寫成 x(k+1) = A x(k)，並用特徵向量拆解初始狀態，觀察多天之後的變化。這類「反覆套用同一個矩陣」的思路，也出現在網路上的排名與狀態轉移模型。Austin 的章節目錄列有 Markov chains 與 PageRank，但今天沒有讀該節。
- 雲端與資料工程背景：矩陣運算在資料處理與數值計算中很常見。LAFF 課程說明特別強調把手算、數學抽象與程式實作連起來，適合作為之後把理論寫成程式的練習。

## 5. 延伸平台與課程（免費或可免費旁聽）

| 名稱 | 連結 | 存取 | 登入 |
|---|---|---|---|
| MIT 18.06 Linear Algebra，Lecture 21 與後續第 22 講 diagonalization | [MIT OCW](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/lecture-21-eigenvalues-and-eigenvectors/) | free | 不需要 |
| 3Blue1Brown：Eigenvectors and eigenvalues | [3Blue1Brown](https://www.3blue1brown.com/lessons/eigenvalues) | free | 不需要 |
| Khan Academy：Introduction to eigenvalues and eigenvectors | [Khan Academy](https://www.khanacademy.org/math/linear-algebra/alternate-bases/eigen-everything/v/linear-algebra-introduction-to-eigenvalues-and-eigenvectors) | free | 內容不需要 |
| NPTEL Linear Algebra（IIT Madras） | [NPTEL](https://nptel.ac.in/courses/111106051) | free-to-audit | auditing 不需要 |
| Stanford EE263 Introduction to Linear Dynamical Systems | [SEE](https://see.stanford.edu/Course/EE263) | free | 不需要 |
| UTAustinX LAFF（第 12 週 Eigenvalues and Eigenvectors） | [edX](https://www.edx.org/learn/linear-algebra/the-university-of-texas-at-austin-linear-algebra-foundations-to-frontiers) | free-to-audit | 旁聽需免費帳號（login required） |

## 6. 學習路徑

1. 先補基礎：向量、矩陣乘法、線性變換、零空間、行列式。可用 Khan Academy 線性代數單元，或 OpenLearn 的 Introduction to linear equations and matrices。
2. 建立直覺：看 3Blue1Brown 的 Eigenvectors and eigenvalues，搭配文字版。
3. 讀定義與範例：LibreTexts 的 Interactive Linear Algebra 5.1，以及 Austin 的 4.1。
4. 學計算：MIT 18.06 第 21 講（可看逐字稿），再讀 LibreTexts 5.2 特徵多項式。
5. 往下延伸：MIT 18.06 第 22 講 diagonalization、第 25 講 symmetric matrices、第 29 講 singular value decomposition。
6. 應用：Austin 第 4 章後段的 dynamical systems，以及 Stanford EE263 的應用線性代數。

## 7. 自我測驗

1. 為什麼零向量不算特徵向量？
2. 投影到一個平面的矩陣，有哪些特徵值？
3. 求特徵值時，為什麼要解 det(A - λI) = 0？
4. 90 度旋轉矩陣在實數範圍內有沒有特徵向量？特徵方程式會得到什麼？
5. 已知 A 的特徵值，能否直接推出 A + B 的特徵值？

### 答案

1. 因為對任何 λ 都有 A0 = 0 = λ0，無法決定對應的特徵值。
2. 1 與 0。平面上的向量投影後不變（特徵值 1），垂直於平面的向量投影後變成零（特徵值 0）。
3. 因為 (A - λI)v = 0 要有非零解，A - λI 必須 singular，而 singular 方陣的行列式為 0。
4. 沒有實特徵向量，因為每個向量都被轉離原本的直線。特徵方程式是 λ² + 1 = 0，特徵值為 i 與 -i。
5. 一般不能。除非 B 是單位矩陣的倍數，否則兩個矩陣的特徵向量通常不同，A + B 的特徵值要重新計算。

## 8. 來源清單

| 來源 | 連結 | 類型 |
|---|---|---|
| MIT OpenCourseWare 18.06 Linear Algebra, Lecture 21: Eigenvalues and eigenvectors（Gilbert Strang），含逐字稿 | [課程頁](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/lecture-21-eigenvalues-and-eigenvectors/)、[YouTube 版](https://www.youtube.com/watch?v=cdZnhQjJu4I) | 大學課程講授與逐字稿（一手教材） |
| Margalit and Rabinoff, Interactive Linear Algebra, 5.1 Eigenvalues and Eigenvectors | [LibreTexts](https://math.libretexts.org/Bookshelves/Linear_Algebra/Interactive_Linear_Algebra_(Margalit_and_Rabinoff)/05%3A_Eigenvalues_and_Eigenvectors/5.01%3A_Eigenvalues_and_Eigenvectors) | 開放教科書 |
| Margalit and Rabinoff, Interactive Linear Algebra, 5.2 The Characteristic Polynomial | [LibreTexts](https://math.libretexts.org/Bookshelves/Linear_Algebra/Interactive_Linear_Algebra_(Margalit_and_Rabinoff)/05%3A_Eigenvalues_and_Eigenvectors/5.02%3A_The_Characteristic_Polynomial) | 開放教科書 |
| David Austin, Understanding Linear Algebra, 4.1 An introduction to Eigenvalues and Eigenvectors | [LibreTexts](https://math.libretexts.org/Bookshelves/Linear_Algebra/Understanding_Linear_Algebra_(Austin)/04%3A_Eigenvalues_and_eigenvectors/4.01%3A_An_introduction_to_eigenvalues_and_eigenvectors) | 開放教科書 |
| 3Blue1Brown, Eigenvectors and eigenvalues（Grant Sanderson；文字版 Kurt Bruns 與 James Schloss） | [3Blue1Brown](https://www.3blue1brown.com/lessons/eigenvalues) | 影片課程文字版 |

以上來源都在 2027-01-01 實際開啟並閱讀。Khan Academy 的特徵值影片頁有打開，但頁面只顯示簡介與討論，沒有讀到講解內容，因此不列為研讀來源。
