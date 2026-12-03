# Chapter 20: Cure Process Simulation

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Modeling the Watts test of adhesives；Prediction of cure-induced spring-in of an angle bracket

## 核心要点

本章演示 Abaqus/Standard 的固化（cure）建模仿真：胶黏剂 Watts 试验（聚合收缩测量）与复合材料角支架的固化回弹（spring-in）预测。核心是固化动力学 + 热-化-力全耦合，适用于胶接结构与热固性复合材料制造工艺设计。

## 关键概念

- **固化动力学（cure kinetics）**：用 Kamal 方程定义固化速率随固化度与温度的变化（`*CURE` 相关定义，系数见参考表）。
- **固化度（degree of cure / conversion）**：0→1 表示从液态到完全固化；胶凝（gelation）后进入橡胶态，玻璃化转变温度 Tg 超过固化温度后进入玻璃态（vitrification）。
- **DiBenedetto 方程**：由固化度计算玻璃化转变温度 Tg。
- **TRS（thermorheologically simple）黏弹性**：时间-温度-固化度叠加原理，移位因子同时依赖温度与固化度；简化移位函数可令橡胶态瞬时完全松弛（10⁻²⁰）、玻璃态无松弛（10³⁵）。
- **切线热膨胀（tangent thermal expansion）**：以切线系数定义热膨胀，可随温度与固化度表格化；也可用用户子程序 `UEXPAN` 实现速率形式热应变。
- **固化收缩（cure shrinkage）**：交联反应引起的永久体积收缩，速率形式建模（cure shrinkage coefficient 0.043）。
- **全耦合温度-位移**：固化放热（heat of reaction）反馈温度场，机械性能依赖温度与固化度。

## 命令与 API

| 用途 | keyword / 单元 / 子程序 |
| --- | --- |
| 固化动力学 | Kamal 模型（Z1、E1/R、m、n、b1 系数） |
| Tg 计算 | DiBenedetto 方程参数 |
| 全耦合步 | `*COUPLED TEMPERATURE-DISPLACEMENT`（固化+冷却），准静态松弛步 |
| 单元 | 胶黏剂近不可压用 `CAX4RHT`；玻璃/黄铜/空气用 `CAX4RT`（轴对称） |
| 黏弹温依 | TRS 移位函数（温度+固化度双依赖），Prony 级数松弛 |
| 热膨胀 | 切线式 `*EXPANSION` 表格定义 或 `UEXPAN` 用户子程序 |
| 固化收缩 | 速率型 cure shrinkage strain 定义 |
| 纤维方向 | 方案一：单向带逐层交替指定 1/2 方向；方案二：单一 woven 材料含两正交 inclusion |

## 代码示例

```text
*STEP
*COUPLED TEMPERATURE-DISPLACEMENT
...                  ! 固化步：外表面 film 加热至 65°C，30 min
*FILM
SurfExt, , 65., 0.035
...
*STEP
*COUPLED TEMPERATURE-DISPLACEMENT   ! 冷却步：sink 降至 22°C
*FILM
SurfExt, , 22., 0.05
...
*STEP
*STATIC              ! 松弛步：卸去热载，残余应力松弛
```
- **说明**：Watts 试验三步法——固化（65°C/30 min）→冷却（22°C/30 min，膜系数略升）→准静态松弛。放热反应导致试样中心温度骤升与固化加速。

## 参考表

| 项目 | Watts 试验（胶黏剂） | 角支架（复合材料） |
| --- | --- | --- |
| 问题类型 | 聚合收缩测量（圆盘试样+玻璃片+黄铜环） | LY5052 环氧 + 55% E-glass 角支架 spring-in |
| 单元 | `CAX4RHT`（胶）/ `CAX4RT`（其余） | 复合材料层合（单向逐层 / woven 两法） |
| 固化模型 | Kamal 方程；初始固化度 0.0018；反应热 3.03×10¹¹ mJ/ton | Kamal + DiBenedetto；固化放热 4.82×10⁵ J/kg |
| 力学模型 | DMA 标定黏弹 + TRS；液态 ν≈0.5，凝胶后 E 剧增 | 线黏弹 + 简化移位函数（橡胶态瞬松/玻璃态无松弛） |
| 热膨胀 | 切线系数随温度/固化度表格化 | 速率式：固化度<0.5 前为零，之后橡胶/玻璃态插值；`UEXPAN` 或切线表格 |
| 结果 | 膜片挠度剖面与实验吻合；放热峰明显 | 固化收缩+热应变+残余应力共同决定脱模后形状畸变 |

## 常见误区

- **忽略放热峰**：交联放热可使试样中心温度骤升并加速固化，温控敏感部件必须模拟该耦合。
- **Prony 级数直接用于固化过程**：必须用 TRS 移位函数把温度与固化度依赖并入，否则松弛行为错误。
- **热膨胀从固化起点计入**：凝胶前（固化度<0.5）热膨胀系数应取零，否则产生虚假应变。
- **液态胶用普通单元**：近不可压液态需 hybrid 单元（`CAX4RHT` 的 H）。

## 要点速记

1. 固化仿真三件套：Kamal 动力学 + TRS 黏弹 + 切线/速率式热膨胀与固化收缩。
2. 用全耦合温度-位移步捕捉放热-固化正反馈。
3. 玻璃化转变用 DiBenedetto 方程由固化度求 Tg。
4. 固化与冷却步分别给定膜系数与 sink 温度，最后加准静态松弛步。
5. 复合材料纤维方向可选逐层单向带或 woven 双 inclusion 两种建模路线。

## 关联

- **ch019**：增材制造同属工艺过程热-力耦合与材料状态演化。
- **ch017**：黏弹性 Prony/TRS 与全耦合温度-位移的基础设置。
- **外部概念**：DMA 测试、Kamal 自催化模型、DiBenedetto 方程、spring-in 补偿设计。

## 提取异常说明

- "Prediction of cure-induced spring-in of an angle bracket" 页面在提取文本中开头即从 "The tool is made of steel" 起，缺章节引言段（提取区间之前的截断所致）；正文技术内容完整。
