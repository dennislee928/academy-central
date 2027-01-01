# 密碼學與 PQC：ML-KEM（FIPS 203）與 TLS 1.3 混合式金鑰交換（試跑）

- 日期：2027-01-01（每日研讀試跑，批次 D）
- 領域：cryptography-pqc（Tier 2，輪替順序 19）
- 主題 slug：ml-kem-hybrid-key-exchange

## 1. 主題與為什麼重要

ML-KEM 是 NIST 在 2024 年 8 月 13 日發布的 FIPS 203 所標準化的 key-encapsulation mechanism（KEM），源自 CRYSTALS-Kyber。它的安全性與 Module Learning with Errors（MLWE）問題的計算困難度相關，FIPS 203 寫明目前相信它即使面對擁有量子電腦的攻擊者也是安全的。

實務上，多數系統不會立刻只用 PQC，而是把傳統演算法與 PQC 組合起來。IETF 在 2026 年 7 月發布的 RFC 9954 定義了 TLS 1.3 的 hybrid key exchange 建構方式。本篇聚焦兩個問題：ML-KEM 的安全模型與參數選擇，以及混合式組合為什麼要這樣設計。

## 2. 核心概念

### 2.1 KEM 的三個演算法

RFC 9954 把金鑰協商建模為 KEM：

- KeyGen() 產生公鑰 pk 與私鑰 sk。
- Encaps(pk) 輸出密文 ct 與共享秘密 ss。
- Decaps(sk, ct) 輸出共享秘密 ss，某些情況下輸出錯誤值。

FIPS 203 刻意不使用「public key」「private key」這兩個詞，而分別稱為 encapsulation key、decapsulation key，以避免與內部 PKE 元件的金鑰混淆。

### 2.2 從 MLWE 到 ML-KEM

FIPS 203 說明 ML-KEM 的建構分兩步：先由 MLWE 問題構造公鑰加密方案 K-PKE，再用 Fujisaki-Okamoto（FO）transform 把 K-PKE 轉成 KEM。由於 FO transform 的性質，所得 KEM 在比 PKE 更一般的攻擊模型下安全，因此 ML-KEM 被相信滿足 IND-CCA2 安全。標準特別強調 K-PKE 不具 IND-CCA2 安全，不得單獨使用。

ML-KEM 使用 number-theoretic transform（NTT）加速多項式乘法。參數中固定 n = 256、q = 3329。

### 2.3 參數集與大小

| 參數集 | 安全類別 | encapsulation key | decapsulation key | ciphertext | shared secret |
|---|---|---|---|---|---|
| ML-KEM-512 | category 1 | 800 bytes | 1632 bytes | 768 bytes | 32 bytes |
| ML-KEM-768 | category 3 | 1184 bytes | 2400 bytes | 1088 bytes | 32 bytes |
| ML-KEM-1024 | category 5 | 1568 bytes | 3168 bytes | 1568 bytes | 32 bytes |

NIST 建議以 ML-KEM-768 作為預設參數集，理由是它以合理的效能成本提供較大的安全餘裕。

### 2.4 Decapsulation failure 與 implicit rejection

在輸入格式正確且亂數產生成功的前提下，ML-KEM 的 Encaps 與 Decaps 都會輸出 256 位元值，不會明確失敗；但在沒有破壞或干擾時，兩者仍可能以極低機率不相等，這稱為 decapsulation failure。FIPS 203 表列的失敗率為 ML-KEM-512 約 2^-138.8、ML-KEM-768 約 2^-164.8、ML-KEM-1024 約 2^-174.8。

ML-KEM 採用 implicit rejection：當解密檢查不通過時，不會回傳錯誤，而是把輸出換成密文 c 與 decapsulation key 中保存的隨機值 z 的雜湊。

### 2.5 TLS 1.3 hybrid key exchange（RFC 9954）

