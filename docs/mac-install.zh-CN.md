# HistCite Mac 下载与安装

HistCite Mac 是一款免费开源的 macOS 原生引文分析工具。导入 Web of Science（WoS）数据后，可以在 Mac 本地查看哪些文献被频繁引用、核对引用来源，并按出版年份绘制引文图。

[**下载 HistCite Mac**](https://github.com/yangcc-lab/histcite-mac/releases/latest) · [安装步骤](#下载安装) · [繁體中文完整說明](../README.zh-TW.md) · [English](../README.md)

同一个 Universal DMG 支持运行 macOS 13 Ventura 及以上版本的 Apple Silicon 和 Intel Mac。

为了让研究人员能在 macOS 上使用 HistCite 的引文分析流程，`yangcc-lab` 开发了 HistCite Mac。原版 HistCite 由 Eugene Garfield 及其合作团队开发。[项目背景与贡献](project-identity.md#简体中文)

## 下载安装

1. 打开[项目发布页](https://github.com/yangcc-lab/histcite-mac/releases/latest)，在 **Assets** 下下载文件名以 `universal.dmg` 结尾的安装包。
2. 打开 DMG，把 **HistCite Mac** 拖到 **Applications（应用程序）** 文件夹，再从该文件夹打开 App。

> **首次打开时**，macOS 可能会拦截未经 Apple 公证的社区版本。如果系统阻止打开，请先确认文件来自本项目的发布页，再按 Apple 的说明，通过 **系统设置 → 隐私与安全性 → 仍要打开（Open Anyway）** 为这个 App 添加例外。[Apple 支持](https://support.apple.com/zh-cn/102445)

## 导入文献并绘图

1. 在 Web of Science 选择 **Export → Plain Text File**，将记录内容设为 **Full Record and Cited References**。保留原始 `.txt` 文件和检索条件，方便日后核对。
2. 在 HistCite Mac 选择 **File → Open collection…**，可一次导入一个或多个文件。
3. 在文献列表中按 **LCS** 排序。LCS 统计当前集合中引用该文献的不同记录数。**GCS** 是 WoS 在导出时提供的被引次数，导入后保持原值。点开文献详情，可以查看 **Citing records**（引用该文献的记录）和 **Match evidence**（原始参考文献及匹配方式）。
4. 选择 **Tools → Graph Maker…**，按出版年份查看文献之间的引用关系。

想先试用，可以导入安装包附带的 `demo-wos.txt`。下面两张图用的是这份包含 12 条虚构记录的练习数据。[60 秒操作演示](../README.md#watch-histcite-mac-in-60-seconds)

**图 1**

*按出版年份分组的文献列表*

<p align="center">
  <a href="images/records.png"><img src="images/records.png" width="86%" alt="按出版年份分组的只读文献列表，右侧显示被引次数和参考文献数量"></a>
</p>

**图 2**

*Graph Maker 中的引文编年图*

<p align="center">
  <a href="images/graph.png"><img src="images/graph.png" width="86%" alt="Graph Maker 中按出版年份排布的文献节点及其引用连线"></a>
</p>

*注。* 图 2 的每个节点代表一条文献记录，箭头从引用文献指向被引文献。

## 保存与格式支持

通过 **File → Save as…** 将工作集合保存为 `.hcm`。App 也可以读取 `.hci`，并导出 CSV、离线 HTML 和 SVG、PNG 等图形。导入、整理和分析都在本地完成。点选 DOI 或 WoS 链接时，App 会在浏览器中打开相应页面。

原生 Scopus 导出文件和普通 Excel 文件需先转成 WoS 标签式文本结构。若可在 WoS 找到这些文献，可按[上面的设置](#导入文献并绘图)重新导出。

## 兼容性与验证

HistCite Mac 在指定数据和设置下，与原版比对了引用指标、分析分组、重复记录合并和图形布局。[兼容性说明](compatibility.md)

另一次测试通过命令行和共享 Rust 核心，直接读入了两份未经外部清洗的 WoS 原始导出文件。在默认 Histcite 模式下，共处理 **1,217 条文献记录和 62,116 个参考文献条目**，建立 **954 条集合内引用连线**，未出现有歧义的匹配。macOS 原生 App 另行测试。[直接导入验证与测试范围](compatibility.md#direct-import-check)

## HistCite 有 Mac 版吗？

有。HistCite Mac 是可直接在 macOS 上运行的独立项目，用 Rust 重新实现分析核心，并参考 HistCite 12.03.17 的主要流程。Wine、CrossOver 和 Windows 虚拟机教程适用于 Windows 版本，例如原版 HistCite 或 HistCite Pro。

遇到问题，可在 [GitHub Issues](https://github.com/yangcc-lab/histcite-mac/issues) 提供系统版本、App 版本、操作步骤和去除私人研究信息的最小示例。
