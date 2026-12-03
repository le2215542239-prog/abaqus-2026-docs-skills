# Chapter 005: Continuum Elements / Warping Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Warping Elements、Warping Element Library

## 核心要点
翘曲单元是特殊用途单元，用于离散梁截面的二维模型：在 Abaqus/Standard 中计算截面出平面（及可选面内）翘曲位移与截面刚度/质量特性，供后续 Standard 或 Explicit 的梁分析使用。截面非标准或多材料的类梁结构（船体 whipping 分析、翼型旋翼叶片/机翼、层合 I 梁）必用。

## 关键概念
- **二维截面模型**：对梁横截面建二维网格，先用 Standard 算翘曲，再把截面特性传给梁单元模型。
- **出平面翘曲**：1-DOF 单元只算出平面翘曲位移。
- **自由翘曲（free warping）**：3-DOF 的 `WARPF*` 单元同时解面内与出平面翘曲，且不受约束。
- **典型应用**：船体截面 whipping 分析；翼形转子叶片/机翼的梁模型；层合 I 梁；任意非标准/多材料截面的类梁结构。

## 单元库
| 单元 | 节点/插值 | Active DOF | 说明 |
| --- | --- | --- | --- |
| `WARP2D3` | 3 节点线性 | 3（出平面翘曲位移） | 1-DOF |
| `WARP2D4` | 4 节点双线性 | 3 | 1-DOF |
| `WARPF2D3` | 3 节点线性 | 1,2（面内翘曲）,3（出平面） | 自由翘曲 |
| `WARPF2D4` | 4 节点双线性 | 1,2,3 | 自由翘曲 |
| `WARPF2D6` | 6 节点二次 | 1,2,3 | 自由翘曲 |
| `WARPF2D8` | 8 节点二次 | 1,2,3 | 自由翘曲 |

均无 Additional Solution Variables。

## 常见误区
- **把翘曲单元当普通二维实体单元用**：它们只服务于梁截面特性计算，不能用于一般应力分析。
- **只关心出平面翘曲却用 `WARPF*`**：多出 DOF 浪费；反之需面内翘曲时不能用 `WARP2D*`。

## 要点速记
1. 工作流：`WARP*`/`WARPF*` 建截面二维模型（Standard）→ 得截面刚度/质量 → 梁单元分析。
2. 只要出平面翘曲选 `WARP2D3/2D4`；要面内+出平面自由翘曲选 `WARPF2D*`。
3. 非标准/多材料梁截面才需要；标准截面直接用梁截面库（见 ch008）。

## 关联
- **ch008**：梁单元与梁截面——翘曲分析的结果下游。
- **外部概念**：Meshed beam cross-sections（Abaqus/Standard 梁截面能力）。
