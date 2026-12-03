---
name: abaqus-2026-materials
description: 'Abaqus 2026 材料指南（本构模型/参数/标定），定义材料或选本构模型时用'
---

<!-- argument-hint: [主题、术语或章节号，如 ch001] -->

# Abaqus Materials Guide（Abaqus 2026）知识库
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
| [ch001](chapters/ch001-qian-yan-yu-geng-xin-shuo-ming.md) | 前言与更新说明 |
| [ch002](chapters/ch002-introduction.md) | Introduction |
| [ch003](chapters/ch003-elastic-mechanical-properties.md) | Elastic Mechanical Properties |
| [ch004](chapters/ch004-linear-elasticity.md) | Elastic Mechanical Properties / Linear Elasticity |
| [ch005](chapters/ch005-hyperelasticity.md) | Elastic Mechanical Properties / Hyperelasticity |
| [ch006](chapters/ch006-stress-softening-in-elastomers.md) | Elastic Mechanical Properties / Stress Softening in Elastomers |
| [ch007](chapters/ch007-linear-viscoelasticity.md) | Elastic Mechanical Properties / Linear Viscoelasticity |
| [ch008](chapters/ch008-nonlinear-viscoelasticity.md) | Elastic Mechanical Properties / Nonlinear Viscoelasticity |
| [ch009](chapters/ch009-inelastic-mechanical-properties.md) | Inelastic Mechanical Properties |
| [ch010](chapters/ch010-metal-plasticity.md) | Inelastic Mechanical Properties / Metal Plasticity |
| [ch011](chapters/ch011-other-plasticity-models.md) | Inelastic Mechanical Properties / Other Plasticity Models |
| [ch012](chapters/ch012-concrete.md) | Inelastic Mechanical Properties / Concrete |
| [ch013](chapters/ch013-progressive-damage-and-failure.md) | Progressive Damage and Failure |
| [ch014](chapters/ch014-damage-and-failure-for-ductile-metals.md) | Progressive Damage and Failure / Damage and Failure for Ductile Metals |
| [ch015](chapters/ch015-damage-and-failure-for-fiber-reinforced-composites.md) | Progressive Damage and Failure / Damage and Failure for Fiber-Reinforced Composites |
| [ch016](chapters/ch016-damage-fiber-composites-multiscale.md) | Progressive Damage and Failure / Damage and Failure for Fiber-Reinforced Composites Using Multiscale Modeling |
| [ch017](chapters/ch017-damage-generalized-anisotropic.md) | Progressive Damage and Failure / Generalized Damage and Failure for Anisotropic Materials |
| [ch018](chapters/ch018-damage-low-cycle-fatigue.md) | Progressive Damage and Failure / Damage and Failure for Ductile Materials in Low-Cycle Fatigue Analysis |
| [ch019](chapters/ch019-hydrodynamic-eos.md) | Hydrodynamic Properties |
| [ch020](chapters/ch020-multiscale-mean-field-homogenization.md) | Multiscale Properties |
| [ch021](chapters/ch021-other-mechanical-properties.md) | Other Material Properties / Mechanical Properties |
| [ch022](chapters/ch022-heat-transfer-properties.md) | Other Material Properties / Heat Transfer Properties |
| [ch023](chapters/ch023-mass-diffusion-properties.md) | Other Material Properties / Mass Diffusion Properties |
| [ch024](chapters/ch024-electromagnetic-properties.md) | Other Material Properties / Electromagnetic Properties |
| [ch025](chapters/ch025-pore-fluid-flow-properties.md) | Other Material Properties / Pore Fluid Flow Properties |
| [ch026](chapters/ch026-user-materials.md) | Other Material Properties / User Materials |
| [ch027](chapters/ch027-special-purpose-techniques.md) | Special-Purpose Material Modeling Techniques |
| [ch028](chapters/ch028-parameter-table-type-reference.md) | Special-Purpose Material Modeling Techniques / Parameter Table Type Reference |
| [ch029](chapters/ch029-property-table-type-reference.md) | Special-Purpose Material Modeling Techniques / Property Table Type Reference |

## 范围与限制

本 skill 只覆盖本分册内容，为提炼总结而非原文；精确语法/签名/参数以原文档（`D:\Program Files\Dassault Systemes\SIMULIA2026doc\English\`）为准。官方示例脚本部分为 Python 2 旧语法，章节按原文保留，Abaqus 2026 实为 Python 3，用时须改写。