- 動機：harvest-now-decrypt-later，也就是攻擊者先被動記錄 handshake 與加密通訊，等未來量子電腦或密碼分析突破後再回溯解密。RFC 指出，session authentication 無法被回溯破解，因此該文件只處理 ephemeral key exchange，不處理認證。
- 協商：每個混合組合表示成一個 NamedGroup，放在 supported_groups extension 中。
- 傳輸：採串接方式，把各組成演算法的 key share 直接串接，不加長度欄位；前提是每個演算法的長度固定。
- 共享秘密：把傳統演算法與 PQC KEM 的共享秘密串接，取代原本的 (EC)DHE 共享秘密，放入 TLS 1.3 key schedule。

## 3. 重點發現與分析

### 3.1 為什麼混合組合要求 IND-CCA2

RFC 9954 指出，TLS 1.3 不要求 ephemeral 公鑰只能用在單一次 key exchange，某些實作可能重用，代價是有限的 forward secrecy。因此用於此建構的 KEM 必須明確設計成在公鑰重用時仍安全，例如達到 IND-CCA2 或套用 FO transform。RFC 並舉例，某些只達 IND-CPA 的 lattice-based KEM 在公鑰重用下完全不安全，只要幾千個樣本就能恢復私鑰。ML-KEM 具備所需的安全性質。

### 3.2 串接組合作為 combiner

RFC 9954 說明，在共享秘密長度固定的前提下，其串接建構對應 Bindel 等人的 dual-PRF combiner，在雜湊函數為 dual-PRF 的假設下可保持安全性，也就是只要其中一個組成演算法未被破解，結果就是安全的。RFC 也提醒，若長度不固定，串接需要長度前綴或其他無歧義編碼。

NIST SP 800-227〈Recommendations for Key-Encapsulation Mechanisms〉第 4.6 節討論 multi-algorithm KEM 與 PQ/T hybrid，指出設計良好的 multi-algorithm 方案在至少一個組成方案安全時即安全，並列出兩類核准的 key combiner：來自 SP 800-56C 的 key-derivation 方法，以及來自 SP 800-133 的 key-combination 方法。該節也提醒，若輸入長度可變，單純串接可能造成不同輸入對應到同一串接結果。

### 3.3 遷移時程與 hybrid 的定位

NIST IR 8547〈Transition to Post-Quantum Cryptography Standards〉最終版於 2026 年 10 月發布（先前 2024 年 11 月的初稿已於 2026 年 10 月 27 日撤回）。最終版內容包括：

- NIST 將在 2030 年後 deprecate 易受量子攻擊的公鑰密碼，並在 2035 年後於 NIST 標準與指引中 disallow 其使用。
- 依 EO 14412 與 OMB M-26-15，聯邦機構的 high value assets 與 high impact systems 須在 2030 年 12 月 31 日前完成 key establishment 的 PQC 遷移，並在 2031 年 12 月 31 日前完成數位簽章的遷移。
- 第 3.2 節指出 hybrid 方案通常被視為過渡到只使用 PQC 的暫時措施；hybrid 會增加實作與架構複雜度，可能提高轉換期間的安全風險與成本；新演算法的早期實作也可能帶來實作錯誤或 side-channel 風險。
- 報告指出，目前 ML-KEM 是唯一核准的、基於公鑰密碼的後量子金鑰建立方案；HQC 已被選為標準化對象，發布後也將成為核准方案。

### 3.4 工程上的代價

RFC 9954 討論了兩個實務問題：key_exchange 欄位上限為 2^16 - 1 bytes，ML-KEM 所有參數集都在此限制內，但可能使 ClientHello 大於單一封包；另外，若用戶端同時提供多個含相同 ML-KEM 的組合，會重複傳送 ML-KEM 公鑰。

## 4. 與 Dennis 的工作與學習的關聯

- PQC 興趣：ML-KEM 與 hybrid TLS 是目前雲端與網路服務遷移的核心元件。雲端平台工程師需要判斷何時啟用 hybrid、使用哪個參數集，以及如何盤點仍依賴傳統金鑰交換的服務。
- 雲端安全：harvest-now-decrypt-later 對需要長期保密的資料影響最大，IR 8547 也指出保護長期保密資料的系統應最早遷移。
- 實作安全：implicit rejection 與固定長度的要求，提醒遷移不只是換演算法，還涉及錯誤處理與 side-channel 考量。

