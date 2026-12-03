---
name: abaqus-2026-benchmarks
description: 'Abaqus 2026 基准算例（NAFEMS 等考核算例与误差水平），验证建模方法/单元选型时用'
---

<!-- argument-hint: [主题、术语或章节号，如 ch001] -->

# Abaqus Benchmarks Guide（Abaqus 2026）知识库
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
| [ch001](chapters/ch001-preface-whats-new.md) | 前言与更新说明 |
| [ch002](chapters/ch002-static-stress-displacement.md) | Analysis Tests / Static stress/displacement analysis |
| [ch003](chapters/ch003-buckling-analysis.md) | Analysis Tests / Buckling analysis |
| [ch004](chapters/ch004-dynamic-stress-displacement.md) | Analysis Tests / Dynamic stress/displacement analysis |
| [ch005](chapters/ch005-mode-based-dynamic-analysis.md) | Analysis Tests / Mode-based dynamic analysis |
| [ch006](chapters/ch006-steady-state-transport.md) | Analysis Tests / Steady-state transport analysis |
| [ch007](chapters/ch007-heat-transfer-thermal-stress.md) | Analysis Tests / Heat transfer and thermal-stress analysis |
| [ch008](chapters/ch008-eulerian-analysis.md) | Analysis Tests / Eulerian analysis |
| [ch009](chapters/ch009-electromagnetic-analysis.md) | Analysis Tests / Electromagnetic analysis |
| [ch010](chapters/ch010-pore-fluid-flow-stress.md) | Analysis Tests / Coupled pore fluid flow and stress analysis |
| [ch011](chapters/ch011-substructures-mass-diffusion.md) | Analysis Tests / Substructures and mass diffusion analysis |
| [ch012](chapters/ch012-acoustic-analysis.md) | Analysis Tests / Acoustic analysis |
| [ch013](chapters/ch013-adaptivity-analysis.md) | Analysis Tests / Adaptivity analysis |
| [ch014](chapters/ch014-abaqus-aqua-analysis.md) | Analysis Tests / Abaqus/Aqua analysis |
| [ch015](chapters/ch015-underwater-shock-analysis.md) | Analysis Tests / Underwater shock analysis |
| [ch016](chapters/ch016-soils-analysis.md) | Analysis Tests / Soils analysis |
| [ch017](chapters/ch017-fracture-mechanics.md) | Analysis Tests / Fracture mechanics |
| [ch018](chapters/ch018-design-sensitivity-analysis.md) | Analysis Tests / Design sensitivity analysis |
| [ch019](chapters/ch019-xfem-discontinuities.md) | Analysis Tests / Modeling discontinuities using XFEM |
| [ch020](chapters/ch020-continuum-elements.md) | Element Tests / Continuum elements |
| [ch021](chapters/ch021-infinite-elements.md) | Element Tests / Infinite elements |
| [ch022](chapters/ch022-structural-elements.md) | Element Tests / Structural elements |
| [ch023](chapters/ch023-connector-elements.md) | Element Tests / Connector elements |
| [ch024](chapters/ch024-special-purpose-elements.md) | Element Tests / Special-purpose elements |
| [ch025](chapters/ch025-elasticity.md) | Material Tests / Elasticity |
| [ch026](chapters/ch026-plasticity-and-creep.md) | Material Tests / Plasticity and creep |
| [ch027](chapters/ch027-nafems-linear-elastic-tests.md) | NAFEMS Benchmarks / Standard benchmarks: linear elastic tests |
| [ch028](chapters/ch028-nafems-linear-thermoelastic-tests.md) | NAFEMS Benchmarks / Standard benchmarks: linear thermoelastic tests |
| [ch029](chapters/ch029-nafems-free-vibration-tests.md) | NAFEMS Benchmarks / Standard benchmarks: free vibration tests |
| [ch030](chapters/ch030-nafems-forced-vibration-benchmarks.md) | NAFEMS Benchmarks / Proposed forced vibration benchmarks |
| [ch031](chapters/ch031-nafems-nonlinear-benchmarks.md) | NAFEMS Benchmarks / Proposed nonlinear benchmarks |
| [ch032](chapters/ch032-nafems-2d-lefm-tests.md) | NAFEMS Benchmarks / Two-dimensional test cases in linear elastic fracture mechanics |
| [ch033](chapters/ch033-nafems-creep-fundamental-tests-p1.md) | NAFEMS Benchmarks / Fundamental tests of creep behavior（1/2） |
| [ch034](chapters/ch034-nafems-creep-fundamental-tests-p2.md) | NAFEMS Benchmarks / Fundamental tests of creep behavior（2/2） |
| [ch035](chapters/ch035-nafems-composite-tests.md) | NAFEMS Benchmarks / Composite tests |
| [ch036](chapters/ch036-nafems-geometric-nonlinear-tests.md) | NAFEMS Benchmarks / Geometric nonlinear tests |
| [ch037](chapters/ch037-product-index.md) | Product Index |

## 范围与限制

本 skill 只覆盖本分册内容，为提炼总结而非原文；精确语法/签名/参数以原文档（`D:\Program Files\Dassault Systemes\SIMULIA2026doc\English\`）为准。官方示例脚本部分为 Python 2 旧语法，章节按原文保留，Abaqus 2026 实为 Python 3，用时须改写。
