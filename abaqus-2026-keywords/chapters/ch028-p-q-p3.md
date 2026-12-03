# Chapter 028: P, Q（3/3）

> 来源：Abaqus Keywords Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：*PRE-TENSION SECTION, *PRINT, *PROBABILITY DENSITY FUNCTION, *PROPERTY TABLE, *PROPERTY TABLE TYPE, *PSD-DEFINITION

## 核心要点
本章是 P–Q 段收尾：螺栓预紧截面、消息/状态文件打印控制、概率密度函数（粒子发生器）、用户自定义属性表，以及随机振动用的 PSD 定义。查预紧建模、.msg/.sta 打印开关、*PSD-DEFINITION 输入格式时看本章。

## 关键概念
- ***PRE-TENSION SECTION**：定义螺栓/紧固件预紧截面，由预紧节点 + 单元或切割面构成（Standard）。
- ***PRINT**：控制 .msg（Standard）与 .sta（Explicit）文件中诊断/状态输出的开关与频率。
- ***PROBABILITY DENSITY FUNCTION**：为离散元粒子发生器定义粒度/属性的概率分布（Explicit）。
- ***PROPERTY TABLE** / ***PROPERTY TABLE TYPE**：用户自定义属性表（配合 *TABLE COLLECTION，供子程序查表）。
- ***PSD-DEFINITION**：定义功率谱密度频率函数，供 *RANDOM RESPONSE 等随机分析引用（Standard）。

## 命令与 API

### *PRE-TENSION SECTION（Model data；Part/Instance/Assembly 级；Standard）
| 参数 | 说明 |
|---|---|
| NODE（必需） | 预紧节点号或节点集名；节点集必须恰好含一个节点 |
| ELEMENT（必需，与 SURFACE 互斥） | 定义预紧截面的一个桁架/梁单元（或恰含一单元的单元集） |
| SURFACE（必需，与 ELEMENT 互斥） | 连续体单元时定义预紧截面的面名 |
| FOLLOWER | NO（默认，法向固定）/ YES（大位移分析时随动更新；此时忽略法向数据行） |

可选数据行：法向三分量。省略时连续体单元自动取平均法向；桁架/梁单元默认从首节点指向末节点。

### *PRINT（History data，Step 级）
Standard 侧可选参数：
- ADAPTIVE MESH=YES/NO：自适应网格光顺详细输出。
- CONTACT=YES：打印每个增量内接触/分离点（排查接触收敛）；默认 NO。
- FREQUENCY=n（默认 1，0 关闭）；除非 FREQUENCY=0，每个步最后增量总会打印。
- MODEL CHANGE=YES：打印被移除/重激活单元及其新原始坐标与法向。
- PLASTICITY=YES：打印材料塑性算法未收敛的单元/积分点编号。
- RESIDUAL=YES（默认）：打印平衡迭代残差。SOLVE=YES（默认）：打印方程数与内存需求。

Explicit 侧可选参数（写入 status 文件的列开关）：
- ALLKE=YES（默认）：总动能列；ETOTAL=YES（默认）：能量平衡列。
- CRITICAL ELEMENT=YES（默认）：最小稳定时间增量单元列。
- DMASS：质量缩放引起的总质量百分比变化（默认 NO；步内有活动质量缩放时默认 YES；上一步继承的 FIXED MASS SCALING 不算活动）。
- MASS=YES：总质量列（默认 NO）。
无数据行。

### *PROBABILITY DENSITY FUNCTION（Model data；Explicit）
TYPE 决定数据行格式：
- TYPE=UNIFORM：均匀分布单行。
- TYPE=NORMAL / LOGNORMAL：正态/对数正态单行。
- TYPE=PIECEWISE LINEAR：直方图数据行，每行至多 8 对取值。
- TYPE=DISCRETE：常量分布数据行，每行至多 8 对取值。
（具体各 TYPE 的字段顺序在提取文本中细节缺失，查阅原页面核对。）