## 5. 延伸平台與課程（免費或可免費旁聽）

| 名稱 | 連結 | 存取 | 登入 |
|---|---|---|---|
| NIST Post-Quantum Cryptography 專案頁 | [CSRC](https://csrc.nist.gov/projects/post-quantum-cryptography) | free | 不需要 |
| Online Cryptography Course（Dan Boneh，Stanford），含免費影片、投影片與免費教科書 A Graduate Course in Applied Cryptography | [課程頁](https://crypto.stanford.edu/~dabo/courses/OnlineCrypto/) | free | 不需要 |
| Stanford CS255 Introduction to Cryptography（課程頁、作業與考古題） | [課程頁](https://cs255.stanford.edu/) | free（公開頁面） | 不需要 |

Boneh 的線上密碼學課程以古典密碼學為主，適合作為安全定義（例如 IND-CPA、語意安全）的基礎；它是否涵蓋 PQC 未驗證。

## 6. 學習路徑

1. 複習 KEM 介面與 IND-CPA、IND-CCA2 的差別（RFC 9954 第 2 節）。
2. 讀 FIPS 203 第 3 節，掌握 MLWE、K-PKE、FO transform、參數集與 decapsulation failure。
3. 讀 RFC 9954 第 1 到 3 節與第 6 節，理解 TLS 1.3 中的協商、串接與 combiner 安全論證。
4. 讀 SP 800-227 第 4.6 節，比較 NIST 核准的 combiner 與 TLS 的串接方式。
5. 讀 IR 8547 最終版第 3.2 節與遷移時程，整理組織層級的遷移規劃。

## 7. 自我測驗

1. 為什麼 K-PKE 不能單獨當作加密方案使用？
2. ML-KEM 的 implicit rejection 是什麼意思？
3. 為什麼 RFC 9954 要求所用 KEM 在公鑰重用時仍安全？
4. TLS 1.3 hybrid key exchange 如何組合兩個共享秘密？
5. NIST IR 8547 最終版對易受量子攻擊的公鑰密碼設定了哪些時間點？

### 答案

1. 因為 K-PKE 不具 IND-CCA2 安全；ML-KEM 需要透過 FO transform 才能達到 IND-CCA2。
2. 解密檢查不通過時不回傳錯誤，而是輸出密文 c 與 decapsulation key 中隨機值 z 的雜湊，讓失敗不會被外部直接觀察到。
3. 因為 TLS 1.3 允許實作重用 ephemeral 公鑰，若 KEM 只達 IND-CPA，公鑰重用可能導致私鑰被恢復。
4. 直接串接傳統演算法與 PQC KEM 的共享秘密，放入 TLS 1.3 key schedule 取代 (EC)DHE 共享秘密。
5. 2030 年後 deprecate，2035 年後在 NIST 標準與指引中 disallow；高價值資產與高影響系統的 key establishment 另有 2030 年 12 月 31 日的期限。

## 8. 來源清單

| 來源 | 連結 | 類型 |
|---|---|---|
| NIST FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard（2024-08-13） | [CSRC](https://csrc.nist.gov/pubs/fips/203/final)、[PDF](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf) | 標準（一手） |
| RFC 9954, Hybrid Key Exchange in TLS 1.3（2026 年 7 月，Informational） | [RFC Editor](https://www.rfc-editor.org/rfc/rfc9954.html) | IETF 文件（一手） |
| NIST SP 800-227, Recommendations for Key-Encapsulation Mechanisms（2025 年 9 月） | [PDF](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-227.pdf) | 官方指引（一手） |
| NIST IR 8547, Transition to Post-Quantum Cryptography Standards（Final，2026 年 10 月） | [PDF](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf) | 官方報告（一手） |
| NIST Post-Quantum Cryptography 專案頁 | [CSRC](https://csrc.nist.gov/projects/post-quantum-cryptography) | 官方網站 |

以上來源都在 2027-01-01 實際開啟並閱讀。IR 8547 的撤回初稿也有下載，但本篇只引用最終版。
