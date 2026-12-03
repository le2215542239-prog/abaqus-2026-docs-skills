# Chapter 17: Heat Transfer and Thermal-Stress Analyses and Particle Methods / Heat transfer and thermal-stress analyses

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Thermal-stress analysis of a disc brake；A sequentially coupled thermomechanical analysis of a disc brake with an Eulerian approach；Exhaust manifold assemblage；Coolant manifold cover gasketed joint；Conductive, convective, and radiative heat transfer in an exhaust manifold；Thermal-stress analysis of a reactor pressure vessel bolted closure；Coupled thermomechanical analysis of viscoelastic dampers

## 核心要点

本章集中演示热传导与热-应力耦合的典型工程问题：刹车盘摩擦生热（全耦合 vs 稳态传输 Eulerian 法）、排气歧管热应力与垫片密封、反应堆压力容器顺序耦合 + 自适应重网格、黏弹性阻尼器迟滞发热。做热-力耦合、接触界面导热、垫片单元时查阅。

## 关键概念

- **全耦合热-应力（fully coupled thermal-stress）**：温度与位移同步求解（单元带 T 后缀如 `C3D8T`、`CPE4HT`），摩擦/黏弹耗散产热反馈到力学场。
- **顺序耦合（sequentially coupled）**：先 `*HEAT TRANSFER` 求温度场，再静态应力步以预定义场读入温度。仅适用于热-力弱耦合。
- **稳态传输分析（steady-state transport）**：Eulerian 描述，网格不转而材料"流过"网格（streamlines），把转动刹车盘多圈问题变为纯空间问题，大幅降本。
- **摩擦产热**：`fraction of dissipated energy → heat = 1.0`，默认盘面/垫片均分；界面导热用 gap conductance，过高会在 Abaqus/Explicit 中被热稳定增量卡住（本例 Explicit 取值比 Standard 小 20 倍）。
- **垫片单元（gasket elements）**：`GK3D8/GK3D6`（含膜/横向剪切刚度）与 `GK3D8N/GK3D6N`（仅厚度方向、单自由度、不可摩擦），压力-闭合曲线分区定义，斜率降 10% 视为屈服。
- **Prony 级数黏弹性 + TRS/WLF**：温依黏弹用 WLF 平移函数；Prony 级数标定迟滞则无法同时精确松弛（反之亦然）。
- **腔体辐射（cavity radiation）**：歧管内壁间辐射换热，支持并行分解或平均温度近似。

## 命令与 API

| 用途 | keyword / 单元 / 工具 |
| --- | --- |
| 全耦合温度-位移步 | `*COUPLED TEMPERATURE-DISPLACEMENT` |
| 摩擦产热自定义 | 用户子程序 `FRIC`（轴对称刹车盘速度线性下降） |
| 稳态传输 | `*STEADY STATE TRANSPORT`；热分析用强制对流/扩散单元 `DCC3D8`，质量流速由 `UMASFL` 定义 |
| 垫片行为 | `*GASKET BEHAVIOR` + 厚度向 `*GASKET THICKNESS BEHAVIOR`（加载/卸载曲线、initial gap） |
| 辐射 | 腔体辐射 / average-temperature radiation；Stefan-Boltzmann 常数随单位制设定（mm 制 5.669×10⁻¹⁴ W/mm²/K⁴） |
| 对流 | 面基 `*FILM`（膜系数可温度依赖表格化） |
| 黏弹 | `*VISCOELASTIC, TIME=PRONY` + `*TRS`（WLF 参数）；瞬时响应用线弹性或 neo-Hookean `*HYPERELASTIC` |
| 求解加速 | `*CONTROLS`（覆写平均力/热流收敛基准）、`*STEP, EXTRAPOLATION=PARABOLIC`、分离热/力方程 + 对称求解器 |
| 自适应重网格 | Abaqus/CAE adaptivity：误差指标 `HFLERI`（热流）/`ENDENERI`、`MISESERI`（应力），sizing=uniform error distribution，target=automatic target reduction |

## 代码示例

