# 【試跑】歷史：Origins of the Internet, from Packet Switching to NSFNET（網際網路的起源：從封包交換到 NSFNET）

- 日期：2027-01-01（每日研讀試跑，批次 B）
- 領域：history（Tier 1，輪替順序 10）
- 主題 slug：origins-of-the-internet

## 1. 主題與為什麼重要

網際網路（Internet）不是某一天被某個人發明出來的，而是一連串研究、設計選擇、政策決定與社群合作的結果。Internet Society 刊載的〈A Brief History of the Internet〉由多位參與網際網路發展的人共同撰寫，他們把這段歷史分成四個面向：技術演進、營運與管理、社群，以及商業化。

這個主題屬於科技史，適合 Dennis：它解釋了今天雲端、網路與資安工作所依賴的基礎建設是怎麼形成的，也能看到「設計原則」如何影響一個系統幾十年後的樣貌。

今天聚焦在 1960 年代到 1995 年 NSFNET 骨幹停止運作這一段。

## 2. 核心概念

### 2.1 名詞解釋

| 名詞 | 意思 |
|---|---|
| circuit switching（電路交換） | 傳統電話系統的方式，通訊期間建立一條專用線路 |
| packet switching（封包交換） | 把資料切成小單位（封包）傳送，各自經由網路傳遞 |
| ARPANET | 美國國防部高等研究計畫署（ARPA，後稱 DARPA）資助建立的封包交換網路 |
| IMP（Interface Message Processor） | ARPANET 中負責轉送封包的交換設備 |
| NCP（Network Control Protocol） | ARPANET 早期的主機對主機協定 |
| TCP/IP | 網際網路的核心協定；TCP 負責傳輸，IP 負責跨網路的傳遞 |
| open architecture networking（開放架構網路） | 各個網路可以各自設計，透過共同的網際層互相連接的設計理念 |
| gateway / router（閘道器／路由器） | 連接不同網路並轉送封包的設備 |
| best effort（盡力而為） | 網路不保證送達，遺失的封包由來源端重送 |
| RFC（Request for Comments） | 網際網路工程社群用來分享想法與發布規格的文件系列 |
| NSFNET | 美國國家科學基金會（NSF）建立的網路，後來成為網際網路的重要骨幹 |
| end-to-end argument（端對端原則） | 某些功能最好由通訊兩端的系統實作，而不是放在網路內部 |

### 2.2 時間線

以下依 Internet Society 的〈A Brief History of the Internet〉整理。

| 時間 | 事件 |
|---|---|
| 1961 年 7 月 | Leonard Kleinrock 在 MIT 發表第一篇封包交換理論論文 |
| 1962 年 8 月 | J.C.R. Licklider 寫了一系列備忘錄，討論「Galactic Network」概念 |
| 1964 年 | RAND 的 Paul Baran 等人撰寫用於軍事安全語音的封包交換網路論文 |
| 1965 年 | Roberts 與 Thomas Merrill 用低速撥接電話線連接麻州的 TX-2 與加州的 Q-32，形成第一個（雖然很小的）廣域電腦網路 |
| 1967 年 | Roberts 發表 ARPANET 計畫；同一場會議上有英國 NPL 的 Donald Davies 與 Roger Scantlebury 的封包網路論文 |
| 1968 年 12 月 | BBN 由 Frank Heart 帶領的團隊取得 IMP 開發合約 |
| 1969 年 4 月 7 日 | Steve Crocker 寫下 RFC 1〈Host Software〉 |
| 1969 年 9 月 | BBN 在 UCLA 安裝第一台 IMP，第一台主機連上網路 |
| 1972 年 10 月 | Kahn 在 ICCC 會議上公開展示 ARPANET；同年電子郵件成為早期的熱門應用 |
| 1973 年 | Kahn 與 Cerf 合作發展網際網路概念；9 月在 INWG 會議上分發第一版書面成果 |
| 1983 年 1 月 1 日 | ARPANET 從 NCP 轉換到 TCP/IP，採「flag day」方式同時轉換 |
| 1985 年 | NSF 決定 NSFNET 計畫必須使用 TCP/IP |
| 1990 年 | ARPANET 正式除役 |
| 1995 年 4 月 | NSFNET 骨幹停止獲得 NSF 經費，網際網路骨幹完成私有化 |

### 2.3 封包交換的平行發展

〈A Brief History of the Internet〉指出，MIT（1961 至 1967）、RAND（1962 至 1965）與 NPL（1964 至 1967）的研究是平行進行的，彼此不知道對方的工作。「packet」這個詞來自 NPL 的工作。這是科技史上常見的現象：重要概念可能在不同地方同時出現。

### 2.4 從 ARPANET 到 Internet：開放架構

