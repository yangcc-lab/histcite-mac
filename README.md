# HistCite Mac

HistCite Mac is a free, open-source macOS app for analyzing citations in Web of Science (WoS) exports. Use it to find papers cited within your collection, inspect the references behind individual citation links, and map how papers connect over time. Importing, organizing and analyzing records happen locally on your Mac.

[**Download HistCite Mac**](https://github.com/yangcc-lab/histcite-mac/releases/latest) · [Get started](#start-in-three-steps) · [Watch the demo](#watch-histcite-mac-in-60-seconds) · [Project website](https://yangcc-lab.github.io/histcite-mac/) · [繁體中文](README.zh-TW.md) · [简体中文安装指南](docs/mac-install.zh-CN.md)

One installer for Apple Silicon and Intel Macs running macOS 13 Ventura or later. [Release history](https://github.com/yangcc-lab/histcite-mac/releases)

![HistCite Mac, an open-source macOS citation analysis app, showing a literature list and a citation graph](docs/images/histcite_mac_cover.png)

HistCite Mac is an independent implementation by `yangcc-lab`. It follows workflows from the original HistCite, developed by Eugene Garfield and collaborators. [Project identity and attribution](docs/project-identity.md)

## Watch HistCite Mac in 60 seconds

The demo shows how to import a WoS text file, sort by local and global citation scores, browse authors, view a citation graph and open record details. It uses 12 fictional records with 31 local citation links and includes English captions.

https://github.com/user-attachments/assets/0c809917-e373-4628-b55f-fc354c1838c0

[Download the MP4](https://github.com/yangcc-lab/histcite-mac/releases/download/v0.3.4/HistCite-Mac-demo-en.mp4) · [English subtitles (SRT)](https://github.com/yangcc-lab/histcite-mac/releases/download/v0.3.4/HistCite-Mac-demo-en.srt)

## Start in three steps

### 1. Download and install

Download the **Universal DMG** from the [latest release](https://github.com/yangcc-lab/histcite-mac/releases/latest). Open it, drag **HistCite Mac** into **Applications**, and launch the app from there.

> **First launch.** macOS may block this unnotarized community build. If that happens, verify that the file came from this project's release page before following Apple's instructions to approve an exception for the app under **System Settings → Privacy & Security → Open Anyway**. [Apple Support](https://support.apple.com/en-us/102445)

### 2. Prepare your Web of Science records

In Web of Science, select **Export → Plain Text File** and set the record content to **Full Record and Cited References**.

Keep the original `.txt` files and your search criteria so you can revisit the scope and source of the analysis.

### 3. Import your collection and start exploring

Choose **File → Open collection…** and select one or more export files. In the records table (Figure 1), sort by **Local Citation Score (LCS)** to find papers cited frequently within the collection. Click a record number to open its abstract, references and bibliographic details.

To try the workflow first, import `demo-wos.txt` from the installer. It contains 12 fictional records for exploring the tables and Graph Maker. [Step-by-step citation analysis tutorial](docs/citation-analysis.md)

**Figure 1**

*Literature Records Grouped by Publication Year*

<p align="center">
  <a href="docs/images/records.png"><img src="docs/images/records.png" width="86%" alt="Read-only literature list grouped by publication year, with citation and reference counts on the right"></a>
</p>

*Note.* This read-only HTML export shows the included practice collection. The local citation score counts citations within the collection. Global Citation Score (GCS) gives the database-wide count. Local Cited References (LCR) counts references matched within the collection, and Cited References (CR) counts all references listed for a record.

## What can you do?

### 1. Use citation indicators to guide further reading

- **LCS** counts the distinct records in the current collection that cite a paper.
- **GCS** is the citation count supplied by WoS at export. It stays fixed after import.

A paper with a high GCS and a low LCS is widely cited in WoS and cited less often within your collection. To see which records cite a paper, open **Citing records** in its details and expand **Match evidence** to check the reference text and how it was matched. [How a reference becomes a citation link](docs/citation-matching.md)

### 2. Examine the composition of your collection

Group records by author, journal, cited reference, word, publication year, document type, language, institution, subdivision or country. Use yearly output to see how publication counts change over time, or open an author or journal group to see its records.

### 3. Follow citation relationships with Graph Maker

Choose **Tools → Graph Maker…** to plot papers by publication year and draw the citation links between them (Figure 2). Follow a path from a later paper to an earlier study, hover over a node for citation information, or click it to open the record. You can adjust the timeline, node size, arrow direction and labels, and merge shared sections of citation links.

**Figure 2**

*Citation Historiograph in Graph Maker*

<p align="center">
  <a href="docs/images/graph.png"><img src="docs/images/graph.png" width="86%" alt="Graph Maker view with publication years and settings on the left and circular paper nodes connected by citation arrows on the right"></a>
</p>

*Note.* Each node is a paper placed by publication year. The arrows in this example point from citing papers to cited papers. Figures 1 and 2 use the same practice collection.

### 4. Organize, correct and merge bibliographic records

Use search, marks and tags to organize records. Correct or complete fields in the working collection and use undo to reverse collection changes.

HistCite Mac merges duplicates when importing `.txt` or `.hci` records and when adding files. The default rules follow observed HistCite behavior and can merge records with different identifiers. Review the incoming record fields in **Tools → Data checks** and compare them with the original exports.

Existing `.hcm` collections reopen as saved. To consolidate duplicates in one of these collections, choose **Tools → Merge duplicates**. You can undo this operation.

### 5. Save your work and export results

| Format | Use |
| --- | --- |
| `.hcm` | Keep a working collection with its records, tags, settings and saved graphs |
| `.hci` | Exchange records in HistCite collection format |
| CSV | Use bibliographic data and citation scores in a spreadsheet or another tool |
| Offline HTML | Share an interactive presentation that opens in a browser |
| SVG, PNG | Include citation graphs in reports or presentations |
| PostScript, DOT, Pajek | Continue working with graphics or network-analysis tools |

### Interpreting the results

The analyses reflect the collection you imported. Search criteria, database coverage, inclusion decisions and missing references affect the citation counts and graph. Counts also depend on publication age and document type.

Use the counts and links to choose papers to read. The context of a citation comes from reading the citing paper and the work it cites.

## Compatibility and validation

HistCite Mac follows workflows from HistCite 12.03.17. Comparisons with the original covered citation scores, analytical groups, duplicate merging and graph layout for specific inputs and settings. [Compatibility and validation record](docs/compatibility.md)

In a separate check, the command-line interface and shared Rust core read two original WoS exports without external cleaning. The run processed **1,217 records and 62,116 cited-reference entries**, identified **954 citation links within the collection** and reported zero ambiguous matches in the default Histcite mode. The native Mac app was tested separately. [Direct-import check and its limits](docs/compatibility.md#direct-import-check)

[![Security checks](https://github.com/yangcc-lab/histcite-mac/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/yangcc-lab/histcite-mac/actions/workflows/security.yml) [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/yangcc-lab/histcite-mac/badge)](https://scorecard.dev/viewer/?uri=github.com/yangcc-lab/histcite-mac)

The badges report automated checks and repository practices. The security review describes the checks' scope and known limitations, including the legacy Graphviz engine. [Security review](docs/security-review.md)

For HistCite versions, WoS export guides and published citation maps, see the [HistCite resource collection](docs/histcite_resources.md) in Traditional Chinese.

## Frequently asked questions

### Is there a Mac version of HistCite?

Yes. This independent implementation runs directly on macOS. Instructions for Wine, CrossOver or a Windows virtual machine apply to the Windows editions of HistCite. [Mac installation and first launch](#1-download-and-install)

### Which input formats are supported?

- **Web of Science tagged text files** (`.txt`)
- **HistCite collections** (`.hci`)
- **HistCite Mac working collections** (`.hcm`)

Native Scopus exports and general Excel files require conversion to the WoS tagged text structure. When the records are available in WoS, export them with the [settings above](#2-prepare-your-web-of-science-records).

### Is my literature collection uploaded to a server?

Imports, editing and analysis stay on your Mac. Edits affect the working collection and preserve the original files. Selecting a DOI or WoS link opens the corresponding website in your browser.

### Can I continue my analysis later?

Choose **File → Save as…** and save an `.hcm` file to keep your records, tags, settings and graphs. The app also restores your last working collection on launch.

For projects with multiple rounds of cleaning or revision, save a copy at each milestone so you can compare stages of the analysis.

### Is HistCite Mac the original HistCite?

The original HistCite used WoS exports to produce citation rankings and chronological citation maps. HistCite Mac follows those workflows with a Rust core and a Mac app developed separately from the original team and codebase. [Original HistCite guide](https://garfield.library.upenn.edu/histcomp/guide.html) · [Project identity and attribution](docs/project-identity.md)

## Community mentions

[![Listed in Awesome Mac](docs/images/listed-awesome-mac.svg)](https://github.com/jaywcjlove/awesome-mac#readme)

Thank you to [jaywcjlove](https://x.com/jaywcjlove/status/2121782872545837467) for including HistCite Mac in Awesome Mac and sharing the demo.

Thanks also to [RefTools](https://github.com/specter119/RefTools/blob/master/histcite/README.md) and [Awesome Scholarly Data Analysis](https://github.com/napsternxg/awesome-scholarly-data-analysis#readme) for listing the project, and to [绿软下载](https://lvruan.com/app/6675) and [小狼成长实验室](https://ddw2019.com/153/#i-32) for introducing it to their readers.

## Report a problem or contribute

For import, editing or graph problems, [open a GitHub issue](https://github.com/yangcc-lab/histcite-mac/issues) with the following details.

- Your macOS version and Mac chip type
- The input file format and app version
- The steps leading up to the problem
- The error message or a screenshot
- A small example that reproduces the problem

For a problem limited to one collection, try reproducing it with a few records. Share a small fictional example or remove private information before attaching the file.

For source code, tests and build instructions, see the [developer guide](docs/development.md).

## License and third-party components

HistCite Mac's original code uses the [MIT license](LICENSE). Bundled components retain their own licenses.

- **Graphviz 2.2.1:** CPL 1.0
- **The sorting adapter:** BSD-3-Clause

Third-party notices and complete Graphviz source are included in the app. You can also read the [Graphviz and sorting notices](ui/THIRD-PARTY.txt) and [Rust dependency notices](licenses/Rust-dependencies.txt) in this repository.
