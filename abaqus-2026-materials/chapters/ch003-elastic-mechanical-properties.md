# Chapter 003: Elastic Mechanical Properties

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Elastic Behavior

## 核心要点
弹性行为总览页：给出 Abaqus 各弹性模型的适用应变范围判据与选型原则。决定"该用线弹性、多孔弹性、超弹性还是 fabric 模型"时查阅本章。

## 关键概念
- **弹性应变上限 5%**：除超弹性（hyperelasticity）与 fabric 模型外，所有弹性模型都假设应力远小于切线模量，即弹性应变必须小（<5%）。
- **总应变可任意大**：只要材料定义中包含非弹性响应（如 metal plasticity），总应变不受 5% 限制——限制只针对弹性部分。
- **大弹性应变的正确模型**：纯大弹性应变应使用 fabric 模型（机织物）、hyperelastic 模型（橡胶类）或 foam hyperelasticity 模型（弹性泡沫）——它们是仅有的能在弹性大应变下给出真实预测的模型。
- **收敛限制**：Abaqus/Standard 中 linear elastic、porous elastic、hypoelastic 模型在应力达到弹性模量的 50% 以上时收敛性差；实际上此时模型本身已无效，故限制不严重。
- **热应变**：任何 elasticity 或 fabric 模型都可叠加 thermal expansion 引入热应变。

## 命令与 API
本章为概念性总览页，无新增 keyword；弹性模型选型涉及：
- `*ELASTIC`（线弹性/多孔弹性等，见 ch004）
- hyperelastic / hyperfoam / anisotropic hyperelastic（见 ch005）
- fabric 材料（见 ch011 Fabric Material Behavior）
- `*EXPANSION`（热膨胀，见 ch021）

## 参考表

| 情形 | 应选模型 |
| --- | --- |
| 弹性应变 <5%，总应变可大（含塑性） | linear elastic（或 Standard 的 porous elasticity） |
| 纯大弹性应变（橡胶类） | hyperelastic |
| 弹性泡沫大应变 | hyperfoam |
| 机织物大应变 | fabric model |
| 大应变纯弹性但要避免线弹性误差 | 上述有限应变模型，勿用线弹性 |

## 常见误区
- **用线弹性算大弹性应变**：即使有限应变问题中弹性应变也应 <5%；大弹性应变必须改用 hyperelastic/fabric 类模型。
- **忽视 50% 模量应力水平的收敛问题**：Standard 中线弹性/多孔弹性/亚弹性在该水平收敛差，且模型已物理无效——应视为建模错误信号。

## 要点速记
1. 记住 5% 弹性应变红线：超过即换超弹性或 fabric 模型。
2. 有塑性时总应变不受限，限的只是弹性部分。
3. 任何弹性模型都可加热膨胀。
4. Standard 下应力接近模量 50% 时警惕收敛恶化。
5. 大弹性应变只有 hyperelastic/hyperfoam/fabric 三类模型预测可信。

## 关联
- **ch004**：线弹性、多孔弹性、亚弹性细节与稳定性条件。
- **ch005**：hyperelastic / hyperfoam / anisotropic hyperelastic。
- **ch011**：fabric 材料行为。
- **ch021**：Thermal Expansion。
