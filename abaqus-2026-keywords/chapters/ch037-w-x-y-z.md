# Chapter 037: W, X, Y, Z

> 来源：Abaqus Keywords Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：*WAVE, *WEAR SURFACE PROPERTIES, *WIND

## 核心要点
本章覆盖 W–Z 段，只有三个 keyword：Abaqus/Aqua 的波浪（*WAVE）与风（*WIND）环境载荷定义，以及接触磨损的 *WEAR SURFACE PROPERTIES。做海洋工程（立管、平台）水动力载荷或接触磨损仿真时查本章。

## 关键概念
- ***WAVE**（Abaqus/Aqua）：重力波理论选择——Stokes 五阶 / Airy 线性 / 网格化数据 / 用户子程序。
- ***WIND**（Abaqus/Aqua）：风速剖面（幂律）定义。
- ***WEAR SURFACE PROPERTIES**：接触面 Archard 磨损系数（可随磨损距离、接触压力、温度、场变量变化）。
- **波-流-结构耦合**：*WAVE/*WIND 与 *AQUA（洋流）共同构成 Abaqus/Aqua 环境载荷。

## 命令与 API

### *WAVE（Abaqus/Aqua，Model data）
| 参数 | 适用 | 含义 |
|---|---|---|
| TYPE | 全部 | STOKES（默认，五阶波）/ AIRY（线性波）/ GRIDDED（仅 Standard，网格化波数据）/ USER（UWAVE/VWAVE 子程序） |
| INPUT | 全部 | 数据行放入外部输入文件 |
| WAVE PERIOD | AIRY | 数据行第二项给周期 T 而非波长 λ |
| DATA FILE | GRIDDED 必需 | 二进制顺序文件（格式见 Abaqus/Aqua Analysis） |
| MINIMUM | GRIDDED | 低于该高程结构视为全时浸没，不再检测自由面穿透 |
| QUADRATIC | GRIDDED | 网格点间二次插值（默认线性） |
| STOCHASTIC | USER（Standard） | 随机波分析；值为随机数种子（默认 0.0），传入 UWAVE |
| PROPERTIES / DEPVAR | USER（Explicit） | VWAVE 属性常数个数 NPROPS / 状态变量个数 NSTATEVAR（存储在载荷单元节点上，每步初清零，须在子程序中更新） |

数据行：
- TYPE=STOKES（单行）：`波高 H, 周期 T, 相位角(度), 传播方向余弦 d（三维给 x,y；二维只 x，±1 表方向）`。
- TYPE=AIRY（每个波列一行）：`分量振幅, 波长 λ(默认)或周期 T(配 WAVE PERIOD), 相位角(度), x 向余弦, y 向余弦(二维省略)`；多行叠加成多波列。
- TYPE=GRIDDED（单行）：`波数据网格原点 x,y,z + 网格局部 x 轴与全局 x/y 轴方向余弦（二维 ±1 与 0）`。
- TYPE=USER（Standard 随机波）：每行 `频率(周期/时间), 波幅`，构成波谱传入 UWAVE。
- TYPE=USER（Explicit）：每行≤8 个属性值，传入 VWAVE 的 PROPS 数组。

### *WIND（Abaqus/Aqua，Model data；无参数）
单行数据：`空气密度 ρa, 风剖面参考高度, 局部 x 向速度常数(默认1.0), 局部 y 向速度常数(默认1.0), 风局部 x 轴 x 向余弦, y 向余弦(二维省略), 幂律指数 α(默认1/7)`。

### *WEAR SURFACE PROPERTIES（Standard/Explicit，Model data，Assembly 级）
- UNITLESS WEAR COEF=YES/NO（默认 NO，磨损系数量纲为应力⁻¹）：选 YES 时必须给 REFERENCE STRESS=磨损面材料硬度。
- FRIC COEF DEPENDENT=YES/NO（默认 NO）：Archard 磨损方程是否显式依赖摩擦系数。
- DEPENDENCIES=n：除磨损距离/接触压力/温度外的场变量个数。
- 数据行：`磨损系数 k（或按方程形式取 k/H 等变体）, 磨损距离 W(省略=无关), 接触压力 p(省略=无关), 表面温度 T(省略=无关), 场变量…（每行至多4个，DEPENDENCIES>4 续行每行8个）`。
- 使用方式：先 *SURFACE PROPERTY 命名，紧跟本选项，再由 *SURFACE PROPERTY ASSIGNMENT, PROPERTY=WEAR 指派到面。

## 代码示例
```text
** Stokes 五阶波：波高 12 m、周期 10 s、沿 +x 传播
*WAVE, TYPE=STOKES
 12.0, 10.0, 0.0, 1.0, 0.0

** 风剖面（幂律 1/7，参考高度 10 m）
*WIND
 1.2, 10.0, 1.0, 1.0, 1.0, 0.0, 0.142857

** Archard 磨损（无量纲系数 + 硬度参考应力）
*SURFACE PROPERTY, NAME=WEARPROP
*WEAR SURFACE PROPERTIES, UNITLESS WEAR COEF=YES, REFERENCE STRESS=2.5E9
 1.0E-4, 0.0, 0.0, 20.
```
- **说明**：波浪/风数据行格式；磨损三件套写法（*SURFACE PROPERTY → *WEAR SURFACE PROPERTIES → *SURFACE PROPERTY ASSIGNMENT）。

## 常见误区
- **GRIDDED 在 Explicit 中用**：TYPE=GRIDDED 仅 Abaqus/Standard。
- **AIRY 波忘记 WAVE PERIOD 语义**：不写时第二项是波长，写了才是周期，量纲错结果全错。
- **UNITLESS WEAR COEF=YES 漏 REFERENCE STRESS**：必需，否则输入错误。
- **磨损数据列顺序错位**：W、p、T 可省略但位置必须保留（逗号占位），省略表示系数与该量无关。
- **VWAVE 状态变量忘更新**：DEPVAR>0 时必须在子程序中更新 STATEVAR，否则恒为零。

## 要点速记
1. 常规海况用 TYPE=STOKES 单行即可；多波列叠加用 AIRY 逐行。
2. 实测/外部波场用 TYPE=GRIDDED + DATA FILE 二进制网格文件。
3. 自定义波理论：Standard 走 UWAVE（随机波配 STOCHASTIC 种子），Explicit 走 VWAVE（PROPS/DEPVAR）。
4. 风载与波浪/洋流（*AQUA）分开定义，按需叠加。
5. 接触磨损 = *SURFACE PROPERTY + *WEAR SURFACE PROPERTIES + PROPERTY=WEAR 指派，系数可按 W/p/T 制表。

## 关联
- **ch002**：*AQUA（洋流定义，与 *WAVE/*WIND 同属 Aqua 环境载荷）。
- **ch032**：*SURFACE PROPERTY、*SURFACE PROPERTY ASSIGNMENT（磨损指派链路）。
- **外部概念**：Stokes 五阶波理论、Airy 波、Archard 磨损方程、海洋工程水动力。
