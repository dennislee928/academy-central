# 語言學：Phonemes and Allophones（音位與同位音）（試跑）

- 日期：2027-01-01（每日研讀批次試跑，Batch C）
- 領域：linguistics（Tier 1 後段，輪替順序 12）
- 主題 slug：phonemes-allophones

## 1. 主題與為什麼重要

語言學（linguistics）是對人類語言的科學研究。其中音韻學（phonology）關心的不是聲音「怎麼發出、聽起來如何」（那是語音學 phonetics 的範圍），而是聲音在某個語言的系統裡「如何被組織」：哪些聲音差異會改變意思，哪些不會。

音位（phoneme）與同位音（allophone）正是這個區分的核心工具。Catherine Anderson 的開放教科書把音位描述為心智中的一個「類別」：同一個類別裡可以容納一些語音上的差異，只要這些差異不改變意思，心智語法就把它們當成同一個聲音。Essentials of Linguistics 第二版則說，音位是抽象的概念，無法直接在語言訊號中測量，語言學家必須觀察各個語音出現的位置模式，才能判斷它們是否屬於同一個音位。

這個主題重要，是因為它說明了一個普遍現象：人聽到的物理訊號是連續而多變的，但語言使用者會把這些變化歸入有限的類別。理解這個分類機制，是之後學習音韻規則、語音辨識、語言學習與口音的基礎。

## 2. 核心概念

### 2.1 直覺

想像你在聽一個人說 please。他可以把中間的 l 發成普通的濁音 [l]，也可以因為前面的 p 而把它發成清音 [l̥]。兩種發音聽起來略有不同，但意思完全一樣，多數母語者甚至不會注意到差別。相反地，fan 和 van 開頭的 [f] 和 [v] 只差在聲帶是否振動，卻變成兩個不同的詞。

所以同樣是「聲音不同」，有時有意義，有時沒有意義。音位就是「有意義的差異」所區分出來的單位；同位音則是同一個音位在不同情況下的不同實現。

### 2.2 名詞解釋

| 名詞 | 意思 |
|---|---|
| phonetics（語音學） | 研究語音如何產生、傳遞與被聽到 |
| phonology（音韻學） | 研究聲音在某個語言的心智語法中如何組織 |
| phone（語音） | 實際發出的一個語音，書寫時放在方括號 [ ] 內 |
| phoneme（音位） | 一個語言中能區別意義的聲音類別，書寫時放在斜線 / / 內 |
| allophone（同位音） | 同一個音位的不同實現，彼此不造成意義差別 |
| contrast（對立） | 兩個聲音的差異在某語言中會造成意義差異 |
| minimal pair（最小對立組） | 只有一個位置的聲音不同、其餘完全相同的兩個詞 |
| distribution（分布） | 某個聲音能出現的所有環境 |
| contrastive distribution（對立分布） | 兩個聲音能出現在相同環境，且替換後意義改變 |
| complementary distribution（互補分布） | 一個聲音只出現在環境 A，另一個只出現在環境 B，兩者從不重疊 |
| free variation（自由變異） | 兩個聲音可以在同一位置互換而不改變意義 |
| aspiration（送氣） | 塞音之後的一股氣流，IPA 以上標 ʰ 表示 |
| phonotactics（音位配列） | 某個語言對聲音組合的限制 |

### 2.3 用最小對立組判斷音位

Anderson 的教科書說明判斷方法：找兩個詞，它們在其他所有音段上都相同，只有要比較的兩個聲音不同。如果這個最小差異造成意義差異，就能推論這兩個聲音在該語言中是不同的音位。書中舉的例子包括 fan 與 van、vine 與 fine、have 與 half、serve 與 surf。它特別提醒，最小差異是指 IPA 轉寫上的差異，不是拼寫上的差異。

Bucknell 大學 Linguistics 105 的講義用同樣的邏輯：能區別兩個詞、而其他聲音都相同的最小聲音，就是音位；這些聲音處於對立分布。

Macquarie 大學 Robert Mannell 的教材補充，如果找不到真正的最小對立組，可以用「類似環境中的對立」（contrast in analogous environment）：兩個詞在其他地方也有差異，但那些差異離要比較的聲音夠遠，不太可能影響它。例如英語 [ʃ] 與 [ʒ] 常用 pressure 與 treasure 來支持。

### 2.4 互補分布與自由變異

如果兩個聲音沒有最小對立組，就要看它們的分布：

- 互補分布：Anderson 以英語 /l/ 為例。在 plow、clap、clear、play 中，/l/ 跟在 [p] 或 [k] 之後會變成清音 [l̥]；在 blue、gleam、leaf、fall、silly 等其他環境則是普通的濁音 [l]。兩者出現的環境不重疊，所以是同一個音位的同位音。
- 自由變異：Bucknell 講義指出，英語詞尾的塞音可以送氣也可以不送氣，意義不變，例如 [stip] 與帶送氣的詞尾形式。