### *PROPERTY TABLE（Model data，Model 级）
- TYPE（必需）：属性表类型名（对应 *PROPERTY TABLE TYPE）。
- LABEL：引用标签；省略时取类型名。
- EXTRAPOLATION=CONSTANT（默认）/ LINEAR：自变量越界时因变量的外推方式。
- TEMPERATURE：属性依赖温度时包含。
- DEPENDENCIES=n：场变量个数。
- 仅 Explicit：REGULARIZE=ON（默认）/ OFF / ORIGIN（规则化且保留第一个自变量零点处的值）；RTOL（默认 0.03）规则化容差。
- 数据行：每行至多 8 项，依次给属性值、自变量、温度、场变量；条目总数 = PROPERTIES + INDEPENDENT VARIABLES（类型中定义）+ 温度/场变量数，超过 8 换行续写。

### *PROPERTY TABLE TYPE（Model data；Standard）
定义属性表的"类型"（属性个数 PROPERTIES、自变量个数 INDEPENDENT VARIABLES 及各属性描述行）。提取文本中该页的参数细节折叠缺失，使用前应回读原页面核对 PROPERTIES/INDEPENDENT VARIABLES 的确切写法。与 *PARAMETER TABLE TYPE、*TABLE COLLECTION 配套。

### *PSD-DEFINITION（Model data，Model 级；Standard）
- NAME（必需）：频率函数标签，供随机响应分析引用。
- TYPE=FORCE（默认，功率单位直接给）/ BASE（定义基础运动时；可配 G 参考重力加速度，默认 1.0）/ DB（分贝单位；不能与 USER 同用）。
- DB REFERENCE：TYPE=DB 时必需，参考功率值（载荷单位²）。
- INPUT：从外部输入文件读数据行。
- USER：由用户子程序 UPSD 定义，此时无数据行。

数据行（TYPE=BASE/FORCE）：`实部, 虚部, 频率(周期/时间)`，单位为单位²/频率。TYPE=DB：`实部(dB), 虚部(dB), 频带号 1–15`。

## 代码示例
```text
** 预紧截面（梁单元方式，法向随动）
*PRE-TENSION SECTION, NODE=9001, ELEMENT=BOLTEL, FOLLOWER=YES

** Explicit 状态文件：打开质量与 DMASS 列
*PRINT, MASS=YES, DMASS=YES

** 随机振动 PSD（基础加速度激励，g 单位）
*PSD-DEFINITION, NAME=QUAKE, TYPE=BASE, G=9.81
 0.02, 0.0, 1.0
 0.02, 0.0, 20.0
```
- **说明**：分别演示预紧截面、Explicit 打印列开关和 *PSD-DEFINITION 的 TYPE=BASE 用法。

## 常见误区
- **预紧节点集含多个节点**：NODE 引用的节点集必须恰好一个节点，ELEMENT 同理。
- **FOLLOWER=YES 还给法向数据行**：大位移随动时该数据行被忽略。
- **TYPE=DB 忘给 DB REFERENCE**：分贝输入必须给参考功率；且 DB 不能与 USER 联用。
- **TYPE=BASE 忘设 G**：PSD 若以 g 为单位，必须用 G 参数给重力加速度换算。
- **以为 FREQUENCY=1 才在步末打印**：除非 FREQUENCY=0，每个步最后增量总会输出（但不收敛尝试可能重复或缺失）。

## 要点速记
1. 预紧三要素：NODE +（ELEMENT 或 SURFACE），大位移加 FOLLOWER。
2. 接触不收敛先开 *PRINT, CONTACT=YES；材料不收敛开 PLASTICITY=YES。
3. *PROPERTY TABLE 的行条目 = 属性 + 自变量 + 温度 + 场变量，超 8 项换行。
4. PSD 输入分实部/虚部/频率三列；BASE 型配 G，DB 型配 DB REFERENCE 和频带号。
5. *PSD-DEFINITION 结果由 *RANDOM RESPONSE / *RESPONSE SPECTRUM 引用（见 ch029）。

## 关联
- **ch027**：P, Q（2/3）——*POTENTIAL、*PRESSURE PENETRATION 等前段 keyword。
- **ch029**：*RANDOM RESPONSE、*RESPONSE SPECTRUM 使用 PSD 定义。
- **ch033**：*TABLE COLLECTION 汇总属性表集合。
- **外部概念**：随机振动 PSD、螺栓预紧单元建模、粒子发生器（DEM）。
