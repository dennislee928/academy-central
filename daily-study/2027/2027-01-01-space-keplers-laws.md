# 太空：Kepler's Laws of Planetary Motion（克卜勒行星運動定律）（試跑）

- 日期：2027-01-01（每日研讀試跑，Batch A）
- 領域：space（Tier 1 前段，輪替順序 4）
- 主題 slug：keplers-laws

## 1. 主題與為什麼重要

克卜勒定律（Kepler's laws）描述行星如何繞太陽運行。它回答三個問題：軌道是什麼形狀？行星在軌道上的速度如何變化？軌道大小和繞行一圈的時間有什麼關係？

OpenStax《Astronomy 2e》說，克卜勒的三個定律「為行星在太空中的路徑提供了精確的幾何描述」，讓人們能以大幅提升的精確度計算行星位置。NASA 則指出，克卜勒定律是牛頓發展萬有引力理論的重要基礎，而牛頓版本的第三定律至今仍是測量遙遠天體質量的主要依據之一。

對初學者來說，這個主題的價值在於：它從「觀察資料」出發，得到簡單的數學規則，再由牛頓解釋背後的原因。這是科學方法的經典例子。

## 2. 核心概念

### 2.1 背景：從觀測到定律

- Tycho Brahe 在沒有望遠鏡的情況下，做出當時最精確的天文觀測，並在 Hven 島上持續記錄太陽、月亮與行星的位置近 20 年（OpenStax Astronomy 2e）。
- 克卜勒是 Brahe 的助手。NASA 說，Brahe 把火星軌道的問題交給克卜勒，而火星的運動不太符合舊模型。
- 哥白尼的日心模型把太陽放在中心，但 NASA 指出，它錯誤地假設行星軌道是圓形。
- OpenStax 說，克卜勒起初假設軌道是圓形，但無法得到與 Brahe 觀測一致的軌道；研究火星資料後，他發現軌道是稍微扁平的圓，也就是橢圓（ellipse）。

### 2.2 橢圓的基本性質

| 名詞 | 意思 |
|---|---|
| ellipse（橢圓） | 到兩個焦點的距離之和為定值的所有點形成的曲線 |
| focus / foci（焦點） | 橢圓內的兩個特殊點，這個詞是克卜勒為此創造的（OpenStax） |
| major axis（長軸） | 橢圓最寬的直徑 |
| semimajor axis（半長軸） | 長軸的一半，通常用來表示橢圓大小，符號 a |
| eccentricity（離心率） | 描述橢圓扁平程度的數值；圓的離心率為 0 |
| perihelion（近日點） | 行星最接近太陽的位置 |
| aphelion（遠日點） | 行星離太陽最遠的位置 |
| orbital period（軌道週期） | 繞行一圈所需的時間，符號 P |

OpenStax 介紹用兩個圖釘和一條繩子畫橢圓的方法：筆尖移動時，到兩個圖釘的距離之和等於繩長。

OpenStax 也指出，火星軌道的離心率只有約 0.1，按比例畫出來幾乎和圓無法區分，但這個差異對理解行星運動至關重要。

### 2.3 三個定律

綜合 OpenStax Astronomy 2e 與 NASA 的敘述：

1. 第一定律（橢圓定律）：每顆行星繞太陽的軌道是橢圓，太陽位於橢圓的一個焦點。
2. 第二定律（等面積定律）：連接行星與太陽的直線，在相同時間內掃過相同的面積。因此行星在近日點最快，在遠日點最慢（NASA）。
3. 第三定律（週期定律）：行星軌道週期的平方，與半長軸的立方成正比，即 P² ∝ a³。當 P 以年為單位、a 以天文單位（AU）為單位時，P² = a³（OpenStax）。

OpenStax 說，前兩個定律在 1609 年出版的《新天文學》（The New Astronomy）中發表；第三定律在 1619 年發現。NASA 說第三定律出自 1619 年的《世界的和諧》（Harmonices Mundi）。

一個天文單位（AU）是地球到太陽的平均距離，約 1.5 × 10⁸ 公里（OpenStax）。

### 2.4 第三定律的例子

