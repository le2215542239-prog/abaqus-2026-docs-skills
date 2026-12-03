# Chapter 039: Special-Purpose Elements / Tube Support Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Tube Support Elements、Tube Support Element Library

## 核心要点
ITS 管支撑单元（Abaqus/Standard）模拟换热器/蒸汽发生器中管子与支撑板之间的相互作用（含间隙、接触、摩擦、阻尼），管子本身用梁单元建模。做管束-支撑板接触振动分析时查本章。

## 关键概念
- **ITSUNI**："单向"管支撑单元，始终沿空间固定方向作用。一节点在管轴上（管用梁单元模拟），另一节点位于两平行支撑板之间等距处；支撑板内建于单元定义中。
- **ITSCYL**："圆柱"管支撑单元，模拟圆管与支撑板圆孔的相互作用。一节点在管轴上，另一节点在支撑板圆孔中心；圆孔内建于单元定义。
- **内部机构**：单元由 spring + friction link + dashpot 组成；需定义管直径与孔几何，以及弹簧、摩擦、阻尼各自行为。
- **间隙-接触弹簧**：相对位移从管与孔完全对中（两节点同位）处起算；管与支撑未接触时弹簧不传力；接触后力随管壁变形增长，可线性或非线性。

## 单元库速查
| 项目 | 内容 |
|---|---|
| 单元 | ITSUNI（单向）、ITSCYL（圆柱几何） |
| 节点数 | 2（ITSUNI：管轴 + 两板间等距点；ITSCYL：管轴 + 孔中心） |
| 自由度 | 1–6 |
| 求解器 | Abaqus/Standard |
| 节点坐标 | X, Y, Z 必需 |
| 单元载荷 | 无 |
| 附加解变量 | 无 |

- 输入文件 keyword：`*ITS`，配 `*SPRING`、`*DASHPOT`、`*FRICTION` 定义内部行为。

## 输出
- 弹簧力与阻尼器力以 generalized substress 形式作为 substress 选项输出。
- 相应相对轴向/切向位移通过 "strain" 输出获得；ITSCYL 中 "strain" 分量 E13 无定义。
- 滑移中的相对切向（剪切）位移以 "plastic strain" 分量 PE12、PE13 输出；"equivalent plastic strain" 由两个切向相对位移分量合成（公式见库页面，提取文本中公式符号缺失）。

## 常见误区
- **力矩传递条件遗漏**：管径大于零时摩擦在管节点产生力矩，孔径大于零时在孔节点产生力矩；凡有力矩作用的节点，必须满足相应转动约束条件（文档要求"至少一项"条件成立，具体列表在提取文本中被截断——建模时核对原文 Tube Support Elements 页面）。
- **错放节点**：ITSUNI 第二节点必须在两支撑板间等距处，ITSCYL 第二节点必须在孔中心，否则间隙与接触判定错误。
- **期望大位移跟随**：ITSUNI 方向固定，不随结构转动更新。

## 要点速记
1. 平行平板支撑用 ITSUNI，圆孔支撑板用 ITSCYL。
2. 管子一律用梁单元建模，ITS 只提供支撑界面行为。
3. 用 *SPRING/*FRICTION/*DASHPOT 分别标定三种内部机构。
4. 滑移量读 PE12/PE13；ITSCYL 无 E13 分量。
5. 管/孔直径为零时对应节点不产生摩擦力矩。

## 关联
- **ch008 Beam Elements**：管子建模用梁单元。
- **ch026 Dashpot / ch037 Spring Elements**：ITS 内部机构行为与独立弹簧/阻尼器单元共享定义方式。
- **外部概念**：换热器管束流致振动、间隙-接触非线性、*ITS keyword。
