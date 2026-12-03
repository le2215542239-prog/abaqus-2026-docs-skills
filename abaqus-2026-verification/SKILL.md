---
name: abaqus-2026-verification
description: 'Abaqus 2026 验证手册（各功能验证算例与结论），验证某功能行为或排查时参考'
---

<!-- argument-hint: [主题、术语或章节号，如 ch001] -->

# Abaqus Verification Guide（Abaqus 2026）知识库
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
| [ch001](chapters/ch001-overview-and-whats-new.md) | 前言与更新说明（Abaqus Verification Guide / What's New） |
| [ch002](chapters/ch002-element-verification.md) | Element Verification（About element verification tests） |
| [ch003](chapters/ch003-eigenvalue-tests.md) | Element Verification / Eigenvalue tests |
| [ch004](chapters/ch004-simple-load-tests-p1.md) | Element Verification / Simple load tests（1/2） |
| [ch005](chapters/ch005-simple-load-tests-p2.md) | Element Verification / Simple load tests（2/2） |
| [ch006](chapters/ch006-element-loading-options.md) | Element Verification / Element loading options |
| [ch007](chapters/ch007-patch-tests.md) | Element Verification / Patch tests |
| [ch008](chapters/ch008-connector-element-verification.md) | Element Verification / Connector element verification |
| [ch009](chapters/ch009-special-purpose-elements.md) | Element Verification / Special-purpose stress/displacement elements |
| [ch010](chapters/ch010-miscellaneous-tests.md) | Element Verification / Miscellaneous tests |
| [ch011](chapters/ch011-mechanical-properties-p1.md) | Material Verification / Mechanical properties（1/2） |
| [ch012](chapters/ch012-mechanical-properties-p2.md) | Material Verification / Mechanical properties（2/2） |
| [ch013](chapters/ch013-thermal-properties.md) | Material Verification / Thermal properties |
| [ch014](chapters/ch014-dynamic-analysis.md) | Analysis Procedures and Techniques / Dynamic analysis |
| [ch015](chapters/ch015-crack-propagation.md) | Analysis Procedures and Techniques / Crack propagation |
| [ch016](chapters/ch016-substructuring.md) | Analysis Procedures and Techniques / Substructuring |
| [ch017](chapters/ch017-additive-manufacturing-process-simulation.md) | Analysis Procedures and Techniques / Additive manufacturing process simulation |
| [ch018](chapters/ch018-electromagnetic-analysis.md) | Analysis Procedures and Techniques / Electromagnetic analysis |
| [ch019](chapters/ch019-coupled-thermal-electrochemical-analysis.md) | Analysis Procedures and Techniques / Coupled thermal-electrochemical analysis |
| [ch020](chapters/ch020-piezoelectric-analysis.md) | Analysis Procedures and Techniques / Piezoelectric analysis |
| [ch021](chapters/ch021-submodeling.md) | Analysis Procedures and Techniques / Submodeling |
| [ch022](chapters/ch022-acoustic-and-shock-analyses.md) | Analysis Procedures and Techniques / Acoustic and shock analyses |
| [ch023](chapters/ch023-model-change.md) | Analysis Procedures and Techniques / Model change |
| [ch024](chapters/ch024-symmetric-model-generation-and-cyclic-symmetry.md) | Analysis Procedures and Techniques / Symmetric model generation and analysis of cyclic symmetry models |
| [ch025](chapters/ch025-abaqus-aqua-analysis.md) | Analysis Procedures and Techniques / Abaqus/Aqua analysis |
| [ch026](chapters/ch026-direct-design-sensitivity-analysis.md) | Analysis Procedures and Techniques / Direct design sensitivity analysis |
| [ch027](chapters/ch027-adjoint-design-sensitivity-analysis.md) | Analysis Procedures and Techniques / Adjoint design sensitivity analysis |
| [ch028](chapters/ch028-transferring-results-between-standard-and-explicit.md) | Analysis Procedures and Techniques / Transferring results between Abaqus/Standard and Abaqus/Explicit |
| [ch029](chapters/ch029-meshed-beam-cross-sections.md) | Analysis Procedures and Techniques / Meshed beam cross-sections |
| [ch030](chapters/ch030-co-simulation.md) | Analysis Procedures and Techniques / Co-simulation |
| [ch031](chapters/ch031-adaptive-remeshing.md) | Analysis Procedures and Techniques / Adaptive remeshing |
| [ch032](chapters/ch032-discrete-particle-methods.md) | Analysis Procedures and Techniques / Discrete particle methods |
| [ch033](chapters/ch033-miscellaneous-procedures.md) | Analysis Procedures and Techniques / Miscellaneous procedures and techniques |
| [ch034](chapters/ch034-constraints.md) | Constraints |
| [ch035](chapters/ch035-rigid-bodies.md) | Constraints / Rigid bodies |
| [ch036](chapters/ch036-constraints-miscellaneous.md) | Constraints / Miscellaneous |
| [ch037](chapters/ch037-contact-engineering-tests.md) | Interactions / Small engineering tests with contact |
| [ch038](chapters/ch038-contact-properties.md) | Interactions / Contact properties |
| [ch039](chapters/ch039-interference-fit.md) | Interactions / Interference fit and specified clearance |
| [ch040](chapters/ch040-contact-formulations.md) | Interactions / Contact formulations |
| [ch041](chapters/ch041-interactions-miscellaneous.md) | Interactions / Miscellaneous |
| [ch042](chapters/ch042-user-subroutines.md) | User Subroutines |
| [ch043](chapters/ch043-user-subroutine-verification-p1.md) | User Subroutines / User subroutine verification（1/3） |
| [ch044](chapters/ch044-user-subroutine-verification-p2.md) | User Subroutines / User subroutine verification（2/3） |
| [ch045](chapters/ch045-user-subroutine-verification-p3.md) | User Subroutines / User subroutine verification（3/3） |
| [ch046](chapters/ch046-misc-modeling-options.md) | Miscellaneous Options / Miscellaneous modeling options |
| [ch047](chapters/ch047-misc-output-options.md) | Miscellaneous Options / Miscellaneous output options |
| [ch048](chapters/ch048-product-index.md) | Product Index |

## 范围与限制

本 skill 只覆盖本分册内容，为提炼总结而非原文；精确语法/签名/参数以原文档（`D:\Program Files\Dassault Systemes\SIMULIA2026doc\English\`）为准。官方示例脚本部分为 Python 2 旧语法，章节按原文保留，Abaqus 2026 实为 Python 3，用时须改写。