Essentials of Linguistics 第二版用 atom 與 atomic 說明：多數北美英語中，atom 中間的 t 發成齒齦閃音 [ɾ]，atomic 中對應的音則是送氣的 [tʰ]。兩者物理上不同，但因為 atom 與 atomic 明顯相關，把它們看成同一個音位 /t/ 的同位音比較方便。書中進一步指出，差別與重音有關：[ɾ] 後面是非重音節，[tʰ] 後面是重音節，並用 metal 與 metallic、battle 與 battalion 等例子檢驗。

### 2.5 同一個差異，在不同語言中地位不同

Bucknell 講義比較英語與高棉語（Khmer）的送氣：英語中送氣與不送氣的 [p] 是同一個音位 /p/ 的同位音；高棉語中 [paa]（父親）與送氣的 [pʰaa]（絲布）構成最小對立組，所以 /p/ 與 /pʰ/ 是不同音位。Anderson 也舉出類似的跨語言差異：英語中把 free 的母音拉長不改變意思，但義大利語 fato（命運）與 fatto（事實）的差別正是子音長短，長短在義大利語中是有意義的對立。

### 2.6 補充：音位配列

Essentials of Linguistics 第二版 4.2 節說明，每個語言都有自己的音位配列限制。英語不允許 [tl] 與 [dl] 出現在音節開頭，但 Ngizim 與希伯來語可以。這說明「哪些組合合法」也是語言系統的一部分，而不只是發音難易的問題。

## 3. 重點發現與分析

### 3.1 各來源一致的地方

- 音位是抽象類別，同位音是它的具體實現。Anderson、Essentials of Linguistics 第二版、Mannell 都這樣描述。
- 判斷流程一致：先找最小對立組；找不到時，再看分布是互補還是自由變異。Bucknell 講義把這個流程整理成判斷步驟。
- 記法一致：語音用方括號，音位用斜線。
- 音位歸屬因語言而異：同一個語音差異，在一個語言中可能區別意義，在另一個語言中可能只是同位音。

### 3.2 需要注意的差異與細節

- 互補分布不夠。Mannell 指出，同位音通常還必須在語音上相似。英語 /h/ 與 /ŋ/ 處於互補分布：[h] 只出現在音節開頭，[ŋ] 只出現在音節結尾，但兩者在發音部位、發音方式與清濁上都差很多，沒有人把它們當成同一個音位的同位音。Bucknell 講義與 Anderson 的入門說明主要強調分布，沒有在我讀到的段落中討論相似性條件。
- 相似性沒有普遍標準。Mannell 引用 Hockett（1942）的說法，同一個音位的成員共享一個或多個特徵，但相似性的判斷因語言而異。他也指出相似性本身是抽象概念，沒有明顯一致的聲學或發音標準。
- 相似也可能是不同音位。Mannell 舉例，英語詞尾未除阻的清塞音與濁塞音在物理上可能幾乎相同，差別主要在前面母音的長度，但母語者仍把它們歸為不同音位。
- 分析不是唯一的。Essentials of Linguistics 第二版提醒，音位是抽象的理論構念，不同語言學家依理論框架與起始假設，可能對同一語言得出不同分析。

### 3.3 限制與容易出錯的地方

- 不能只看拼寫。Anderson 提醒最小差異要看 IPA 轉寫。
- 不能把一個語言的音位系統套到另一個語言。送氣在英語是同位音差異，在高棉語是音位對立。
- 方言差異會影響判斷。Mannell 列出英語 /r/ 的多種實現，包括蘇格蘭的閃音與 Tyneside 的小舌擦音，顯示同位音也可能隨方言不同。
- 手語也有音韻。Essentials of Linguistics 第二版用美國手語 FOOD 與 BED 合成 HOME 的例子說明，手語音韻的基本單位與模式和口語不同，因此跨模態的普遍原則必須相當抽象。今天沒有深入手語音韻。

## 4. 與 Dennis 的工作與學習的關聯

- 語音與語言技術：音位與同位音的區分，是理解語音辨識與語音合成為何需要處理「同一個音在不同環境下發音不同」的基礎。今天讀的來源沒有討論語音技術本身，這部分留待之後（未驗證）。
- 規則系統的思路：MIT 24.900 第 8 講用英語複數示範音韻規則。複數詞尾在 dogs 中是 [z]，在 cats 中是 [s]，在 brushes 中是 [əz]，講義比較「底層是 s」與「底層是 z」兩種假設，並寫出規則。這種「底層形式加上依環境改變的規則」的思路，和工程上把規格與依條件套用的轉換規則分開的做法有相似之處，但這是類比，不是語言學來源的主張。
- 學習新語言：Anderson 的書把音韻學定義為研究哪些語音差異有意義、哪些可預測、哪些可能、哪些不可能。對學習外語時分辨口音差異有幫助。

## 5. 延伸平台與課程（免費或可免費旁聽）

