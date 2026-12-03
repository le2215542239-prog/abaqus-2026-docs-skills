---
name: abaqus-2026-elements
description: 'Abaqus 2026 单元参考（单元库/选型/积分规则），选择单元类型或查单元行为时用'
---

<!-- argument-hint: [主题、术语或章节号，如 ch001] -->

# Abaqus Elements Guide（Abaqus 2026）知识库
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
| [ch001](chapters/ch001-qianyan-yu-gengxin.md) | 前言与更新说明 |
| [ch002](chapters/ch002-introduction.md) | Introduction（单元库总览、维度选择、按分析类型选单元、Section Controls） |
| [ch003](chapters/ch003-general-purpose-continuum-elements.md) | Continuum Elements / General-Purpose Continuum Elements |
| [ch004](chapters/ch004-infinite-elements.md) | Continuum Elements / Infinite Elements |
| [ch005](chapters/ch005-warping-elements.md) | Continuum Elements / Warping Elements |
| [ch006](chapters/ch006-membrane-elements.md) | Structural Elements / Membrane Elements |
| [ch007](chapters/ch007-truss-elements.md) | Structural Elements / Truss Elements |
| [ch008](chapters/ch008-beam-elements.md) | Structural Elements / Beam Elements |
| [ch009](chapters/ch009-frame-elements.md) | Structural Elements / Frame Elements |
| [ch010](chapters/ch010-elbow-elements.md) | Structural Elements / Elbow Elements |
| [ch011](chapters/ch011-shell-elements.md) | Structural Elements / Shell Elements |
| [ch012](chapters/ch012-shear-panel-elements.md) | Structural Elements / Shear Panel Elements |
| [ch013](chapters/ch013-point-mass-elements.md) | Inertial, Rigid, and Capacitance Elements / Point Mass Elements |
| [ch014](chapters/ch014-rotary-inertia-elements.md) | Inertial, Rigid, and Capacitance Elements / Rotary Inertia Elements |
| [ch015](chapters/ch015-rigid-elements.md) | Inertial, Rigid, and Capacitance Elements / Rigid Elements |
| [ch016](chapters/ch016-capacitance-elements.md) | Inertial, Rigid, and Capacitance Elements / Capacitance Elements |
| [ch017](chapters/ch017-connector-elements.md) | Connector Elements / Connector Elements |
| [ch018](chapters/ch018-connection-types.md) | Connector Elements / Connection Types |
| [ch019](chapters/ch019-connection-type-library-p1.md) | Connector Elements / Connection-Type Library（1/2） |
| [ch020](chapters/ch020-connection-type-library-p2.md) | Connector Elements / Connection-Type Library（2/2） |
| [ch021](chapters/ch021-connector-behavior.md) | Connector Elements / Connector Element Behavior |
| [ch022](chapters/ch022-discrete-particle-elements.md) | Particle Elements / Discrete Particle Elements |
| [ch023](chapters/ch023-continuum-particle-elements.md) | Particle Elements / Continuum Particle Elements |
| [ch024](chapters/ch024-acoustic-interface-elements.md) | Special-Purpose Elements / Acoustic Interface Elements |
| [ch025](chapters/ch025-cohesive-elements.md) | Special-Purpose Elements / Cohesive Elements |
| [ch026](chapters/ch026-dashpot-elements.md) | Special-Purpose Elements / Dashpot Elements |
| [ch027](chapters/ch027-distributing-coupling-elements.md) | Special-Purpose Elements / Distributing Coupling Elements |
| [ch028](chapters/ch028-drag-chain-elements.md) | Special-Purpose Elements / Drag Chain Elements |
| [ch029](chapters/ch029-elastic-plastic-joints.md) | Special-Purpose Elements / Elastic-Plastic Joints |
| [ch030](chapters/ch030-eulerian-elements.md) | Special-Purpose Elements / Eulerian Elements |
| [ch031](chapters/ch031-flexible-joint-elements.md) | Special-Purpose Elements / Flexible Joint Elements |
| [ch032](chapters/ch032-fluid-pipe-connector-elements.md) | Special-Purpose Elements / Fluid Pipe Connector Elements |
| [ch033](chapters/ch033-fluid-pipe-elements.md) | Special-Purpose Elements / Fluid Pipe Elements |
| [ch034](chapters/ch034-gasket-elements.md) | Special-Purpose Elements / Gasket Elements |
| [ch035](chapters/ch035-line-spring-elements.md) | Special-Purpose Elements / Line Spring Elements |
| [ch036](chapters/ch036-pipe-soil-elements.md) | Special-Purpose Elements / Pipe-Soil Interaction Elements |
| [ch037](chapters/ch037-spring-elements.md) | Special-Purpose Elements / Spring Elements |
| [ch038](chapters/ch038-surface-elements.md) | Special-Purpose Elements / Surface Elements |
| [ch039](chapters/ch039-tube-support-elements.md) | Special-Purpose Elements / Tube Support Elements |
| [ch040](chapters/ch040-user-defined-elements.md) | Special-Purpose Elements / User-Defined Elements |
| [ch041](chapters/ch041-element-indexes.md) | Element Indexes |

## 范围与限制

本 skill 只覆盖本分册内容，为提炼总结而非原文；精确语法/签名/参数以原文档（`D:\Program Files\Dassault Systemes\SIMULIA2026doc\English\`）为准。官方示例脚本部分为 Python 2 旧语法，章节按原文保留，Abaqus 2026 实为 Python 3，用时须改写。
