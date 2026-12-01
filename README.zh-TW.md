# HistCite Mac

HistCite Mac 是免費開源的 macOS 原生引文分析工具，可直接讀取 Web of Science（WoS）的匯出檔。你可以找出集合內經常被引用的研究、核對引用來源，並查看不同年份的文獻如何相互引用。文獻匯入、整理和分析都在 Mac 本機完成。

[**下載 HistCite Mac**](https://github.com/yangcc-lab/histcite-mac/releases/latest) · [三步開始](#從文獻資料到引用關係三步開始) · [60 秒操作示範](#60-秒看-histcite-mac-實際操作) · [專案網站](https://yangcc-lab.github.io/histcite-mac/zh-TW/) · [English](README.md) · [简体中文安装指南](docs/mac-install.zh-CN.md)

同一份安裝檔支援使用 macOS 13 Ventura 以上的 Apple Silicon 與 Intel Mac。[版本紀錄](https://github.com/yangcc-lab/histcite-mac/releases)

![HistCite Mac 的文獻清單與引文圖](docs/images/histcite_mac_cover.png)

為了讓研究者能在 macOS 上使用 HistCite 的引文分析流程，`yangcc-lab` 開發了 HistCite Mac。原版 HistCite 由 Eugene Garfield 與合作團隊開發。[專案背景與貢獻](docs/project-identity.md#繁體中文)

## 60 秒看 HistCite Mac 實際操作

影片示範匯入 WoS 純文字檔、按集合內和全域被引次數排序，以及查看作者索引、引文圖和文獻詳情。示範使用 12 筆虛構文獻與 31 條集合內引用連線，附英文字幕。

https://github.com/user-attachments/assets/0c809917-e373-4628-b55f-fc354c1838c0

[下載 MP4](https://github.com/yangcc-lab/histcite-mac/releases/download/v0.3.4/HistCite-Mac-demo-en.mp4) · [英文字幕（SRT）](https://github.com/yangcc-lab/histcite-mac/releases/download/v0.3.4/HistCite-Mac-demo-en.srt)

## 從文獻資料到引用關係：三步開始

### 1. 下載並安裝

從[最新版本頁面](https://github.com/yangcc-lab/histcite-mac/releases/latest)下載 **Universal DMG**。開啟 DMG，把 **HistCite Mac** 拖到 **Applications（應用程式）** 資料夾，再從該資料夾開啟 App。

> **第一次開啟時**，macOS 可能會阻擋未經 Apple 公證的社群版本。若出現阻擋提示，請先確認檔案來自本專案的發布頁面，再依 Apple 說明，透過 **系統設定 → 隱私權與安全性 → 強制打開（Open Anyway）** 為此 App 建立例外。[Apple 支援](https://support.apple.com/zh-tw/102445)

### 2. 準備 Web of Science 文獻資料

在 Web of Science 選擇 **Export → Plain Text File**，紀錄內容選 **Full Record and Cited References**。

保留原始 `.txt` 檔和檢索條件，日後才能查核分析的資料來源與範圍。

### 3. 匯入文獻並開始分析

選擇 **File → Open collection…**，可一次選取一個或多個匯出檔。在文獻清單（圖 1）中依 **LCS（Local Citation Score）** 排序，就能找到集合內經常被引用的文獻。點一下文獻編號，即可查看摘要、參考文獻和書目資料。

想先試用，可以匯入安裝檔附的 `demo-wos.txt`。這份練習檔有 12 筆虛構文獻，可用來熟悉清單和 Graph Maker。[引文分析圖解](docs/citation-analysis.zh-TW.md)

**圖 1**

*依出版年份分組的文獻清單*

<p align="center">
  <a href="docs/images/records.png"><img src="docs/images/records.png" width="86%" alt="依出版年份分組的唯讀文獻清單，右側顯示被引次數與參考文獻筆數"></a>
</p>

*註。* 圖為隨附練習資料的唯讀 HTML 匯出畫面。LCS 是集合內被引次數，GCS（Global Citation Score）是 WoS 記錄的被引次數。LCR（Local Cited References）計算該筆文獻有多少參考文獻可在集合內找到，CR（Cited References）是該筆文獻的參考文獻總數。

## 可以做什麼？

### 1. 從引用指標辨認值得深入閱讀的文獻

- **LCS** 計算目前集合內有多少筆不同的紀錄引用該篇文獻。
- **GCS** 是 WoS 匯出時提供的被引次數，匯入後維持原值。

GCS 高而 LCS 低，表示該篇文獻在 WoS 中被引用較多，在目前集合內收到的引用較少。要找出集合內有哪些文章引用它，可在文獻詳情開啟 **Citing records**，再展開 **Match evidence** 查看參考文獻原文和比對方式。[一條參考文獻如何成為引用連線](docs/citation-matching.md#繁體中文)

### 2. 分析文獻集合的組成與分布

可按作者、期刊、被引參考文獻、詞彙、發表年份、文獻類型、語言、機構、部門或國家分組。用年度分布查看發表篇數如何變動，也可點開作者或期刊群組，查看其中的文獻。

### 3. 使用 Graph Maker 追蹤文獻之間的引用關係

選擇 **Tools → Graph Maker…**，將文獻依出版年份排在圖上，並畫出引用連線（圖 2）。可沿連線從後續文獻追查早期研究，將游標移到節點可查看引用資訊，點一下則會開啟文獻詳情。也可調整時間軸、節點大小、箭頭方向和標籤，或合併連線重疊的區段。

**圖 2**

*Graph Maker 顯示的引文編年圖*

<p align="center">
  <a href="docs/images/graph.png"><img src="docs/images/graph.png" width="86%" alt="Graph Maker 引文圖，左側顯示年份和設定，右側以圓形節點與箭頭呈現引用關係"></a>
</p>

*註。* 每個節點代表一筆文獻，按出版年份排列。圖中的箭頭從引用文獻指向被引文獻。兩張圖都使用同一份練習資料。

### 4. 整理、修正與合併書目資料

可用搜尋、標記和標籤整理紀錄，也可在工作集合內補齊或修正欄位。集合修改支援復原。

匯入 `.txt`、`.hci` 或新增檔案時，HistCite Mac 會合併重複紀錄。預設規則沿用實測觀察到的原版行為，可能合併識別碼不同的紀錄。可在 **Tools → Data checks** 查閱合併時保存的匯入欄位，並回到原始匯出檔核對。

App 會按原儲存內容開啟既有 `.hcm` 集合。若要合併這類集合中的重複紀錄，可選擇 **Tools → Merge duplicates**。這項操作可以復原。

### 5. 儲存工作並匯出分析結果

| 格式 | 用途 |
| --- | --- |
| `.hcm` | 保存工作集合中的文獻紀錄、標籤、設定和已儲存的引用圖 |
| `.hci` | 以 HistCite 集合格式交換文獻紀錄 |
| CSV | 在試算表或其他工具中使用書目資料和引用指標 |
| 離線 HTML | 分享可在瀏覽器開啟的互動內容 |
| SVG、PNG | 在報告或簡報中放入引文圖 |
| PostScript、DOT、Pajek | 交由其他繪圖或網絡分析工具處理 |

### 如何解讀分析結果

引用指標和引文圖反映匯入的文獻集合。檢索條件、資料庫的涵蓋範圍、文獻納入條件和參考文獻缺漏，都會影響分析。引用次數也會受到發表時間和文獻類型影響。

可以用引用次數和連線安排閱讀順序。要理解某條引用的脈絡，還得回頭閱讀引用文獻與被引文獻。

## 相容性與驗證

HistCite Mac 參照 HistCite 12.03.17 的工作流程。在指定資料和設定下，已與原版比對引用指標、分析群組、重複紀錄合併及圖形排版。[相容性與驗證紀錄](docs/compatibility.md)

另用命令列介面與共用的 Rust 分析核心，直接讀取兩份未經外部清洗的 WoS 原始匯出檔。在預設 Histcite 模式下，共讀入 **1,217 筆文獻和 62,116 筆參考文獻條目**，建立 **954 條集合內引用連線**，未出現歧義比對。macOS 原生 App 另有獨立測試。[直接匯入驗證與測試範圍](docs/compatibility.md#direct-import-check)

[![Security checks](https://github.com/yangcc-lab/histcite-mac/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/yangcc-lab/histcite-mac/actions/workflows/security.yml) [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/yangcc-lab/histcite-mac/badge)](https://scorecard.dev/viewer/?uri=github.com/yangcc-lab/histcite-mac)

徽章顯示專案的自動檢查結果與維護情形。資安審查說明檢查範圍及已知限制，包括隨附的舊版 Graphviz。[資安審查](docs/security-review.md)

查找不同 HistCite 版本、WoS 匯出說明或公開的引文編年圖，可參考 [HistCite 資源集](docs/histcite_resources.md)。

## 常見問題

### HistCite 有 Mac 版嗎？

有。這個獨立實作可直接在 macOS 上執行。Wine、CrossOver 和 Windows 虛擬機的教學適用於 Windows 版。[Mac 安裝與首次開啟](#1-下載並安裝)

### 支援哪些輸入格式？

- **Web of Science 標籤式純文字檔**（`.txt`）
- **HistCite 集合檔**（`.hci`）
- **HistCite Mac 工作集合**（`.hcm`）

Scopus 原生匯出檔或一般 Excel 檔須先轉換為 WoS 標籤式資料結構。如果可以從 WoS 取得這些文獻，請使用[前面的匯出設定](#2-準備-web-of-science-文獻資料)。

### 文獻資料會上傳到伺服器嗎？

文獻匯入、編輯和分析都在 Mac 本機執行。編輯作用於工作集合，原始檔案會保留。點選 DOI 或 WoS 連結時，App 會在瀏覽器開啟對應網站。

### 下次開啟可以繼續分析嗎？

選擇 **File → Save as…** 儲存為 `.hcm`，就能保留紀錄、標籤、設定和已儲存的圖。App 開啟時也會恢復上次的工作集合。

若需多次清理或修訂資料，可在各階段另存一份集合，方便日後比較。

### HistCite Mac 是原版 HistCite 嗎？

原版 HistCite 可讀取 WoS 匯出檔、依引用指標排序，並畫出引文編年圖。HistCite Mac 沿用這些工作流程，Rust 核心和 macOS App 均由本專案獨立開發。[原版 HistCite 圖解](https://garfield.library.upenn.edu/histcomp/guide.html) · [專案身分與原版貢獻說明](docs/project-identity.md#繁體中文)

## 社群收錄與介紹

[![已收錄於 Awesome Mac](docs/images/listed-awesome-mac.svg)](https://wangchujiang.com/awesome-mac/README-zh.html)

感謝 [jaywcjlove／小弟调调](https://x.com/jaywcjlove/status/2121782872545837467) 將 HistCite Mac 收錄至 Awesome Mac，並分享操作示範。

也感謝 [RefTools](https://github.com/specter119/RefTools/blob/master/histcite/README.md)、[Awesome Scholarly Data Analysis](https://github.com/napsternxg/awesome-scholarly-data-analysis#readme) 收錄專案，以及[綠軟下載](https://lvruan.com/app/6675)、[小狼成長實驗室](https://ddw2019.com/153/#i-32) 撰文介紹。

## 回報問題與參與開發

若匯入、編輯或繪圖時遇到問題，可以在 [GitHub Issues](https://github.com/yangcc-lab/histcite-mac/issues) 提供下列資訊。

- macOS 版本與 Mac 晶片類型
- 檔案格式與 App 版本
- 可重現問題的操作步驟
- 錯誤訊息或截圖
- 可重現問題的少量範例資料

如果只有特定集合會發生問題，試著縮小到幾筆仍可觸發問題的紀錄。可提供虛構範例，或在公開附件前先移除私人資訊。

原始碼、測試與建置方式請見[開發說明](docs/development.md)。

## 授權與第三方元件

HistCite Mac 的原創程式碼採用 [MIT 授權](LICENSE)。第三方元件各自保留授權。

- **Graphviz 2.2.1**（CPL 1.0）
- **排序程式**（BSD-3-Clause）

App 內附第三方授權聲明和完整的 Graphviz 原始碼。也可在儲存庫查閱 [Graphviz 與排序程式聲明](ui/THIRD-PARTY.txt)及 [Rust 相依元件聲明](licenses/Rust-dependencies.txt)。
