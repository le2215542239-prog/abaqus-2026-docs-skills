# Chapter 022: Particle Elements / Discrete Particle Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Discrete Particle Elements、Discrete Particle Element Library

## 核心要点
离散粒子单元 PD3D 用于离散单元法（DEM），模拟砾石等不连续介质的球形颗粒集合。仅 Abaqus/Explicit 可用。查本章确认截面定义、阻尼与输出。

## 关键概念
- **PD3D**：1 节点球形离散粒子，均匀密度；半径与密度由 `*DISCRETE SECTION` 给出，Abaqus 据此计算质量与转动惯量。
- **粒度分布**：同一 discrete section 内可通过 distribution 名（而非标量）指定半径/密度的逐粒子变化；若只有两三种粒径，用多个 section 更方便。
- **Alpha 阻尼**：可对 PD3D 定义质量/转动惯量比例阻尼，作用于单个粒子相对"地面"的平动/转动速度，与接触阻尼（作用于粒子对相对速度）相互独立。PD3D 没有其他变形单元那样的全局粘性阻尼；少量质量比例阻尼有助于抑制大量接触开闭带来的噪声。

## 命令与 API
- 单元类型：`PD3D`（1-node discrete particle）
- 激活自由度：1, 2, 3, 4, 5, 6
- 节点坐标：X, Y, Z；节点数：1
- 关键字：`*DISCRETE SECTION`
- 载荷：重力载荷（指定方向，幅值以加速度输入）是最常用的分布载荷
- 单元输出：无常规单元输出；可用输出变量为 CNORMF（接触法向合力）与 CSHEARF（摩擦剪切合力）

## 参考表

| 属性 | 值 |
| --- | --- |
| 单元 | PD3D |
| 求解器 | 仅 Abaqus/Explicit |
| 节点数 | 1（球形） |
| 自由度 | 1–6 |
| 输出 | CNORMF、CSHEARF |

## 常见误区
- **指望单元应力应变输出**：PD3D 是 DEM 颗粒，无应力张量输出，只有接触力合力。
- **忘记无全局粘性阻尼**：需要数值稳定时自行加 alpha 阻尼。

## 要点速记
1. DEM 颗粒用 PD3D，截面属性走 `*DISCRETE SECTION`（半径+密度）。
2. 变粒径用 distribution 或多个 section。
3. 接触噪声大时加一点质量比例阻尼。
4. 关注输出只有 CNORMF/CSHEARF。

## 关联
- **ch023**：连续粒子单元 PC3D（SPH）——同为粒子法但模拟连续介质。
- **外部概念**：Discrete Element Method、Distribution Definition。