原文強調，ARPANET 後來發展成 Internet，關鍵的技術理念是 open architecture networking：

- 個別網路可以各自設計與開發，各自有自己的介面。
- 對可納入的網路類型或地理範圍，原則上沒有限制。

Kahn 早期思考中的四條基本原則：

1. 每個網路都應能獨立運作，連上網際網路時不需要改變網路內部。
2. 通訊採 best effort。封包沒有到達目的地時，由來源端重送。
3. 用黑盒子連接各個網路，後來稱為閘道器與路由器。閘道器不保留經過它的個別封包流資訊，以保持簡單。
4. 在營運層級沒有全域控制。

原文也提到，最初的模型預期只有少數像 ARPANET 這樣的國家級網路，因此採用 32 位元 IP 位址，前 8 位元表示網路，其餘 24 位元表示主機。這個「256 個網路就夠用」的假設後來顯然不足。

### 2.5 RFC 的開放文化

原文指出，網際網路快速成長的關鍵之一，是基礎文件的免費與開放取得，特別是協定規格。1969 年，當時在 UCLA 的 S. Crocker 建立了 RFC 系列，作為非正式、快速分享想法的方式。最初 RFC 印在紙上郵寄，後來透過 FTP 以線上檔案取得。

RFC 1 的引言本身就體現這種精神：Crocker 寫道，這裡提出的是一些暫時達成的協議和遇到的開放問題，內容很少是確定的，期待各方回應。

## 3. 重點發現與分析

### 3.1 設計原則延續到後來的架構文件

1996 年的 RFC 1958〈Architectural Principles of the Internet〉回顧了網際網路的架構原則，可以看到早期設計理念的延續：

- 目標是連通性（connectivity），工具是 Internet Protocol，智慧放在端點而不是藏在網路裡。
- 沒有人擁有網際網路，沒有中央控制，也沒有人能把它關掉。它的演進依靠對技術提案的粗略共識（rough consensus）與可運作的程式碼（running code）。
- 異質性不可避免，必須在設計上支援。
- 所有設計都必須能擴展到大量節點。

這和第 2.4 節的四條原則互相呼應：網路各自獨立、閘道器保持簡單、沒有全域控制。

### 3.2 「持續變化」本身是原則

RFC 1958 開頭說，在資訊科技產業中技術變化是持續的；幾年前看似不可動搖的原則，今天可能已被淘汰。因此「持續變化的原則」也許是唯一應該無限期保留的網際網路原則。它用城市比喻：網際網路的發展像是不斷更新城市中的街道與建築，而不是把整座城市夷平重建。

### 3.3 政策決定的作用

原文指出，聯邦機構的政策決定塑造了今天的網際網路：

- NSF 在 1985 年決定 NSFNET 必須使用 TCP/IP。
- 聯邦機構分攤共同基礎建設的成本，並共同支持跨機構流量的互連點。
- NSF 鼓勵區域網路尋找商業客戶，但在 NSFNET 骨幹上執行 Acceptable Use Policy，禁止用於「不支援研究與教育」的用途。原文認為，這在地方與區域層級鼓勵商業流量、卻不讓它使用國家級骨幹，刺激了民間長途網路的出現與成長。
- 1995 年 4 月，NSFNET 骨幹停止獲得經費，回收的經費用於讓區域網路向民間長途網路購買連線。

這說明技術史不只是技術的歷史，政策和制度同樣重要。

### 3.4 設計原則在協定規格中的體現

1981 年的 RFC 791〈Internet Protocol〉是 IP 的協定規格，可以看到早期設計理念如何寫進規格：

- IP 的範圍限定在提供把一組位元（網際網路資料包）從來源送到目的地所需的功能，跨越互相連接的網路系統。規格明寫，IP 沒有提供端對端的資料可靠性、流量控制、排序等常見於主機對主機協定的機制。這和〈A Brief History of the Internet〉描述的 best effort 原則一致：可靠性交給端點處理。
- RFC 791 提出後來常被稱為穩健性原則（robustness principle）的說法：協定的實作必須穩健，每個實作都必須預期會和不同人寫的其他實作互通；一般而言，實作在傳送時要保守，在接收時要寬容。

### 3.5 限制與需要注意的地方

- 〈A Brief History of the Internet〉由參與者自己撰寫，原文也說這是簡短、必然粗略且不完整的歷史。參與者的回憶可能有特定觀點，今天沒有和其他歷史學者的著作交叉比對（未驗證）。
- 原文提到 Kleinrock、Baran、Davies 等人的貢獻，但今天沒有深入比較各方對「誰先提出」的不同說法。
- 今天沒有讀 World Wide Web 的歷史。OpenLearn 的 The Internet at 40 專輯簡介提醒，網際網路和 World Wide Web 是不同的東西，這是常見的混淆。

