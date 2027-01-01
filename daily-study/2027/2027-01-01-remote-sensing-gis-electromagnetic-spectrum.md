# 遙測與 GIS 理論：Electromagnetic Spectrum and Remote Sensing Principles（電磁波譜與遙測原理）（試跑）

- 日期：2027-01-01（每日研讀試跑，Batch A）
- 領域：remote-sensing-gis（Tier 1 後段，輪替順序 6）
- 主題 slug：electromagnetic-spectrum

## 1. 主題與為什麼重要

遙測（remote sensing）是在不接觸目標的情況下，從遠處取得資訊的技術。USGS 定義為：透過在遠處（通常是衛星或飛機）測量反射與發射的輻射，來偵測與監測一個地區的物理特性。NASA Earthdata 說，遙測是「從遠處獲取資訊」，NASA 透過衛星、太空船與飛機上的遙測儀器，偵測並記錄反射或發射的能量。

這些能量是電磁輻射（electromagnetic radiation）。要理解遙測資料，NASA Earthdata 說「必須了解電磁波譜」。不同波長的輻射與地表、大氣的交互作用不同，因此不同波段能透露不同的資訊，例如地表覆蓋、溫度或水氣。

這個主題是遙測與 GIS 的起點。之後的影像分類、植被指數、雷達與光達，都建立在「不同波長的輻射如何與物質交互作用」之上。

## 2. 核心概念

### 2.1 直覺

人眼只能看到電磁波譜中很小的一段，也就是可見光。衛星上的感測器像是能「看到」更多波段的眼睛：有些波段能看出植物的健康狀況，有些能看出地表溫度，有些甚至能穿透雲層。

### 2.2 名詞解釋

| 名詞 | 意思 |
|---|---|
| electromagnetic radiation（電磁輻射） | 由帶電粒子振動產生、以波的形式傳播的能量 |
| wavelength（波長） | 波峰到波峰的距離；波長越短，頻率越高 |
| electromagnetic spectrum（電磁波譜） | 依波長排列的電磁輻射，從無線電波、微波、紅外線、可見光到紫外線、X 射線、伽瑪射線 |
| reflected radiation（反射輻射） | 被表面反射的輻射，例如地表反射的陽光 |
| emitted radiation（發射輻射） | 物體因自身溫度而發出的輻射 |
| albedo（反照率） | 表面反射而非吸收光的程度 |
| spectral band（波段） | 感測器記錄的一段波長範圍 |
| spectral signature（光譜特徵） | 物體在不同波長反射、吸收或穿透能量的獨特模式 |
| passive sensor（被動感測器） | 只接收自然環境發射或反射的能量 |
| active sensor（主動感測器） | 自己發出能量脈衝，再接收返回的訊號 |
| radar（雷達） | 發出微波脈衝並測量回波的主動感測器 |
| lidar（光達） | 發出雷射脈衝並測量反射光的主動感測器 |

### 2.3 電磁波譜

NASA Earthdata 說明：

- 電磁能量以波的形式穿過大氣與太空，波長越短，頻率越高。
- 無線電波、微波、紅外線波長較長；紫外線、X 射線、伽瑪射線波長短很多；可見光位於中間，是人眼唯一能偵測的部分。
- 某些波長會被水氣、二氧化碳等大氣成分吸收或反射，某些波長則能不受阻礙地穿過大氣。微波能穿透雲層，許多氣象與通訊平台利用這個特性。

### 2.4 反射、吸收與發射

- 太空平台觀測到的能量主要來自太陽。反射多少取決於表面的粗糙度與反照率。NASA Earthdata 舉例：雪的反照率很高，可反射高達 90% 的入射太陽輻射；海洋只反射約 6%，其餘被吸收。
- 能量被吸收後，常以較長的波長再發射。例如海洋吸收的能量會以紅外線再發射。
- 地球上所有物體都會反射、吸收或穿透能量，比例隨波長而異。NASA Earthdata 說，就像指紋一樣，地球上每樣東西都有獨特的光譜特徵，可用來辨識地表特徵與岩石、礦物種類。

JAXA 從波長角度補充：

- 可見光與近紅外線主要來自太陽輻射，地表反射強的波長會隨地表狀態（植物、土壤、水等）而改變，可用來取得地表覆蓋資訊。
- 熱紅外線與微波主要是地球本身發出的輻射。測量這些輻射可以知道地表溫度與大氣水氣量，而且不需要陽光，因此日夜都能取得，常用於天氣預報。

