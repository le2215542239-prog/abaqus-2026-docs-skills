# Chapter 001: 前言与更新说明（概览 · Amplitude Curves · Initial Conditions · Boundary Conditions）

> 来源：Abaqus Prescribed Conditions Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus Prescribed Conditions Guide（概览）、What's New、About Prescribed Conditions、Amplitude Curves、Initial Conditions、Initial Condition Types、Boundary Conditions

## 核心要点
本章覆盖 prescribed conditions 的四大基础主题：可规定的外部条件类型总览、幅值曲线（amplitude）定义方法、初始条件体系、边界条件规则。定义任何随时间变化的载荷/边界/场之前先查 amplitude 规则；定义初始应力/温度/塑性应变等查 initial conditions 类型表。

## 关键概念
- **prescribed conditions 六类**：initial conditions、boundary conditions、loads、prescribed assembly loads（预紧截面）、connector loads and motions、predefined fields。
- **amplitude curve**：命名的 model data（非 step 相关），定义载荷/边界/场的时间或频率变化；可被任意多个规定条件引用。
- **ramp vs step 变化**：Standard 默认依 procedure 而定（线性 ramp 或瞬时 step）；Explicit 中无幅值的边界/载荷为 step 变化、预定义场为 ramp 变化。
- **step time vs total time**：幅值可基于 step time（默认）或 total time；total time 幅值在后续 step 继续跟随曲线，step time 幅值使条件保持上 step 末值（UAMP/VUAMP 载荷例外，会被立即移除）。
- **相对 vs 绝对幅值**：默认相对（参考值的倍数）；绝对幅值会忽略规定条件中给的值。
- **initial conditions**：未指定时全部为零，例外：porous metal plasticity 相对密度=1.0、控制单元删除的（单元）解相关变量=1.0。
- **边界条件 "direct" 与 "type" 格式**：direct 直接给自由度号与数值；type 用命名类型（仅应力/位移分析）。

## 命令与 API
**Amplitude 定义方法（`*AMPLITUDE, NAME=...` 的变体）：**

| 方法 | 说明 |
| --- | --- |
| Tabular（默认） | 时间点表格，线性插值；Standard 默认对导数间断点做平滑，Explicit 默认不平滑 |
| Equally spaced | 固定时间/频率间隔序列，须给间隔与起始时刻（默认 0.0） |
| Periodic | Fourier 级数形式 |
| Modulated | 调制函数形式 |
| Exponential decay | 指数衰减 |
| Smooth step | 数据点间光滑过渡（端点一、二阶导数为零）；仅作平滑阶跃，不能用于曲线拟合插值 |
| Solution dependent | 仅 Standard；给初始/最小/最大值，由解相关变量驱动（超塑性成形蠕变率控制）；每 step 只能激活一个 |
| Bubble | 水下爆炸气泡载荷幅值（推荐改用 UNDEX charge property） |
| User | 用户子程序 UAMP（Standard）/ VUAMP（Explicit）；可用任意属性与状态变量，可引用 sensor |
| Actuator | 协同仿真导入当前幅值（名称即 actuator 名） |

通用特性：归一化幅值（时间 0–1，乘当前 step 时间，仅 tabular/smooth step）；时间与幅值均可 scale+shift（先 scale 后 shift；solution dependent/bubble/user 不支持，actuator 仅幅值）；数据可放独立文件；Standard 支持 acceleration 历史的 baseline correction（仅 tabular/equally spaced，仅用于直接积分动态加速度边界或模态动态加速度基座运动）。

**边界条件 type 格式（应力/位移分析）：** XSYMM/YSYMM/ZSYMM（对称面，如 XSYMM=DOF 1,5,6）；ENCASTRE（全固定）；PINNED（铰接）；仅 Standard：XASYMM/YASYMM/ZASYMM（反对称）、NOWARP/NOOVAL/NODEFORM（弯管截面防翘曲/椭圆化/全部截面变形）。

**用户子程序边界**：DISP（Standard，可用幅值+参考值，可在子程序内覆盖幅值基值）；VDISP（Explicit，忽略参考值，幅值作为参数传入）。

## 代码示例
```text
*AMPLITUDE, NAME=QUAKE
（时间-加速度表格数据行）
*BOUNDARY
BASE, 1, 1
*BOUNDARY, TYPE=VELOCITY, AMPLITUDE=SPIN
ROTOR, 6, 6, 10.0
*INITIAL CONDITIONS, TYPE=STRESS
ELSET1, 100.E6, 0., 0., 0.
```
- **说明**：示意三类用法——表格幅值（地震加速度记录）；对节点集 BASE 施加 DOF1 零位移（省略数值即零）；用速度型边界+幅值规定大转动（推荐方式，避免转动不可加性问题）；初始应力直接给数据。（具体 TYPE 取值与数据行格式以官方 keyword 文档为准。）

