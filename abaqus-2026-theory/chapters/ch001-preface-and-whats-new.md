# Chapter 001: 前言与更新说明

> 来源：Abaqus Theory Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus Theory Guide（overview）、What's New

## 核心要点
本章是 Theory Guide 的总览页与版本更新记录：说明手册的定位、内容组织与适用产品；速查用途是确认本手册覆盖哪些理论主题、当前版本（2026 GA）有无新增理论内容。

## 关键概念
- **Abaqus Theory Guide**：定义 Abaqus 中那些不在标准力学/结构/有限元教科书中、但 Abaqus 用户熟知的理论的手册；是 Abaqus 文档集合的一部分。
- **参考文档兼教程双重定位**：手册旨在作为 reference document 定义代码中可用的内容，同时写作方式允许作为入门教程阅读；对塑性理论、壳理论、有限变形、多孔介质分析等不熟悉的主题，读者应进一步查阅教科书与文献。
- **产品适用性标注**：多数章节同时适用于 Abaqus/Standard 与 Abaqus/Explicit，但部分章节仅适用于其一（如 Procedures 章中仅显式动力积分一节适用于 Abaqus/Explicit），每节都注明适用产品。
- **EPRI 报告**：Abaqus 不提供非 Abaqus 出版物论文的拷贝；EPRI 报告可向 Research Reports Center (RRC) 索取。

## 命令与 API
本章无命令或 API。理论手册本身不含 keyword 级语法（语法见 Abaqus Keywords Guide / Analysis User's Guide）。

## 手册内容结构（对应后续章节）
| 部分 | 内容 | 对应章节文件 |
| --- | --- | --- |
| Introduction and Basic Equations | 记号约定、旋转/应力/平衡等运动学与力学基本概念、非线性有限元基本方程 | ch002 |
| Procedures | 各分析过程：非线性静力、动力学、特征值提取等 | ch003–ch005 |
| Elements | 单元公式（实体、梁、壳、特殊单元） | ch006–ch007 |
| Mechanical Constitutive Theories | 力学本构理论（塑性、超弹性、黏弹性、混凝土等） | ch008–ch009 |
| Interface Modeling | Abaqus/Standard 接触/相互作用公式的核心方面 | ch010 |
| Loading and Constraints | 复杂载荷类型与多点约束（MPC）的公式 | ch011 |
| Product Index | 按产品（Standard/Explicit/CAE/Aqua/Design）索引 | ch012 |

## 版本更新记录（What's New）
| 版本 | 时间 | 理论手册变更 |
| --- | --- | --- |
| 2026 GA | 2025-11 | 无增强（no enhancements） |
| 2025 FD01–FD04、2025 GA | 2024-11 至 2025-08 | 无理论内容增强；FD01 起 PDF 版手册随每个 HTML 版本同步更新（此前仅 GA 更新、须从 Dassault Systèmes Knowledge Base 下载） |
| 2024 FD01 | 2024-02 | Coupled Acoustic-Structural Medium Analysis：补充声学分析中二级输出量（secondary output quantities）的理论讨论 |
| 2024 GA 及 2024 其余 FD | 2023-11 起 | 无增强 |

## 常见误区
- **把 Theory Guide 当作语法手册**：它只定义理论，不给出 keyword 用法；建模语法须查 Analysis User's Guide。
- **假设所有理论节都适用于两个求解器**：每节开头的产品标注必须核对，例如显式积分仅属 Abaqus/Explicit。
- **期望手册完备覆盖理论背景**：手册自述"far from comprehensive"，深入背景须自行查阅其所列参考文献。

## 要点速记
1. 用本手册查"Abaqus 用了什么理论"，不要用它查"怎么写输入文件"。
2. 阅读任何一节前先确认其标注的适用产品（Standard/Explicit）。
3. 2026 GA 版理论手册无新增内容；最近一次实质更新是 2024 FD01 的声-结构耦合二级输出量讨论。
4. 手册末尾的 References 是深入学习的起点入口。
5. PDF 版可从各手册 overview 页直接下载，且自 2025 FD01 起随版本同步更新。

## 关联
- **ch002**：手册正文起点，记号与基本方程是理解全册的前提。
- **ch003–ch005**：Procedures 各分析过程的理论。
- **外部概念**：Abaqus Analysis User's Guide（语法与建模）、Abaqus Keywords Guide（keyword 参考）。
