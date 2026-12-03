# Chapter 015: Contact Elements in Abaqus/Standard / Tube-to-Tube Contact Elements

> 来源：Abaqus Interactions Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Tube-to-Tube Contact Elements、Tube-to-Tube Contact Element Library

## 核心要点
本章是 ITT 管-管接触单元的参考：内管-外管或两平行管外表面间的 finite-sliding 接触，配合 slide line 使用。油井下管（drill rod、J-tube）、导管插入等管类相对滑动问题查本章。

## 关键概念
- **ITT 元素**：单节点元素；ITT21 配 2D beam/pipe/truss、ITT31 配 3D。属 slide line 类元素：假设两管相对运动主要沿一管轴线（管轴相对转角小）；不考虑管截面变形。
- **径向 clearance**：内管-外管给正值（=外管内半径−内管外半径）；外表面接触给负值（绝对值=两管外半径之和）。
- **Slide line 归属**：内-外管接触一般放在外管上；若内管更刚则放内管。外表面接触放更刚的管（材料/半径不同）或网格更粗的管（相同时）。
- **Slide line 定义**：直接给连续节点序列（顺序定义第一切向 t1；必须线性段），或给首/末节点号+增量自动生成；可平滑段间切向不连续以改善收敛（同 ch009 的 main 面平滑机制）。
- **局部基**：t1=slide line 节点序列方向；n=slide line 指向 ITT 节点的法向；ITT31 另有 t2=n×t1；局部基随 slide line 轴转动。
- **默认机械模型**：hard、无摩擦；可指派非默认表面相互作用模型（清单在提取文本中缺失）。

## 输出（Element output）
- S11：两管间力的法向分量；S12：平行第二（外）管轴的剪力；S13：垂直接触方向与第二管轴的剪力（仅 ITT31）。
- E11：垂直第二管中心线切向的面过盈；E12：平行第二管轴的累积相对切向运动；E13：垂直方向累积相对运动（仅 ITT31）。
- 无 element-based loading。

## 常见误区
- **忘配 slide line**：ITT 元素集必须显式关联到某 slide line，且必须配几何 section 属性。
- **管截面变形需求**：ITT 不考虑截面变形，需要时改面接触（ch003 general contact 的 beam 接触面表示）。
- **外接触 clearance 符号**：负值且绝对值=半径和，符号错即模型错。

## 要点速记
1. 2D 用 ITT21、3D 用 ITT31；元素由单节点定义，成批放在一根管的节点上。
2. slide line 放对管：内-外管放外管（内管更刚除外），外接触放刚/粗者。
3. 长 slide line 用生成方式并启用平滑。

## 关联
- **ch013**：接触单元选型。
- **ch014**：GAPCYL（两点式管-管接触的简化替代）。
- **ch009**：slide line 平滑；**ch007**：机械相互作用模型。
- **外部概念**：J-tube 拉管分析、导管-血管相互作用。