### 2.5 被動與主動感測器

| 類型 | 能量來源 | 常見波段 | 特點 |
|---|---|---|---|
| 被動感測器 | 自然環境發射或反射的能量 | 可見光、紅外線、熱紅外線、微波 | 多數無法穿透濃雲（NASA Earthdata） |
| 主動感測器 | 感測器自己發出的脈衝 | 多數在微波波段 | 大多能在各種大氣條件下穿透大氣（NASA Earthdata） |

NASA Earthdata 列出的主動儀器包括雷達、合成孔徑雷達（SAR）、光達、雷射高度計與散射計。雷達發出一系列微波脈衝，測量反射回來的時間與強度；脈衝往返的時間決定到目標的距離。光達用雷射脈衝，並利用光速計算距離。

## 3. 重點發現與分析

### 3.1 各來源一致的地方

- 定義一致：NASA、USGS、JAXA 都把遙測定義為在遠處測量反射或發射的輻射來取得資訊。USGS 另外舉例，船上的聲納也能在不潛到海底的情況下製作海底影像，說明遙測不一定只靠電磁波。
- 被動與主動的區分一致：NASA Earthdata 與 JAXA 都把只接收能量的感測器稱為被動，把發出並接收能量的感測器稱為主動。ESA 的 Earth Observation 新手指南也以被動或主動，以及觀測所用的波段來分類地球觀測影像。
- 波段與用途一致：JAXA 與 ESA 指南都指出，可見光影像依賴反射的陽光，因此只能在白天取得；紅外線由地球持續發出，夜間也能取得。

### 3.2 波段的實際例子：Landsat

USGS 說明 Landsat 系列衛星的感測器在電磁波譜的不同波長收集資料：

- Landsat 1 到 5 的 Multispectral Scanner（MSS）收集四個波段。
- Landsat 4 與 5 的 Thematic Mapper（TM）增加了熱紅外線與短波紅外線波段。
- Landsat 7 的 ETM+ 增加了全色態（panchromatic）波段。
- Landsat 8 與 9 搭載 Operational Land Imager（OLI）與 Thermal Infrared Sensor（TIRS）。
- 規劃於 2031 年發射的 Landsat 10，將在可見光、近紅外線、短波紅外線與熱紅外線收集 26 個波段。

ESA 指南說明全色態與多光譜的差別：全色態影像測量較寬波段的光強度，能收集較多能量，因此解析度較高；多光譜影像在數個窄波段測量，通常空間解析度較低。這顯示波段寬度與空間解析度之間有取捨。

### 3.3 從輻射到資訊：輻射傳輸

JAXA 指出，衛星觀測到的是經過地表與大氣多次吸收、散射與輻射後離開太空的輻射強度。要把這些強度轉換成地表覆蓋、水氣等物理量，需要輻射傳輸（radiative transfer）計算，並建立考慮這些複雜過程的演算法。這說明遙測資料不是「直接拍到的答案」，而是需要校正與反演的觀測。

### 3.4 限制

- 雲：NASA Earthdata 說，多數被動感測器無法穿透濃雲，因此在經常有濃雲的地區觀測受限；主動微波感測器大多能在各種大氣條件下穿透大氣。
- 大氣影響：NASA Earthdata 說，水氣與二氧化碳會吸收或反射某些波長。
- 解析度：NASA Earthdata 指出，遙測資料有四種解析度需要考慮：輻射、空間、光譜與時間解析度。光譜解析度決定能區分多少不同物質（NASA Earthdata 電磁波譜頁）。
- 處理需求：NASA Earthdata 說，衛星取得的遙測資料需要經過處理，才能供大多數研究者使用。

## 4. 與 Dennis 的工作與學習的關聯

- GeoAI 準備：GeoContext Live 處理的是位置資料；遙測則提供地表的影像與物理量。理解波段與光譜特徵，是之後學習遙測影像分析與 GeoAI 的基礎。
- 資料處理：遙測資料需要處理、校正與反演，這和資料工程中的資料清理與轉換流程有相似之處。NASA Earthdata 也提到資料處理層級的概念，細節留待之後閱讀。

## 5. 延伸平台與課程（免費或可免費旁聽）