## 4. 與 Dennis 的工作與學習的關聯

- 雲端與分散式系統：best effort、路由器不保存個別流量狀態、端對端原則，都是今天網路與雲端架構的基礎概念。
- 資安：RFC 1958 提到端對端安全（end-to-end security）是端對端原則的一個具體情況。早期設計以連通性為目標，安全性後來才成為重要議題；RFC 1958 把商業網際網路對服務品質與安全保證的需求列為推動改變的因素之一。
- 標準與開放文件：RFC 的開放文化，和今天開源軟體、開放標準的做法有延續關係。

## 5. 延伸平台與課程（免費或可免費旁聽）

| 名稱 | 連結 | 存取 | 登入 |
|---|---|---|---|
| Internet Society：A Brief History of the Internet | [Internet Society](https://www.internetsociety.org/internet/history-internet/brief-history-internet/) | free | 不需要 |
| OpenLearn：The Internet at 40（John Naughton 等） | [OpenLearn](https://www.open.edu/openlearn/course/view.php?id=15701) | free | 不需要 |
| MIT OCW STS.035 The History of Computing | [MIT OCW](https://ocw.mit.edu/courses/sts-035-the-history-of-computing-spring-2004/) | free | 不需要 |
| MIT OCW STS.003 The Rise of Modern Science | [MIT OCW](https://ocw.mit.edu/courses/sts-003-the-rise-of-modern-science-fall-2010/) | free | 不需要 |

## 6. 學習路徑

1. 讀 Internet Society 的〈A Brief History of the Internet〉，建立時間線。
2. 讀 RFC 1 的引言，感受早期 RFC 的語氣與協作方式。
3. 讀 RFC 1958，理解後來整理出的架構原則。
4. 聽 OpenLearn 的 The Internet at 40，包含 Vint Cerf、Donald Davies、Ray Tomlinson 等人的訪談。
5. 往下延伸：World Wide Web 的出現、商業化與治理。
6. 擴展到更廣的科技史與科學史，例如 MIT OCW STS.035 與 STS.003。

## 7. 自我測驗

1. 封包交換和電路交換有什麼不同？
2. 為什麼說封包交換是平行發展出來的？
3. Kahn 早期思考中的四條基本原則是什麼？
4. 1983 年 1 月 1 日發生了什麼事？
5. RFC 1958 為什麼說「持續變化」本身是一項原則？

### 答案

1. 電路交換在通訊期間建立專用線路；封包交換把資料切成小單位傳送。原文提到，1965 年的實驗讓研究者認識到電路交換的電話系統不適合電腦之間的通訊。
2. 因為 MIT、RAND 與 NPL 的研究在 1960 年代平行進行，彼此不知道對方的工作。
3. 每個網路獨立運作、不需內部改變即可連線；通訊採 best effort；用閘道器連接網路且閘道器不保留個別流量狀態；營運層級沒有全域控制。
4. ARPANET 從 NCP 轉換到 TCP/IP，採所有主機同時轉換的 flag day 方式。
5. 因為技術變化持續發生，過去看似不可動搖的原則可能被淘汰，所以持續變化也許是唯一應無限期保留的原則。

## 8. 來源清單

| 來源 | 連結 | 類型 |
|---|---|---|
| Leiner, Cerf, Clark, Kahn, Kleinrock, Lynch, Postel, Roberts, Wolff, A Brief History of the Internet（Internet Society） | [Internet Society](https://www.internetsociety.org/internet/history-internet/brief-history-internet/) | 參與者撰寫的歷史文章 |
| RFC 1, Host Software（Steve Crocker, 1969） | [RFC Editor](https://www.rfc-editor.org/rfc/rfc1.html) | 一手文件 |
| RFC 1958, Architectural Principles of the Internet（B. Carpenter 編, 1996） | [RFC Editor](https://www.rfc-editor.org/rfc/rfc1958.html) | 一手文件（架構文件） |
| OpenLearn, The Internet at 40（專輯頁與曲目列表） | [OpenLearn](https://www.open.edu/openlearn/course/view.php?id=15701) | 大學開放課程音訊專輯 |
| RFC 791, Internet Protocol（DARPA Internet Program Protocol Specification, 1981） | [RFC Editor](https://www.rfc-editor.org/rfc/rfc791.html) | 一手文件（協定規格） |

以上來源都在 2027-01-01 實際開啟並閱讀。OpenLearn 專輯只讀了專輯頁與曲目說明，沒有聽音訊內容，因此只用來確認網際網路與 World Wide Web 的區別，以及作為延伸教材，不計入主要研讀來源。Computer History Museum 的 Internet History 時間線頁面也有打開，但只讀到簡介，沒有讀到時間線內容，因此不列入。
