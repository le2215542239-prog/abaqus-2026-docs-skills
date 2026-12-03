# Chapter 001: 前言与更新说明

> 来源：Abaqus Execution Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus Execution Guide、What's New、About Execution Procedures

## 核心要点
介绍 Abaqus Execution Guide 的定位、命令行执行约定（Command summary 排版规则）以及 2024–2026 各版本中与执行相关的新特性。查本册任一命令前应先了解这里的语法约定。

## 关键概念
- **Abaqus execution procedure**：Abaqus 的统一执行入口，默认命令名为 `abaqus`；可通过定制改用任意别名（定制方法见 Abaqus Configuration Guide）。
- **Command summary**：每个执行主题页中的命令速览区，左列为命令语法、右列为选项语法；完整命令必须先出现，其后才是选项。
- **多词命令**：如 `abaqus fetch`，必须先输入命令的全部单词，再写任何选项。
- **交互提示**：命令行缺少必需信息时，`abaqus` 过程会逐项提示；不带任何选项输入 `abaqus` 会对所有选项发出提示。

## 命令与 API
本章不含具体执行命令，只定义命令语法的阅读约定（用于本册所有章节）。

## 代码示例
```text
# 命令阅读约定示例（抽象语法）：
abaqus command-word [option=value | -option value] ...
# 例：abaqus fetch job=beam.inp
```
- **说明**：演示多词命令与两种等价选项写法（`option=value` 或 `-option value`）；具体命令见后续章节。

## 参考表
命令语法约定（Conventions）：

| 约定 | 含义 |
| --- | --- |
| 选项粗体显示 | 选项可按任意顺序给出，且可以缩写 |
| 默认选项带下划线（__） | 不显式给出时采用的值 |
| 方括号 `[ ]` | 可选项 |
| 竖线分隔列表 `a | b` | 互斥项，只能选一个 |
| 花括号 `{ }` | 必须从中选择一个值 |
| 斜体项 | 需要用户提供的值 |
| 空格 | 选项之间的分隔符；等号前后不得有空格 |
| 两种等价写法 | `option=value` 或 `-option value` |

## 常见误区
- **在等号两侧加空格**：语法约定明确空格是选项分隔符，等号前后均不得有空格，否则解析出错。
- **选项写在多词命令中间**：如 `abaqus job=x fetch` 不合法，必须先写全 `abaqus fetch` 再写选项。
- **误以为命令名只能是 abaqus**：执行过程可配置为任意别名，脚本/集群环境中应先确认站点实际命令名。

## 要点速记
1. 记住统一入口命令 `abaqus` 可通过环境定制改名，文档示例均以 `abaqus` 为例。
2. 用 `abaqus <命令>` 缺参数时会被逐项提示，可借此探索未知选项。
3. 读任何 Command summary 时先确认默认项（下划线）与互斥项（竖线）。
4. 关注 2025 FD01 起新增的 `output_warnings_level` 环境变量，可抑制输入文件处理器的大量常见警告。
5. 2024 FD04 起 GPGPU 并行按"GPU 总数"而非"每 MPI 进程 GPU 数"指定，写并行脚本时需注意。
6. 每版 What's New 里"no enhancements"的版本无需关注执行行为变化。

## 关联
- **ch002**：各类 abaqus 执行过程（Standard/Explicit/CAE 等）的具体命令语法。
- **ch005/ch006**：翻译器命令；2024–2025 多项更新（LS-DYNA i10 格式、非结构质量等）发生在这里。
- **外部概念**：Abaqus Configuration Guide 中的环境文件（execution procedure 定制入口）。