| 名稱 | 連結 | 存取 | 登入 |
|---|---|---|---|
| NASA Earthdata：Earth Observation Data Basics | [NASA Earthdata](https://www.earthdata.nasa.gov/learn/earth-observation-data-basics) | free | 不需要 |
| NASA ARSET：Fundamentals of Remote Sensing（2 小時自學） | [NASA Earthdata](https://www.earthdata.nasa.gov/learn/trainings/fundamentals-remote-sensing) | free | 需 ARSET 學習平台免費帳號 |
| JAXA：Remote sensing and radiative transfer | [JAXA](https://earth.jaxa.jp/en/eo-knowledge/remote-sensing/index.html) | free | 不需要 |
| USGS：What is remote sensing and what is it used for? | [USGS](https://www.usgs.gov/faqs/what-remote-sensing-and-what-it-used) | free | 不需要 |
| ESA Space Solutions：Newcomers Earth Observation Guide | [ESA](https://business.esa.int/newcomers-earth-observation-guide) | free | 不需要 |

## 6. 學習路徑

1. 讀 USGS 的遙測問答，了解遙測的定義與用途。
2. 讀 NASA Earthdata 的電磁波譜頁，掌握波長、反射、吸收、發射與光譜特徵。
3. 讀 JAXA 的遙測與輻射傳輸頁，理解不同波段的觀測機制，以及為什麼需要輻射傳輸計算。
4. 讀 NASA Earthdata 的被動與主動儀器頁，分辨兩類感測器。
5. 讀 USGS 的 Landsat 波段說明，看實際衛星如何劃分波段。
6. 若願意註冊免費帳號，可上 NASA ARSET 的 Fundamentals of Remote Sensing。
7. 往下延伸：四種解析度、資料處理層級，以及地圖投影與座標參考系統。

## 7. 自我測驗

1. 遙測測量的是什麼？
2. 為什麼微波感測器在多雲地區特別有用？
3. 可見光影像與熱紅外線影像在日夜可用性上有什麼差別？
4. 被動感測器與主動感測器的差別是什麼？
5. 什麼是光譜特徵？

### 答案

1. 測量目標反射與發射的輻射，通常從衛星或飛機上進行。
2. 因為微波能穿透雲層。
3. 可見光影像依賴反射的陽光，只能在白天取得；熱紅外線由地球持續發出，夜間也能取得。
4. 被動感測器只接收自然環境發射或反射的能量；主動感測器自己發出能量脈衝，再接收返回的訊號。
5. 物體在不同波長反射、吸收或穿透能量的獨特模式，可用來辨識不同的地表特徵或物質。

## 8. 來源清單

| 來源 | 連結 | 類型 |
|---|---|---|
| NASA Earthdata, Earth Observation Data Basics | [NASA Earthdata](https://www.earthdata.nasa.gov/learn/earth-observation-data-basics) | 官方機構說明 |
| NASA Earthdata, The Electromagnetic Spectrum | [NASA Earthdata](https://www.earthdata.nasa.gov/learn/earth-observation-data-basics/electromagnetic-spectrum) | 官方機構說明 |
| NASA Earthdata, Passive Instruments 與 Active Instruments | [Passive](https://www.earthdata.nasa.gov/learn/earth-observation-data-basics/remote-sensing/passive-instruments)、[Active](https://www.earthdata.nasa.gov/learn/earth-observation-data-basics/remote-sensing/active-instruments) | 官方機構說明 |
| USGS, What is remote sensing and what is it used for? | [USGS](https://www.usgs.gov/faqs/what-remote-sensing-and-what-it-used) | 官方機構說明 |
| USGS, What are the band designations for the Landsat satellites? | [USGS](https://www.usgs.gov/faqs/what-are-band-designations-landsat-satellites) | 官方機構說明 |
| JAXA, Remote sensing and radiative transfer | [JAXA](https://earth.jaxa.jp/en/eo-knowledge/remote-sensing/index.html) | 官方機構說明 |
| ESA Space Solutions, Newcomers Earth Observation Guide | [ESA](https://business.esa.int/newcomers-earth-observation-guide) | 官方機構指南 |

以上來源都在 2027-01-01 實際開啟並閱讀。Natural Resources Canada 的遙測教學頁這次回應為空白頁，沒有讀到內容，因此未列入。
