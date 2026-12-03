# Chapter 001: 前言与更新说明（Abaqus Keywords Guide）

> 来源：Abaqus Keywords Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus Keywords Guide（总览）、What's New

## 核心要点
本册是 Abaqus/Standard 与 Abaqus/Explicit 全部输入选项（keyword）的完整参考。本章说明如何阅读每个 keyword 条目（Products / Type / Level / Abaqus/CAE 四个字段），以及 2026 GA（2025 年 11 月）相对旧版的 keyword 级变化。写 input 文件前先按这些字段确认 keyword 的适用范围。

## 关键概念
- **Products 字段**：列出支持该 keyword 的产品；标注 Abaqus/CAE 表示在 CAE 界面中至少部分支持，但 CAE 界面不一定暴露全部可选参数。
- **Type 字段**：标明该 keyword 出现在 input 文件的 model data 还是 history data 部分。
- **Level 字段**：当模型以 part instance 装配体方式定义时，标明 keyword 可出现的层级（详见 Assembly Definition）。
- **Abaqus/CAE 字段**：指明在 CAE 中与该 keyword 对应的界面位置。
- **findkeyword 工具**：在随发行版附带的示例 input 文件中搜索某个 keyword 的用法（见 Querying the Keyword/Problem Database）。
- **abaqus fetch 工具**：提取示例 input 文件，例如 `abaqus fetch job=boltpipeflange_3d_cyclsym.inp`。

## 2026 GA 更新要点
| Keyword | 变化 |
|---|---|
| `*ADAPTIVE REMESH` | 新增：激活 Abaqus/Standard 自适应重划分并指定 adaptive remesh domain |
| `*ADAPTIVE REMESH RETAIN` | 新增：指定每次重划分后需重建的网格/网格几何实体 |
| `*CONTACT CONTROLS ASSIGNMENT` | 可为 general contact 内部生成代表梁/管圆截面的表面单元，梁端接触更精确 |
| `*COUPLED THERMAL-ELECTROCHEMICAL` | Abaqus/CAE 的 Step 模块现已支持该选项 |
| `*FATIGUE` | 自适应重划分的疲劳裂纹扩展可在数据行指定裂纹扩展长度与平均单元特征长度之比 |
| `*FRACTURE CRITERION` | Abaqus/Standard 中可与自适应重划分配合指定疲劳裂纹扩展准则 |
| `*PARTICLE GENERATOR MIXTURE` | 可指定 particle species（提取文本在此处截断，细节缺失） |

## 常见误区
- **以为 CAE 支持即全参数支持**：Products 列出 Abaqus/CAE 不代表界面支持该 keyword 的全部可选参数；完整参数以本手册条目为准。
- **忽略 Type/Level 字段**：把 history data keyword 写进 model 段或在错误的装配层级使用，会导致 input 解析失败。

## 要点速记
1. 查任何 keyword 先看 Products / Type / Level / CAE 四个字段。
2. 用 `abaqus fetch job=<name>.inp` 拉取官方示例学用法。
3. 用 findkeyword 在示例库中检索 keyword 的实际写例。
4. 2026 重点新功能：Abaqus/Standard 自适应重划分（`*ADAPTIVE REMESH`）及配套疲劳裂纹扩展增强。

## 关联
- **ch002**：字母 A 段 keyword 全表，含新增的 `*ADAPTIVE REMESH`。
- **ch013**：`*FATIGUE` 条目，配合自适应重划分的裂纹扩展。
- **外部概念**：Abaqus Model Definition、Assembly Definition（决定 Type/Level 含义）。