```text
*STEP, EXTRAPOLATION=PARABOLIC
*COUPLED TEMPERATURE-DISPLACEMENT
...
*CONTROLS, PARAMETERS=FIELD, FIELD=DISPLACEMENT
..., 0.01, <p*A>      ! 收敛比1%，平均力=压力×典型垫元面积
*CONTROLS, PARAMETERS=FIELD, FIELD=TEMPERATURE
..., 0.01, <f*τ*v*A>  ! 平均热流=产热因子×摩擦应力×速度×面积
```
- **说明**：三维刹车盘例题中默认平均通量导致收敛过紧，用 `*CONTROLS` 按典型单元量级覆写位移场与温度场的收敛基准；配合抛物线外推与分离求解共降时约 50%，自动 contact patch 再省 30–50%。

## 参考表

| 例题 | 问题类型 | 建模要点 | 结果要点 |
| --- | --- | --- | --- |
| 刹车盘（轴对称/三维） | 摩擦生热全耦合 | 轴对称垫片"涂抹"360°（属性÷18）；三维 `C3D8T/C3D8RT`，接触面网格加密 | Standard 与 Explicit 温度吻合；盘呈锥形热变形；Explicit 含离心应力 |
| 刹车盘 Eulerian | 顺序耦合 + 稳态传输 | `*SYMMETRIC MODEL GENERATION` 旋转截面成三维+流线；两步法：传热三步→稳态传输五步（pass-by-pass） | 冷却后残余环向拉应力 54 MPa；塑性/黏性应变能可用于疲劳寿命 |
| 排气歧管装配 | 热-应力 + 螺栓接触 | `C3D8I` 弯曲单层；灰铁 300–980 K 温度相关塑性；小滑动接触 μ=0.2 | 螺栓载荷随热循环波动，超摩擦极限产生侧滑 |
| 歧管垫片接头 | 垫片密封 | `GK3D8/GK3D6`；硅胶 bead 区与纸泡区分 gasket behavior、initial gap 0.076 mm | 铝盖/钢体热膨胀差大时必须计膜与横向剪切刚度 |
| 歧管传热 | 传导+对流+辐射 | 单步 `*HEAT TRANSFER`；内壁对流 816°C/500×10⁻⁶ W/mm²/°C，法兰定温 | 比较 cavity radiation（含并行）与平均温度法 |
| 反应堆压力容器 | 顺序耦合 + CAE 自适应重网格 | 9° 循环对称扇区；`DC3D8/DC3D10`→`C3D8R/C3D10M`；预紧 2200 kN + 内压 2000 psi | 三次重网格迭代误差指标收敛（如 Closure Head 4.9%→1.7%） |
| 黏弹性阻尼器 | 全耦合温度-位移 | `CPE4H(T)`；Prony 级数 + WLF TRS；绝热边界；inelastic heat fraction 计单位换算 | 耦合分析迟滞环随温升（约 8°C）压扁收缩；非耦合则一圈即稳态 |

## 常见误区

- **顺序耦合滥用**：热变形反过来改变接触与产热时（如刹车），顺序耦合会丢失反馈，必须全耦合。
- **gap conductance 过高（Explicit）**：热稳定时间增量会接管控制，分析极慢；适当降低导热值几乎不影响结果。
- **Prony 级数双标定幻想**：线性黏弹无法同时精确迟滞与应力松弛，标定目标要先选定。
- **垫片网格一一对应假设**：Abaqus 接触允许非匹配网格，垫片可独立加密。
- **单位制混杂**：黏弹例题中机械用 in-lbf、热用 BTU，inelastic heat fraction 需含单位换算因子。

## 要点速记

1. 热-力弱耦合用顺序耦合省时；接触/摩擦反馈强时必须 `*COUPLED TEMPERATURE-DISPLACEMENT`。
2. 旋转件多圈生热问题优先稳态传输 Eulerian 法，仅在接触固定区加密网格。
3. 摩擦产热设 fraction=1.0 并核对界面 gap conductance 与热分配比例。
4. 垫片用专用 GK 单元 + 分区压力-闭合曲线；横向效应可忽略时换 GK*N 省自由度。
5. 局部载荷/热流问题用 `*CONTROLS` 覆写收敛基准 + 抛物线外推显著降时。
6. CAE 自适应重网格将昂贵误差指标（如 ENDENERI）排除在次要区域之外。

## 关联

- **ch002**：排气管/容器类静强度与螺栓连接静分析基础。
- **ch005**：成形中的耦合温度-位移（圆柱镦粗）与摩擦产热。
- **ch019**：增材制造顺序热-力耦合的同类技术路线。
- **外部概念**：WLF 方程、cavity radiation view factor、垫片压力-闭合试验标定。
