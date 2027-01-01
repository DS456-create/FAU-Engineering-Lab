# FAU Engineering Lab

**CPO 共封裝光學 × FAU 光纖陣列 × 光學耦合 × 精密封裝製程**

以 AI 資料中心高速光互連為背景，從光學、機構、材料、熱管理及製程角度，研究 FAU 與矽光子封裝的工程問題，並將物理模型、工程數據與製程情境轉化為可操作的互動式工程展示平台。

### [▶ 進入互動式工程展示平台](https://ds456-create.github.io/FAU-Engineering-Lab/)

---

## 01｜工程研究架構

| 研究領域 | 核心研究內容 |
|---|---|
| **CPO 系統架構** | ASIC、PIC、EIC、OE、ELS、光電訊號傳輸路徑 |
| **FAU 精密結構** | 光纖陣列、V-Groove、端面結構、機械公差 |
| **光學耦合** | Active / Passive Alignment、耦合效率、Insertion Loss |
| **可插拔光學封裝** | dFAU、公母座、插拔機構、重複定位精度 |
| **熱管理** | 熱傳導、熱阻網路、溫度分布、散熱路徑 |
| **熱機械可靠性** | CTE mismatch、熱膨脹、封裝翹曲、耦合偏移 |
| **製程與品質** | 精密對位、膠體固化、製程變異、良率與可靠性 |

## 02｜核心工程問題

### Optical Coupling｜光學耦合

- 微米級對位誤差如何影響光功率與插入損耗？
- 如何在耦合效率、定位精度與製程效率之間取得平衡？
- 主動對位與被動對位各自面臨哪些量產限制？

### Packaging & Assembly｜封裝與組裝

- 如何兼顧高密度光纖配置、可插拔性與封裝可靠性？
- 插拔應力、機械公差與膠體固化如何影響耦合穩定性？

### Thermal & Reliability｜熱管理與可靠性

- ASIC、EIC 等熱源如何影響光學封裝？
- 不同材料的熱膨脹係數如何造成結構變形與光學偏移？
- 室溫、通電、高溫及回焊條件下，如何維持耦合品質？

## 03｜工程分析與視覺化

| 分析項目 | 工程指標 |
|---|---|
| Optical Performance | 光功率（dBm）、插入損耗（dB）、耦合效率（%） |
| Alignment Accuracy | X / Y / Z 軸偏移（µm）、角度誤差 |
| Thermal Performance | 溫度（°C）、功率（W）、熱阻（K/W） |
| Material Behavior | 熱膨脹係數（ppm/K）、熱導率（W/m·K） |
| Mechanical Reliability | 結構位移（µm）、翹曲、定位穩定性 |

透過互動式剖面、結構動畫、參數調整與即時數據呈現，建立以下工程分析關係：

**物理機制 → 參數變化 → 工程影響 → 改善方向**

## 04｜專案目的

本專案為個人自主工程研究作品，聚焦於矽光子、FAU 精密製造、光學耦合與先進封裝技術。

除了理解元件結構與技術原理，更著重於實際製程中可能面臨的品質、效率、良率及可靠性問題，建立從物理現象、數據判讀到工程決策的分析能力。

---

<details>
<summary>References｜專利、技術文獻與研究來源</summary>

### 1. 核心專利｜Patents

| 專利編號 | 研究主題 |
|---|---|
| [TWI901444B](https://patents.google.com/patent/TWI901444B) | CPO 保偏光纖組裝與校正 |
| [TWI897556B](https://patents.google.com/patent/TWI897556B) | 2D 透鏡式光纖陣列堆疊 |
| [TWI842485B](https://patents.google.com/patent/TWI842485B) | 可插拔式光學封裝結構 |
| [TWI888257B](https://patents.google.com/patent/TWI888257B) | 波導側微透鏡與光路轉向 |
| [TWI864681B](https://patents.google.com/patent/TWI864681B) | 光學耦合與雙反射結構 |
| [TWM636164U](https://patents.google.com/patent/TWM636164U) | 光學元件組裝與被動對位 |
| [US12468098B2](https://patents.google.com/patent/US12468098B2) | Optical Interposer 光學中介層 |
| [US20260177874A1](https://patents.google.com/patent/US20260177874A1) | 光電異質整合封裝相關研究 |

### 2. 產業技術資料｜Industry References

| 企業／組織 | 研究方向 |
|---|---|
| 上詮 | FAU、dFAU、精密光學耦合 |
| [Broadcom – Bailly](https://www.broadcom.com/company/news/product-releases/61946) | 51.2T CPO 系統架構 |
| [Broadcom – Davisson](https://www.broadcom.com/company/news/product-releases/63626) | 102.4T CPO、200G 光通道 |
| [NVIDIA – Co-Packaged Optics](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/) | CPO 光電整合、光引擎與光路 |
| TSMC | COUPE 矽光子異質整合封裝 |
| OIF | ELSFP 外部雷射光源介面 |

### 3. 工程理論與分析模型｜Engineering Models

- Gaussian Beam：高斯光束與光學耦合
- Insertion Loss：插入損耗與光功率轉換
- Fourier's Law：熱傳導與熱阻網路
- CTE Mismatch：熱膨脹係數差異與結構變形
- Tolerance Analysis：機械公差與定位誤差
- Thermomechanical Analysis：熱機械行為與可靠性

### 4. 研究方法｜Methodology

公開專利解析、產業技術研究、物理模型建構、
工程參數分析、AI 輔助開發與互動式視覺化。

本專案為個人自主工程研究與概念驗證，
部分參數採用公開規格及工程假設，
不代表特定企業實際產品規格或量產驗證結果。

</details>

---
