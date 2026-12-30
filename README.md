# DVBS2-RTL

[English](#english)

DVBS2-RTL 是一套衛星通訊用的發射機和接收機。發射機把資料變成可以用無線電傳送的訊號，接收機再從混有雜訊的訊號裡還原資料。

它依照 DVB-S2 製作，這是衛星電視和衛星數據傳輸使用的標準。整套是數位電路，用 SystemVerilog（描述電路的程式語言）寫成，在 AMD ZCU208 開發板的 FPGA（可以重新設定內部電路的晶片）上執行。

**能做到什麼**

- 支援 28 種傳輸模式，從速度慢但抗雜訊的，到速度快但需要好訊號的都有。
- 最快的模式每秒傳送 1.089 億位元的資料（108.9 Mbit/s）。
- 資料分成一段一段傳送，每一段都可以換模式，不用重新設定晶片。
- 在實際的開發板上驗證過，包括用線路連接的無線電訊號收發。

**為什麼有用**

衛星訊號會隨天氣和位置變強變弱。只用一種模式，訊號好時浪費速度，訊號差時又可能收不到。能隨時換模式，就可以在訊號好時傳快一點，訊號差時改用較慢但可靠的方式。這套電路把這件事做在實際的硬體上，並量出每種模式需要多好的訊號、能傳多快。

這個頁面只介紹專案。我有完整版，包含全部電路原始碼、模擬測試和量測紀錄，但沒有公開。有興趣的話可以[聯絡我](https://github.com/twtimlee/DVBS2-RTL-Public/issues/new)。

![28 種傳輸模式的訊框錯誤率曲線，每條線在訊號夠好時急速下降](https://raw.githubusercontent.com/twtimlee/DVBS2-RTL-Public/images/fer-all-modes.png)

<sub>28 種模式的訊框錯誤率（一段資料稱為一個訊框）。橫軸 Es/N0 是訊號相對於雜訊的強度（dB），越往右訊號越好。縱軸是出錯訊框的比例，越低越好。每條線是一種模式，顏色代表調變方式。空心三角形表示那一點沒有出錯，畫在「1 ÷ 測試訊框數」的高度。底部的灰色短線是標準列出的理想值。這是在一塊板子內部測試的結果，訊號沒有變成無線電波。</sub>

## 先認識幾個詞

- **訊框（frame）**：上面說的「一段」資料。每段各自加上糾錯碼（讓接收端能修正錯誤的額外位元）再送出。這裡的一般長度訊框是 64,800 位元。
- **MODCOD**：調變方式加上碼率，也就是「模式」。調變決定一個符元（每次送出的訊號單位）帶幾個位元，碼率是資料占編碼後位元的比例。例如碼率 3/4，每 4 個位元約有 3 個是資料。帶的資料越多，速度越快，也需要越好的訊號。
- **ACM**：依照當下的訊號好壞更換 MODCOD，訊號好就傳快一點，訊號差就多留一些糾錯能力。
- **FER（訊框錯誤率）**：出錯或遺失的訊框比例。10⁻³ 是每一千個訊框錯一個。
- **設定檔（bitstream）**：載入 FPGA、決定內部電路的檔案。
- **射頻（RF）**：實際的無線電頻率訊號，這裡是 1.5 GHz 和 2.4 GHz。
- **數位迴路**：發射機的數位輸出直接接到接收機，雜訊由 FPGA 裡的電路加入，不經過類比電路和射頻。

## 功能

- **從資料到訊號，再從訊號還原資料。** 發射端負責糾錯編碼、組成訊框和調變。接收端負責對準時間、頻率和相位，再解調和糾錯。
- **28 種 MODCOD 都在同一個設定檔裡。** 這是 DVB-S2 為一般長度訊框定義的全部模式，換模式不用重新載入 FPGA。
- **支援 ACM。** 每個訊框可以用不同的 MODCOD。接收端從訊框開頭讀出這個訊框用哪一種，不必事先告知。
- **可以自動選擇模式。** 板上的控制程式用接收端估計的訊號品質挑選 MODCOD，再通知發射端。
- **可以接上射頻。** 使用 ZCU208 晶片內建的類比轉換器收發 1.5 GHz 訊號。另外也移植到小型無線電開發板 LibreSDR，使用 QPSK 1/2。

| 調變 | 每個符元的位元數 | 碼率 | 每秒 2,500 萬個符元時的有效速率 |
|---|---:|---|---:|
| QPSK | 2 | 1/4、1/3、2/5、1/2、3/5、2/3、3/4、4/5、5/6、8/9、9/10 | 12.0～43.7 Mbit/s |
| 8PSK | 3 | 3/5、2/3、3/4、5/6、8/9、9/10 | 43.5～65.5 Mbit/s |
| 16APSK | 4 | 2/3、3/4、4/5、5/6、8/9、9/10 | 64.4～87.1 Mbit/s |
| 32APSK | 5 | 3/4、4/5、5/6、8/9、9/10 | 90.6～108.9 Mbit/s |

<img src="https://raw.githubusercontent.com/twtimlee/DVBS2-RTL-Public/images/throughput-per-mode.png" alt="28 種模式的實測有效資料速率長條圖，從 QPSK 1/4 的 12.0 到 32APSK 9/10 的 108.9 Mbit/s" width="640">

<sub>橫軸是有效資料速率（Mbit/s），已扣除糾錯碼、標頭等額外位元，每一列是一種 MODCOD。灰色是符元率 25 Msym/s（每秒 2,500 萬個符元）時，依標準的訊框格式算出的上限，彩色是板上實測。單板數位迴路。</sub>

## 驗證結果

下表的「門檻」是 FER 降到 10⁻³ 以下所需的最低 Es/N0。測試點在門檻附近每 0.1 dB 一個，每個門檻點測 20,000 個訊框。

| 測試 | 連接方式 | 條件 | 結果 |
|---|---|---|---|
| 28 種 MODCOD | 一塊 ZCU208，數位迴路 | 25 Msym/s | 全部達到門檻，最高 108.9 Mbit/s |
| 28 種 MODCOD，射頻 | 一塊 ZCU208，發射輸出用線接回自己的接收輸入，1.5 GHz | 25 Msym/s | 門檻與數位迴路相差 −0.1～+0.2 dB。最快的 32APSK 9/10 在門檻以上沒有量到錯誤，速率同樣是 108.9 Mbit/s |
| 28 種 MODCOD，兩板射頻 | 一塊 ZCU208 發射、另一塊接收，同軸線連接，1.5 GHz | 19.53 Msym/s，發射端輪流切換 28 種模式，接收端自行判斷 | 門檻與數位迴路相差 −0.1～+0.2 dB |
| ACM 切換 | 一塊 ZCU208，數位迴路 | 22 種 MODCOD 來回切換，每種連續 1,500 個訊框，共 99,000 個 | 遺失 7 個，都在剛開始接收、還沒鎖定訊號時。63 次切換都沒有遺失訊框 |
| 自動選擇 MODCOD | 一塊 ZCU208，數位迴路 | Es/N0 從 −2 dB 升到 20.5 dB 再降回來，共 138,000 個訊框 | 99.96% 正確收到，切換 34 次 |
| 長時間射頻 | 兩塊 LibreSDR，中間接 30 dB 衰減器（把訊號減弱的元件），2.4 GHz | QPSK 1/2，2.5 Msym/s，2 小時 | 收到 540,760 個訊框，沒有錯誤 |

![每種 MODCOD 在數位迴路與兩板射頻的實作損失比較，兩者相差最多 0.2 dB](https://raw.githubusercontent.com/twtimlee/DVBS2-RTL-Public/images/rf-vs-loopback.png)

<sub>數位迴路（空心）和兩塊 ZCU208 之間的射頻（實心）比較。橫軸是 28 種 MODCOD，數字是碼率，顏色是調變方式。縱軸是實測門檻比標準理想值多需要幾 dB，越低越好。同一欄的兩個記號越接近，表示真實射頻電路帶來的影響越小。數位迴路是 25 Msym/s，射頻是 19.53 Msym/s。</sub>

## 目前的限制

- 只有 64,800 位元的一般長度訊框在板子上驗證過。標準另有 16,200 位元的短訊框，這裡沒有硬體結果。擴充標準 DVB-S2X 不在範圍內。
- 射頻測試都用同軸線或衰減器連接，不代表使用天線或實際衛星時的表現。ZCU208 的射頻測試在接收端數位化之後加入強度校準過的雜訊，用來掃描不同的 Es/N0。
- 兩塊 ZCU208 之間的結果是 19.53 Msym/s。25 Msym/s 的射頻結果來自單板，兩板沒有同等的結果。
- LibreSDR 只測過 QPSK 1/2。
- 每個門檻點測 20,000 個訊框，能量到的最低 FER 約為 5×10⁻⁵。標準的理想值以 10⁻⁷ 的錯誤率為準，這麼低的錯誤率沒有直接驗證。
- QPSK 1/4 和 1/3 用在訊號比雜訊還弱的環境。在第一張圖的量測中，它們過了門檻後，每 20,000 個訊框仍有約 5～14 個沒有正確收到，所以最左邊兩條線的尾端比較平。
- 所有量測都開啟導頻（穿插在訊框裡、內容已知的符元，幫助接收端對準相位）。
- 這是研究用的實作，不是商用產品。

## 聯絡

想了解完整版，或有問題和建議，可以[開一個 Issue](https://github.com/twtimlee/DVBS2-RTL-Public/issues/new)。需要 GitHub 帳號。Issue 是公開的，請不要寫個人資料。

---

## English

[中文](#dvbs2-rtl)

DVBS2-RTL is a transmitter and receiver for satellite communication. The transmitter turns data into a signal that can be sent by radio, and the receiver recovers the data from that signal even when noise is mixed in.

It follows DVB-S2, a standard used for satellite television and satellite data links. The whole system is a digital circuit written in SystemVerilog (a language for describing circuits). It runs on the FPGA of an AMD ZCU208 development board; an FPGA is a chip whose internal circuits can be reconfigured.

**What it can do**

- It supports 28 transmission modes, from slow ones that withstand noise to fast ones that need a good signal.
- The fastest mode carries 108.9 million bits of data per second (108.9 Mbit/s).
- Data is sent in blocks, and each block can use a different mode without reconfiguring the chip.
- It has been verified on real boards, including sending and receiving radio signals over a wired connection.

**Why it is useful**

A satellite signal gets stronger and weaker with weather and location. With a single fixed mode, speed is wasted when the signal is good and reception may fail when it is poor. Being able to change mode at any time means sending faster when the signal is good and switching to a slower, more reliable mode when it is not. This project does that in real hardware, and measures how good a signal each mode needs and how fast it runs.

This page only introduces the project. I have the full version, with all the circuit source, simulation tests and measurement logs, but it is not public. If you are interested, you can [contact me](https://github.com/twtimlee/DVBS2-RTL-Public/issues/new).

![Frame error rate curves of the 28 transmission modes, each falling steeply once the signal is good enough](https://raw.githubusercontent.com/twtimlee/DVBS2-RTL-Public/images/fer-all-modes.png)

<sub>Frame error rate of the 28 modes (one block of data is called a frame). The horizontal axis, Es/N0, is the signal strength relative to the noise in dB: further right is a better signal. The vertical axis is the share of frames that failed: lower is better. Each line is one mode and the colour is the modulation. A hollow triangle means no errors at that point and is drawn at 1 ÷ the number of frames tested. The grey ticks at the bottom are the ideal values listed in the standard. This was measured inside a single board; the signal was not turned into radio waves.</sub>

### A few terms

- **Frame**: one of the "blocks" mentioned above. Each is sent with an error-correcting code, extra bits that let the receiver repair errors. The normal-length frames used here are 64,800 bits.
- **MODCOD**: a modulation combined with a code rate, which is what "mode" means on this page. The modulation sets how many bits one symbol (one unit of the transmitted signal) carries. The code rate is the share of the coded bits that is data: at rate 3/4, about 3 bits in every 4. Carrying more data is faster but needs a better signal.
- **ACM** (adaptive coding and modulation): changing the MODCOD to suit the current signal, faster when it is good and better protected when it is poor.
- **FER** (frame error rate): the share of frames that are wrong or missing. 10⁻³ is one in a thousand.
- **Bitstream**: the configuration file loaded into the FPGA that sets its internal circuits.
- **RF** (radio frequency): an actual radio signal, here at 1.5 GHz or 2.4 GHz.
- **Digital loopback**: the transmitter's digital output goes straight into the receiver, and circuitry in the FPGA adds the noise. No analogue or RF hardware is involved.

### Features

- **Data to signal and back.** The transmitter handles error-correction coding, framing and modulation. The receiver aligns itself in time, frequency and phase, then demodulates and corrects errors.
- **All 28 MODCODs in one bitstream.** These are all the modes DVB-S2 defines for normal-length frames. Changing mode does not require reloading the FPGA.
- **ACM.** Every frame can use a different MODCOD. The receiver reads which one from the start of the frame, so it does not have to be told in advance.
- **Automatic mode selection.** A control program on the board picks the MODCOD from the signal quality the receiver estimates, then tells the transmitter.
- **RF operation.** It sends and receives at 1.5 GHz with the data converters built into the ZCU208's chip. It has also been ported to the LibreSDR, a small radio development board, for QPSK 1/2.

| Modulation | Bits per symbol | Code rates | Useful rate at 25 million symbols per second |
|---|---:|---|---:|
| QPSK | 2 | 1/4, 1/3, 2/5, 1/2, 3/5, 2/3, 3/4, 4/5, 5/6, 8/9, 9/10 | 12.0–43.7 Mbit/s |
| 8PSK | 3 | 3/5, 2/3, 3/4, 5/6, 8/9, 9/10 | 43.5–65.5 Mbit/s |
| 16APSK | 4 | 2/3, 3/4, 4/5, 5/6, 8/9, 9/10 | 64.4–87.1 Mbit/s |
| 32APSK | 5 | 3/4, 4/5, 5/6, 8/9, 9/10 | 90.6–108.9 Mbit/s |

<img src="https://raw.githubusercontent.com/twtimlee/DVBS2-RTL-Public/images/throughput-per-mode.png" alt="Bar chart of the measured useful data rate of the 28 modes, from 12.0 Mbit/s for QPSK 1/4 to 108.9 Mbit/s for 32APSK 9/10" width="640">

<sub>The horizontal axis is the useful data rate in Mbit/s, after removing error-correction bits, headers and other overhead. Each row is one MODCOD. Grey is the limit calculated from the standard's frame format at 25 Msym/s (25 million symbols per second); colour is what was measured on the board. Digital loopback on one board.</sub>

### Verification results

"Threshold" below means the lowest Es/N0 at which the FER is 10⁻³ or less. Around the threshold the test points are 0.1 dB apart, and each threshold point was measured with 20,000 frames.

| Test | Connection | Conditions | Result |
|---|---|---|---|
| 28 MODCODs | One ZCU208, digital loopback | 25 Msym/s | All reach the threshold, up to 108.9 Mbit/s |
| 28 MODCODs over RF | One ZCU208, its transmit output cabled to its own receive input, 1.5 GHz | 25 Msym/s | Thresholds within −0.1 to +0.2 dB of the digital loopback. The fastest mode, 32APSK 9/10, showed no errors above its threshold and also reached 108.9 Mbit/s |
| 28 MODCODs over RF, two boards | One ZCU208 sending and another receiving over coaxial cable, 1.5 GHz | 19.53 Msym/s; the transmitter steps through all 28 modes and the receiver works out each one by itself | Thresholds within −0.1 to +0.2 dB of the digital loopback |
| ACM switching | One ZCU208, digital loopback | 22 MODCODs stepped up and down, 1,500 consecutive frames each, 99,000 in total | 7 frames lost, all at the very start before the receiver had locked on. None lost at the 63 mode changes |
| Automatic MODCOD selection | One ZCU208, digital loopback | Es/N0 raised from −2 dB to 20.5 dB and lowered again, 138,000 frames | 99.96% received correctly, 34 mode changes |
| Long RF run | Two LibreSDR boards with a 30 dB attenuator (a part that weakens the signal) between them, 2.4 GHz | QPSK 1/2, 2.5 Msym/s, 2 hours | 540,760 frames received, no errors |

![Implementation loss of each MODCOD in digital loopback and over the two-board RF link, at most 0.2 dB apart](https://raw.githubusercontent.com/twtimlee/DVBS2-RTL-Public/images/rf-vs-loopback.png)

<sub>Digital loopback (hollow) against RF between two ZCU208 boards (filled). The horizontal axis is the 28 MODCODs: the numbers are code rates and the colours are modulations. The vertical axis is how many dB more than the standard's ideal value the measured threshold needs: lower is better. The closer the two marks in a column, the less the real RF hardware costs. The loopback ran at 25 Msym/s and the RF link at 19.53 Msym/s.</sub>

### Current limits

- Only normal-length frames of 64,800 bits have been verified on hardware. The standard also has short frames of 16,200 bits, for which there are no hardware results. The DVB-S2X extension is out of scope.
- All RF tests were connected through coaxial cable or an attenuator, so they do not show how it would perform with antennas or a real satellite. The ZCU208 RF tests add calibrated noise after the receiver has digitised the signal, in order to step through different Es/N0 values.
- The result between two ZCU208 boards is at 19.53 Msym/s. The 25 Msym/s RF result comes from a single board; there is no equivalent two-board result.
- The LibreSDR version has only been tested with QPSK 1/2.
- With 20,000 frames per threshold point, the lowest FER that can be measured is about 5×10⁻⁵. The standard's ideal values are defined at an error rate of 10⁻⁷, which has not been verified directly.
- QPSK 1/4 and 1/3 are meant for signals weaker than the noise. In the measurement shown in the first figure past their thresholds about 5 to 14 frames in every 20,000 were still lost or wrong, which is why the two leftmost curves flatten out.
- All measurements were made with pilots switched on (known symbols placed within each frame that help the receiver align its phase).
- This is a research implementation, not a commercial product.

### Contact

To ask about the full version, or to send a question or suggestion, [open an Issue](https://github.com/twtimlee/DVBS2-RTL-Public/issues/new). You need a GitHub account. Issues are visible to everyone, so please do not include personal data.