| 名稱 | 連結 | 存取 | 登入 |
|---|---|---|---|
| MIT 24.900 Introduction to Linguistics（Norvin Richards），第 8 到 10 講為音韻學 | [MIT OCW](https://ocw.mit.edu/courses/24-900-introduction-to-linguistics-spring-2022/) | free | 不需要 |
| MIT 24.901 Introduction to Phonology（Donca Steriade） | [MIT OCW](https://ocw.mit.edu/courses/24-901-introduction-to-phonology-spring-2026/) | free | 不需要 |
| Essentials of Linguistics, 2nd edition | [eCampusOntario Pressbooks](https://ecampusontario.pressbooks.pub/essentialsoflinguistics2/) | free | 不需要 |
| Describing language（OpenLearn） | [OpenLearn](https://www.open.edu/openlearn/languages/describing-language/content-section-overview) | free | 閱讀不需要；進度與徽章需註冊 |

## 6. 學習路徑

1. 先補語音學基礎：IPA 符號、發音部位與發音方式。可用 Essentials of Linguistics 第 2、3 章，或 MIT 24.900 第 5 到 7 講。
2. 讀音位與對立：Essentials of Linguistics 第一版 4.1，以及第二版 4.1。
3. 讀同位音與分布：第一版 4.2，搭配 Bucknell 講義的判斷步驟。
4. 處理邊界案例：Mannell 的語音相似性、類似環境對立、音韻模式。
5. 進入規則：MIT 24.900 第 8 講英語複數、Yawelmani 與日語重音，第 9 講介紹以制約取代規則的觀點。
6. 進階：MIT 24.901 Introduction to Phonology，比較規則式與制約式的音韻理論。

## 7. 自我測驗

1. fan 與 van 為什麼能證明 /f/ 與 /v/ 是英語中不同的音位？
2. 英語中清音 [l̥] 與濁音 [l] 是不同音位還是同位音？為什麼？
3. 送氣在英語與高棉語中的地位有什麼不同？
4. 兩個聲音處於互補分布，是否就一定是同一個音位的同位音？
5. 為什麼判斷最小對立組要看 IPA 轉寫而不是拼寫？

### 答案

1. 兩者只有第一個音不同，其餘相同，而意義不同，所以 [f] 與 [v] 的差異在英語中是對立的。
2. 同位音。清音 [l̥] 出現在 plow、clap 等跟在清塞音之後的位置，濁音 [l] 出現在其他位置，兩者互補分布且不改變意義。
3. 英語中送氣與不送氣是同一個音位的同位音；高棉語中兩者構成最小對立組，是不同音位。
4. 不一定。還要考慮語音相似性，例如英語 [h] 與 [ŋ] 互補分布，但差異太大，被視為不同音位。
5. 因為拼寫不一定反映實際發音，最小差異是指發音上只有一個音段不同。

## 8. 來源清單

| 來源 | 連結 | 類型 |
|---|---|---|
| Essentials of Linguistics, 2nd edition（Anderson 等），4.1 Phonemes and allophones | [Pressbooks](https://ecampusontario.pressbooks.pub/essentialsoflinguistics2/chapter/4-1-phonemes-and-allophones/) | 開放教科書 |
| Essentials of Linguistics, 2nd edition，4.2 Phonotactics and natural classes | [Pressbooks](https://ecampusontario.pressbooks.pub/essentialsoflinguistics2/chapter/4-2-phonotactics-and-natural-classes/) | 開放教科書 |
| Essentials of Linguistics（Catherine Anderson，第一版），4.1 Phonemes and Contrast、4.2 Allophones and Predictable Variation | [PDF](https://openlibrary-repo.ecampusontario.ca/xmlui/bitstream/handle/123456789/497/Essentials-of-Linguistics-1539375869.pdf?sequence=1&isAllowed=y) | 開放教科書 |
| Linguistics 105 Lecture No. 6: Phonemes and Allophones（Bucknell University） | [講義](https://www.departments.bucknell.edu/linguistics/lectures/05lect06.html) | 大學課程講義 |
| Robert Mannell, Phoneme and allophone（Macquarie University, 2008） | [Macquarie](https://www.mq.edu.au/faculty-of-medicine-health-and-human-sciences/departments-and-schools/department-of-linguistics/our-research/phonetics-and-phonology/speech/phonetics-and-phonology/phoneme-and-allophone) | 大學課程教材 |
| MIT OpenCourseWare 24.900 Introduction to Linguistics, Lecture 8: Phonology（Norvin Richards）講義 | [PDF](https://ocw.mit.edu/courses/24-900-introduction-to-linguistics-spring-2022/mit24_900s22_lec8.pdf) | 大學課程講義（一手教材） |

以上來源都在 2027-01-01 實際開啟並閱讀。University of Arizona 的 Linguistics: A Modular Introduction 兩個章節（Phonemes and The Minimal Pair Test、Allophones）多次取得失敗（504），因此不列為研讀來源。MIT 24.900 第 9、10 講的 PDF 文字抽取出現亂碼，只確認了第 9 講涉及以制約取代有序規則的內容，沒有引用細節。