OpenStax 的例子：火星的軌道週期是 1.88 地球年，平方為 3.53。要找到立方等於 3.53 的數，答案是 1.52，所以火星的半長軸約為 1.52 AU。

## 3. 重點發現與分析

### 3.1 各來源一致的地方

- 三個定律的內容：OpenStax Astronomy 2e、OpenStax University Physics 與 NASA 的敘述一致。
- 火星的關鍵角色：三個來源都指出，火星資料促使克卜勒放棄圓形軌道。University Physics 說，火星的資料對圓形軌道的觀點構成最大挑戰。
- 第二定律與速度：三個來源都說明，為了在相同時間掃過相同面積，行星靠近太陽時較快、遠離時較慢。

### 3.2 從描述到解釋：牛頓

- OpenStax Astronomy 2e 強調，克卜勒定律純粹是描述性的，沒有說明是什麼力量讓行星遵循這些規則，這一步留給牛頓。
- 牛頓提出萬有引力：兩個物體之間的引力與質量乘積成正比，與距離平方成反比，F = G M₁ M₂ / R²。OpenStax 說，牛頓用這個力與運動定律，證明允許的軌道正是克卜勒定律描述的軌道。
- University Physics 說明，第二定律其實是角動量守恆的結果，而角動量守恆對只受徑向力的系統都成立。這解釋了為什麼等面積定律不只適用於行星。
- University Physics 也說明，在平方反比引力下，軌道是圓錐曲線：束縛軌道是圓或橢圓；能量為零時是拋物線；能量為正時是雙曲線，後兩者是不封閉的軌道，例如只經過太陽一次的彗星。

### 3.3 牛頓版本的第三定律

OpenStax Astronomy 2e 給出牛頓修正後的形式：a³ = (M₁ + M₂) × P²，其中質量以太陽質量為單位。

- 為什麼克卜勒沒發現質量項：行星質量相對於太陽非常小，所以 M₁ + M₂ 非常接近 1，看起來和克卜勒的公式幾乎一樣。
- 用途：如果能測量兩個互相繞行天體的距離與週期，就能推算它們的質量。例如用行星的距離與週期計算太陽質量，或用木星衛星的運動計算木星質量。
- NASA 也說，牛頓版本的第三定律是今日測量遙遠天體質量的基礎，包括行星的衛星、互繞的恆星、黑洞、系外行星，以及銀河系中的暗物質。

### 3.4 需要注意的細節與來源差異

- 離心率等於 1 的意義：NASA 頁面說離心率介於 0（圓）與 1 之間，並說 1 是「本質上的一條平線，技術上稱為拋物線」。這個說法容易誤導。University Physics 說明，e = 1 對應的是拋物線，而拋物線是不封閉的曲線，不是扁平的橢圓；封閉橢圓的離心率是 0 ≤ e < 1。OpenStax Astronomy 2e 則說離心率最大為 1.0 時橢圓變「平」，也沒有區分拋物線。閱讀時以 University Physics 的分類較完整。
- 第三定律的適用範圍：NASA 說「his third law only applies to objects in our own solar system」，接著說明牛頓推廣了第三定律。比較精確的理解是：克卜勒原本的形式 P² = a³（以年與 AU 為單位）是針對繞太陽的天體；牛頓加入質量項後，才能應用到其他系統。
- 兩個天體互繞：University Physics 指出，更精確地說，兩個天體各自繞共同質心走橢圓軌道。
- 現代精度：NASA 說，在規劃太空船軌跡時，科學家常進一步考慮愛因斯坦的相對論效應，但牛頓定律對許多應用仍足夠精確。

## 4. 與 Dennis 的工作與學習的關聯

- 軌道與衛星：University Physics 提到 Hohmann transfer（霍曼轉移），也就是在兩個圓形軌道之間最有效率的轉移方式，轉移軌道是一個橢圓。這說明克卜勒的橢圓概念也用在太空任務設計。
- 數學基礎：半長軸、離心率、平方與立方關係，都需要基本的代數與幾何。這可以和數學領域的準備一起進行。

