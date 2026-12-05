# eda-benchmarks-part2（擺放測資）

[eda-benchmarks](https://github.com/chihyu-wang-tsmc/eda-benchmarks) 拆成兩半後的第二半，內容和 eda-benchmarks 裡的同名資料夾完全相同。總索引在 eda-benchmarks，另一半（繞線測資）在 [eda-benchmarks-part1](https://github.com/chihyu-wang-tsmc/eda-benchmarks-part1)。

| 子資料夾 | 內容 | 下載大小 |
|---|---|---|
| [`ICCAD2004_IBM/`](ICCAD2004_IBM) | ICCAD 2004 IBM-MSwPins 官方原始版 ibm01–18，LEF/DEF 和 Bookshelf 各一包 | 約 104 MB |
| [`ISPD2005_MMS/`](ISPD2005_MMS) | MMS 混合尺寸擺放測資（DREAMPlace 修改版，macro 可移動）16 個設計 | 約 346 MB |
| [`ChiPBench/`](ChiPBench) | ChiPBench NeurIPS 2025 版 20 個設計（NanGate45），BSD-3-Clause | 約 164 MB（原始 2.68 GB） |

每個子資料夾都有自己的 README（來源、下載日期、內容、還原指令）和 `SHA256SUMS`。超過 49 MiB 的檔案切成 `.partNN` 分割檔，先用 `cat` 接回再核對。

最後更新：2026-12-05