## 参考表
**Initial condition 类型（按 Initial Condition Types 页主题归纳）：**

| 类别 | 代表类型 |
| --- | --- |
| 应力/硬化 | 初始应力（可沿壳厚度逐截面点、用户子程序、由 ODB/results file 导入）、初始硬化状态变量、等效塑性应变与背应力张量 |
| 塑性/损伤 | 初始塑性应变、初始损伤起始（含 rebar、壳厚度方向）、initially bonded contact surfaces |
| 热/场 | 初始温度（均匀/文件导入）、预定义场变量（含由 results file 温度记录、ODB 标量节点输出、异网格插值） |
| 孔隙介质 | 孔压、饱和度、孔隙比、孔隙率、压力应力（质量扩散） |
| 流体/声学 | 流体静压、声学静压（Explicit）、流体/固体电位、离子/物种浓度、强迫对流质量流率 |
| 运动 | 初始速度（指定自由度）、角速度+平动速度 |
| 状态/材料 | 解相关状态变量（SDV）、EOS 初始比能、Eulerian 初始体积分数、相对密度、参考网格（膜/三维实体）、spud can 嵌入/预载、富集特征初始位置、一步逆分析初始构形 |

**What's New 要点（ prescribed conditions ）：** 2026 GA：Explicit 接触相关热辐射面载荷屏蔽（`*SRADIATE` 接触状态依赖）；2025 FD03：新用户子程序 DECURRENT 定义非均匀电流密度（热电/电化学耦合），Explicit 表面张力载荷（`*DSLOAD`，可给接触角）；2025 FD01/FD02：`*SFILM`、`*SRADIATE` 新 TRANSITION 参数（TOUCHING 默认屏蔽接触区对流/辐射）；2024 FD01：`*RADIATE/*CRADIATE/*SRADIATE` 用 AMBIENT AMPLITUDE、RADIATION AMPLITUDE，`*FILM/*CFILM/*SFILM` 用 SINK AMPLITUDE（取代旧 AMPLITUDE 参数，行为相同）；Standard 对流/辐射通量算法改进（跨 step 连续、稳态多步收敛更好）。

## 常见误区
- **Explicit 中用位移幅值制造跳变**：Explicit 不承认位移/转动跳变；无幅值时忽略所给位移值、强制零速度；跨 step 的位移跳变被忽略。应避免噪声——改为指定速度历史。
- **对梁/壳温度与场变量用绝对幅值**：定义的值被忽略，绝对幅值同时充当值与截面梯度，结果错误。
- **假设初始条件自动满足 MPC/equation 约束**：除速度外 Abaqus 不保证一致；温度/孔压/声压等须手动与约束保持一致。
- **修改边界条件时换了集合写法**：同一约束在一步用 node set、下一步用单个节点会报错；须先移除再重新定义。
- **以为置零等于移除**：setting to zero ≠ removing；移除后本 step 不再传播任何旧边界，全部须重新指定。
- **有限转动问题用反对称边界**：应至少约束两个转动自由度，否则指定转角不符合预期。
- **大时间间隔的表格幅值不平滑**：建议 smoothing 取 0.05（Standard 默认 0.25，Explicit 默认 0.0，范围 0–0.5）。
- **steady-state dynamic 物理自由度直接求解中用 user 幅值**：不支持（复特征值、线性动态亦不支持）。

## 要点速记
1. 幅值是 model data：先命名定义，再在载荷/边界/场中引用；一条曲线可被多处复用。
2. 快速变化的幅值（如地震记录）要求时间增量足够小——Abaqus 只在增量时刻采样幅值。
3. 表格超界取端点值：早于首点用首值，晚于末点用末值。
4. 位移边界在动态分析中会派生速度/加速度；Standard 默认平滑，Explicit 不平滑。
5. 边界条件默认传播到后续 general step；linear perturbation step 间不传播，且其数值是基态扰动量。
6. 初始条件可直接给、外部文件给、或从上一分析的 .sim/.fil/.odb 导入（导入限二/三维连续体与三维壳，固体↔壳不可互导）。
7. 大转动用速度型边界；Explicit 位移型边界按增量内平均速度等效执行。

## 关联
- **ch002（本册）**：Loads——各类载荷（含幅值引用）的定义。
- **外部概念**：Conventions（自由度编号）；Rate-Dependent Plasticity（超塑性成形 solution-dependent 幅值）；Node-Based Submodeling；XFEM 富集单元 phantom node 边界；UAMP/VUAMP/DISP/VDISP/DECURRENT 子程序文档。