## 5. 延伸平台與課程（免費或可免費旁聽）

| 名稱 | 連結 | 存取 | 登入 |
|---|---|---|---|
| OpenStax Astronomy 2e，3.1 The Laws of Planetary Motion 與 3.3 Newton's Universal Law of Gravitation | [3.1](https://openstax.org/books/astronomy-2e/pages/3-1-the-laws-of-planetary-motion)、[3.3](https://openstax.org/books/astronomy-2e/pages/3-3-newtons-universal-law-of-gravitation) | free | 不需要 |
| OpenStax University Physics Volume 1，13.5 Kepler's Laws of Planetary Motion | [OpenStax](https://openstax.org/books/university-physics-volume-1/pages/13-5-keplers-laws-of-planetary-motion) | free | 不需要 |
| NASA Science：Orbits and Kepler's Laws | [NASA](https://science.nasa.gov/solar-system/orbits-and-keplers-laws/) | free | 不需要 |
| MIT OpenCourseWare 8.282J Introduction to Astronomy（Spring 2006） | [MIT OCW](https://ocw.mit.edu/courses/8-282j-introduction-to-astronomy-spring-2006/) | free | 不需要 |
| ESA Learn：Space for Everyone | [ESA Learn](https://learn.esa.int/explore/space-everyone) | free | 參加需 ESA Learn 免費帳號 |

## 6. 學習路徑

1. 讀 NASA 的 Orbits and Kepler's Laws，掌握橢圓與三個定律的圖像。
2. 讀 OpenStax Astronomy 2e 3.1，練習用第三定律計算週期與距離。
3. 讀 OpenStax Astronomy 2e 3.3，理解牛頓如何用引力解釋克卜勒定律，以及如何由軌道推算質量。
4. 讀 OpenStax University Physics 13.5，了解第二定律與角動量守恆的關係，以及圓錐曲線軌道。
5. 往下延伸：MIT 8.282J 的太陽系物理內容。

## 7. 自我測驗

1. 行星橢圓軌道中，太陽位於哪裡？
2. 行星在軌道上哪裡最快、哪裡最慢？為什麼？
3. 某小行星的半長軸為 4 AU，依克卜勒第三定律，它的軌道週期約是多少年？
4. 為什麼克卜勒沒有發現第三定律中的質量項？
5. 克卜勒定律與牛頓引力理論的關係是什麼？

### 答案

1. 位於橢圓的一個焦點，另一個焦點是空的。
2. 在近日點最快，在遠日點最慢。因為第二定律要求相同時間掃過相同面積，靠近太陽時連線較短，所以必須移動較快。
3. P² = a³ = 64，所以 P = 8 年。
4. 行星質量相對於太陽非常小，M₁ + M₂ 非常接近 1 個太陽質量，所以看起來和克卜勒的公式幾乎一樣。
5. 克卜勒定律是對行星運動的幾何描述；牛頓用萬有引力與運動定律，說明並推導出這些軌道規則，並加入質量項。

## 8. 來源清單

| 來源 | 連結 | 類型 |
|---|---|---|
| OpenStax, Astronomy 2e, 3.1 The Laws of Planetary Motion | [OpenStax](https://openstax.org/books/astronomy-2e/pages/3-1-the-laws-of-planetary-motion) | 開放教科書 |
| OpenStax, Astronomy 2e, 3.3 Newton's Universal Law of Gravitation | [OpenStax](https://openstax.org/books/astronomy-2e/pages/3-3-newtons-universal-law-of-gravitation) | 開放教科書 |
| OpenStax, University Physics Volume 1, 13.5 Kepler's Laws of Planetary Motion | [OpenStax](https://openstax.org/books/university-physics-volume-1/pages/13-5-keplers-laws-of-planetary-motion) | 開放教科書 |
| NASA Science, Orbits and Kepler's Laws | [NASA](https://science.nasa.gov/solar-system/orbits-and-keplers-laws/) | 官方機構說明 |

以上來源都在 2027-01-01 實際開啟並閱讀。克卜勒的原始著作沒有直接閱讀，1609 年與 1619 年的出版資訊來自上述二手來源。
