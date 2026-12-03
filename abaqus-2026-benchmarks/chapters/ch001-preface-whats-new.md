# Chapter 001: 前言与更新说明

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus Benchmarks Guide（overview）、What's New

## 核心要点
本章说明 Benchmarks Guide 在三套例题文档中的定位、如何用 `abaqus fetch` 获取输入文件，以及 2026 GA 到 2024 GA 各版本的更新记录。查"某个 benchmark 属于哪套文档 / 输入文件从哪取 / 新版加了哪些算例"时用本章。

## 关键概念
- **Abaqus Benchmarks Guide**：收录由外部机构（如 NAFEMS）定义的 benchmark 问题，用于证明软件对外部基准的精度与收敛性；每个 Abaqus 版本的发布资格审查（qualification process）都会运行并验证本指南全部算例。
- **Abaqus Example Problems Guide**：收录更复杂的多物理场工作示例，用于学习如何建立非平凡仿真。
- **Abaqus Verification Guide**：收录大量针对代码内部选项的数值验证测试，验证数值模型实现是否给出预期结果。
- **abaqus fetch**：官方命令行工具，从安装附带的压缩归档中提取 benchmark 输入文件（.inp）、参数化研究脚本（.psf）和用户子程序（.f）。
- **findkeyword**：查询工具，按用户指定关键字搜索 input files，定位含特定 keyword 的算例文件。

## 命令与 API
| 命令 | 用法 |
| --- | --- |
| `abaqus fetch job=<file>` | 提取指定输入文件，例如 `abaqus fetch job=barrelvault_s8r5_reg22.inp` |
| `abaqus fetch job=<basename>` | 省略扩展名时提取该问题的全部文件（.inp/.psf/.f 等） |
| `findkeyword` | 按关键字检索问题数据库中的 input files（详见 Querying the Keyword/Problem Database） |

## 代码示例
```text
# 提取单个 benchmark 输入文件
abaqus fetch job=barrelvault_s8r5_reg22.inp

# 提取某个问题的全部相关文件（省略扩展名）
abaqus fetch job=barrelvault_s8r5_reg22
```
- **说明**：benchmark 的输入文件随 Abaqus 安装一起以压缩归档形式发布，必须经 `abaqus fetch` 解出后再运行。

## 版本更新记录（What's New）
| 版本 | 时间 | 主要变化 |
| --- | --- | --- |
| 2026 GA | 2025-11 | 新增算例：改进紧凑拉伸试样中的疲劳寿命与裂纹路径预测（Fatigue Life and Crack Path Predictions in Modified Compact Tension Specimens），验证 Abaqus/Standard 中 fatigue crack growth 与 adaptive remeshing 工作流 |
| 2025 FD04/FD03/FD02 | 2025 各月 | 无增强 |
| 2025 FD01 | 2025-01 | 各指南提供 PDF 下载；自该版起 PDF 随每次 HTML 版本更新（此前仅 GA 版更新、经 Knowledge Base 下载） |
| 2025 GA | 2024-11 | 无增强 |
| 2024 FD04 | 2024-08 | 无增强 |
| 2024 FD03 | 2024-06 | 新增两类验证：① fatigue crack growth 分别用传统 node-based submodeling 与 field import–based submodeling 两种方法分析单边缺口纯 II 型循环疲劳裂纹，两种方法裂纹轮廓结果一致（关联 XFEM 单边缺口算例）；② 低密度泡沫配合 Eulerian elements 与 ALE adaptive meshing（Abaqus/Explicit） |
| 2024 FD02/FD01、2024 GA | 2024 | 无增强 |

## 常见误区
- **直接照抄文档中的图形结果进行复现**：复现某些问题的图形化结果前，可能需要修改 step time、display options、output requests、solver precision、output frequency 等选项，文档结果并非默认设置一键可得。
- **在安装目录中直接找 .inp 文件**：输入文件打包在压缩归档内，必须用 `abaqus fetch` 提取，不要直接翻安装目录。

## 要点速记
1. 区分三套例题文档：Benchmarks（外部基准考核）、Example Problems（复杂物理场教学）、Verification（代码选项数值验证）。
2. 用 `abaqus fetch job=<文件名>` 取输入文件；省扩展名取整组。
3. 用 `findkeyword` 按 keyword 反查含该选项的算例。
4. 每个 Abaqus 版本发布前都会重跑 Benchmarks Guide 全部算例做资格验证。
5. 2026 GA 新增重点是 adaptive remeshing 的疲劳裂纹扩展验证。

## 关联
- **ch017**：断裂力学章节，含疲劳寿命与裂纹路径预测算例（2026 GA 新增内容对应页）。
- **ch019**：XFEM 裂纹扩展，2024 FD03 的 field import submodeling 验证与之关联。
- **外部概念**：NAFEMS benchmark 体系；abaqus fetch / findkeyword 工具（见 Abaqus Analysis User's Guide 的 Fetching Sample Input Files 与 Querying the Keyword/Problem Database）。
