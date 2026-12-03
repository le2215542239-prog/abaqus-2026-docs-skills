---
name: abaqus-2026-user-subroutines
description: 'Abaqus 2026 用户子程序指南（UMAT/VUMAT/DLOAD 等接口），写 Fortran 用户子程序时用'
---

<!-- argument-hint: [主题、术语或章节号，如 ch001] -->

# Abaqus User Subroutines Guide（Abaqus 2026）知识库
**来源**：Abaqus 2026 官方文档（本机 SIMULIA2026doc）· **生成**：2026-09-27
**定位**：技术细节速查。精确语法/签名以原文档为准；全局规划与验收以用户项目记忆为准。

## 如何使用

- **无参数** — 加载本页与章节索引
- **按主题** — 提问相关术语，按章节索引定位章节文件后阅读回答
- **按章节** — 说章节号（如 `ch012`）直接加载对应章节
- 章节文件在 `chapters/` 下按需加载，不一次占满上下文

---

## 章节索引

| # | 章节 |
|---|---|
| [ch001](chapters/ch001-preface-and-whats-new.md) | 前言与更新说明（Abaqus User Subroutines Guide / What's New / About User Subroutines and Utilities / About Table Collections / About Event Series） |
| [ch002](chapters/ch002-standard-subroutines-p1.md) | Abaqus/Standard User Subroutines（1/4）——CREEP 至 UCOUPLEDCONSTRESP |
| [ch003](chapters/ch003-standard-subroutines-p2.md) | Abaqus/Standard User Subroutines（2/4）——UCREEPNETWORK 至 UFLUIDCONNECTORLOSS |
| [ch004](chapters/ch004-standard-subroutines-p3.md) | Abaqus/Standard User Subroutines（3/4）——UFLUIDCONNECTORVALVE 至 USETTLING |
| [ch005](chapters/ch005-standard-subroutines-p4.md) | Abaqus/Standard User Subroutines（4/4） |
| [ch006](chapters/ch006-explicit-subroutines-p1.md) | Abaqus/Explicit User Subroutines（1/2） |
| [ch007](chapters/ch007-explicit-subroutines-p2.md) | Abaqus/Explicit User Subroutines（2/2） |
| [ch008](chapters/ch008-utility-execution.md) | General Utility Routines / Execution |
| [ch009](chapters/ch009-utility-model-data.md) | General Utility Routines / Model Data（模型数据通用工具例程） |
| [ch010](chapters/ch010-utility-history-data.md) | General Utility Routines / History Data（历史数据通用工具例程） |
| [ch011](chapters/ch011-utility-element-data.md) | General Utility Routines / Element Data（单元数据通用工具例程） |
| [ch012](chapters/ch012-utility-node-data.md) | General Utility Routines / Node Data（节点数据通用工具例程） |
| [ch013](chapters/ch013-utility-material-point-standard.md) | General Utility Routines / Obtaining Material Point Data in Abaqus/Standard |
| [ch014](chapters/ch014-utility-material-point-explicit.md) | General Utility Routines / Obtaining Material Point Data in Abaqus/Explicit |
| [ch015](chapters/ch015-toolpath-mesh-utilities.md) | Toolpath-Mesh Intersection Utility Routines |
| [ch016](chapters/ch016-index.md) | Index |

## 范围与限制

本 skill 只覆盖本分册内容，为提炼总结而非原文；精确语法/签名/参数以原文档（`D:\Program Files\Dassault Systemes\SIMULIA2026doc\English\`）为准。官方示例脚本部分为 Python 2 旧语法，章节按原文保留，Abaqus 2026 实为 Python 3，用时须改写。
