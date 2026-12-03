# Chapter 011: Tire and Vehicle Analyses / Tire analyses

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：静力轮胎对称结果传递、稳态滚动分析、子空间稳态动态、轮胎子结构稳态动态、充气轮胎声-固耦合、滚动轮胎 import 到 Explicit、Mullins 效应与永久变形、胎面磨损仿真、滚动输运效应下的含气轮胎动力学、圆管流动声学

## 核心要点

本章是轮胎仿真专题，覆盖从充气、接地印迹（footprint）、稳态滚动（steady-state transport）到频响、声学、磨损的完整工作流。核心技术线：CGAX 轴对称带扭转单元 → symmetric model generation 旋转成三维 → symmetric results transfer 传递基态 → steady-state transport 欧拉框架滚动。做轮胎或任何"旋转对称体+滚动接触"问题时查本章。

## 关键概念

- **三阶段建模流程**：① CGAX4/CGAX3 轴对称（带扭转自由度）做充气——各向异性带束（±20°）使充气即产生环向变形，解三维应力但轴对称分布；② 旋转成 partial 3D 模型做 footprint（斜对称边界处理反对称应力）；③ 反射成 full 3D 模型并把 footprint 解 transfer 过去平衡。
- **symmetric model generation / results transfer**：利用旋转+反射对称把轴对称解传递到三维网格作基态，省去全三维的充气+接地计算；验证例显示与全三维流程结果一致。
- **steady-state transport（SST）**：欧拉框架下材料流过固定网格，直接求滚动稳态解；每个增量都是该时刻载荷的稳态解，故可在一个步内扫角速度得到全制动→全牵引序列。
- **滚动摩擦不连续**：静止与滚动轮胎摩擦应力完全不同——footprint 用 μ=0，SST 步内把 μ 从 0 斜坡到终值（本例 1.0），避免状态突变导致不收敛。Mullins 损伤同理：先用低速 SST 步把 MULLINS 效应 ramp 起来（0.25 rad/s），再 MULLINS=STEP 做目标速度步。
- **free rolling 角速度估计**：自由半径 316.2 mm、下沉 20 mm → 有效高 H≈296.2 mm，自由滚动角速度介于 v/R_free 与 v/H（8.78–9.38 rad/s）；小于它制动、大于它牵引；先全制动（8.0 rad/s）再逐步增速扫描，后加密搜索（rollingtire_trac_res.inp）。
- **slip angle / camber**：在 prescribed translational motion 中给速度矢量分量扫侧偏角（0°→3°）；camber 例研究外倾角对接地侧向力影响。
- **rolling drum**：鼓试验中轮胎平移速度为零、角速度施加在鼓参考节点；定义角速度时 Abaqus 自动把旋转轴更新到当前位置（否则需预知稳态下轴的位置与方向）。
- **子空间稳态动态**：允许频变材料（粘弹性）直接进入分析——这是相对模态法的核心优势；代价是投影方程装配。四种重算策略：每频点/仅特征频率/属性变化超阈值/频带中心一次。
- **滚动输运声学效应**：旋转使静止模态分裂为前行/逆行波模态对（频率一升一降）；滚动分析必须用**复特征值**程序以计入全部旋转贡献；acoustic flow velocity 表示声学介质同速旋转。竖直激励在滚动胎上产生显著前后向反力（静止胎可忽略）。
- **磨损两方法（2025 FD03 更新）**：① 内置法——接触面上照常给 Archard 磨损属性（φ_wear=1.11e-4、硬度 H=2 GPa），SST 内部算磨损距离作为接触穿透的节点偏置（不动网格），CWEAR 输出可视化；② UMESHMOTION 自适应网格法——沿流线详细计算并真实移动节点。

## 命令与 API

- import 到 Explicit（importrolling）：只能用两求解器共有的单元（故用减缩积分实体元、bead 区接刚性元）；大刚体转动须用**非默认二阶精度运动公式**；Standard 与 Explicit 两侧 import 分析都建议 enhanced hourglass control（轴对称分析用 section controls 指定）；粘弹性应力贡献可从 SST 步一并 import。
- 轮胎材料：橡胶不可压超弹（多项式 C10=106、D1=2e-8）；带束/帘线 SFMGAX1 面单元带 rebar 层（拉伸 9.87 GPa/172.2 GPa、压缩=拉伸 1/100，Marlow 模型给名义应力-应变），embedded element 约束嵌入橡胶基体。
- 声学：线性声学单元 + surface-based tie（secondary 在声学域）；空气体积模量 426 kPa、密度 3.6 kg/m³（充气压力下的值）；接地增量后做 5 次自适应网格扫掠更新声学域并随 results transfer 传递。
- UMESHMOTION 磨损实现要点：common block 记录 nStreamlines/nGenElem/nRevOffset/nReflOffset/jslnodes；用 GETVRN/GETVRMAVGATNODE 取 CSTRESS（压力）、CDISP（滑移率）、COORD；磨损速度写入 ULOCAL，方向默认沿 ALOCAL 反 3 向，胎肩角点用 ab 矢量显式定向。
- 例题文件族：`rollingtire_brake_trac.inp`、`rollingtire_slipangles.inp`、`rollingtire_drum.inp`、`tiredynamic_axi_half/symmetric/freqresp.inp`。

## 代码示例

本章无脚本代码示例；磨损用户子程序的关键框架（Fortran，UMESHMOTION）按如下思路组织：

```text
! 沿流线累加：w_dot = φ_wear * Σ(P_i·γ̇_i·ΔS_i) / (H·ΣΔS_i)
! P_i 来自 CSTRESS，γ̇_i 来自 CDISP，ΔS_i 由流线节点坐标算
! 将 w_dot 写入 ULOCAL（局部系），角点节点改用 ab 方向
```

- **说明**：该法须在 inp 中为每条流线定义节点集并实现磨损增量→网格运动的逻辑，比内置 CWEAR 法繁琐；内置法已满足大多数工程评估。

## 参考表

| 例题 | 方法/单元 | 关键设置 | 结果要点 |
| --- | --- | --- | --- |
| 对称结果传递 | CGAX 轴对称→partial 3D→full 3D | 非均匀环向离散；斜对称边界 | 与全三维流程结果一致，大幅省时 |
| 稳态滚动 | SST 六组仿真 | μ 步内 0→1；全制动 8 rad/s 起步扫描；鼓 1.5 m、3.7 rad/s | 得全制动→全牵引稳态序列、自由滚动速度、侧偏/外倾特性、材料历史（粘弹）影响 |
| 子空间稳态动态 | 20 阶特征对（50–185 Hz）+ 子空间投影 | 200 N 谐振 80–130 Hz；频变属性按 105 Hz 估值 | 与 direct-solution 对比四种重算策略的精度/成本 |
| 轮胎子结构 | 界面保留节点 + 前 20 阶固定界面模态作广义自由度 | 预载用 general 步 + 对称传递 | 特征频率与全模型一致；反力差异来自模态截断与常物性假设 |
| 含气轮胎声学 | 声-固耦合 + SST + 复特征值 | 静止 vs 60 km/h；200–260 Hz 频带；少量刚度比例阻尼防无界响应 | 静止腔模态 225.67/230.94 Hz；滚动使模态分裂、共振频率移动、前后向反力出现 |
| 圆管流动声学 | 轴对称截面旋转 60 段 | 静止/28 rad/s（100 km/h）/320 rad/s（马赫 0.3）；复特征值 45–1000 Hz | 流动速度对腔模态的影响标定例 |
| Mullins 圆盘 | Lagrangian（Standard/Explicit）vs SST | 损伤随角速度无关故 ramp 损伤而非降增量；Explicit 给 D1=5e-5（放大 10 倍）提速 | 首圈反力下降（损伤）后稳定；SST 无首圈瞬态故反力矩恒零；永久变形用金属塑性叠加 |
| 胎面磨损 | 内置 CWEAR 法 vs UMESHMOTION 法 | 30 km/h、3.6e6 s（3 万公里）；直线与 2° 侧偏 | 直线最大磨损 1.46e-3 m 近对称；侧偏 1.69e-3 m 单侧偏磨；两法一致 |

## 常见误区

- **footprint 带摩擦直接进 SST**：静止/滚动摩擦应力不连续会导致收敛失败；footprint 用 μ=0，SST 步内斜坡升摩擦。
- **损伤/状态突变指望减小增量救收敛**：Mullins 损伤与滚动速度无关，增量回退无效；必须用预备步把效应 ramp 进去。
- **滚动声学用实特征值**：旋转贡献要求复特征值程序；静止低阻尼时两者才几乎一致。
- **自适应网格域里放 rebar/embedded 或用超弹**：embedded 单元不能进自适应域；超弹变形梯度 advection 不准，胎面改弹性材料（E=6 MPa）。
- **忘更新声学网格**：footprint 各增量显著改变腔几何，须自适应扫掠更新；不更新则声学模态错位。
- **Explicit 滚动用默认一阶运动公式**：大刚体转动需二阶精度运动公式，否则能量/误差不可控。

## 要点速记

1. 轮胎建模按"轴对称充气→旋转 footprint→反射 full 3D→SST 滚动"流水线走，全程用对称传递省时。
2. SST 步即参数扫描器：角速度/侧偏/外倾在步内斜坡变化，得稳态解序列。
3. 状态突变（摩擦、损伤）一律 ramp 进入，不靠增量回退。
4. 滚动 + 声学/动力学必须复特征值 + acoustic flow velocity。
5. 磨损先用内置 CWEAR 法；需要真实网格退化再上 UMESHMOTION，并备好流线节点记录。
6. Standard→Explicit import 检查单元兼容、二阶运动公式、enhanced hourglass 三件套。
7. 接地压力与压力误差指示器对比新旧构型，是磨损结果验收的标准动作。

## 关联

- **ch009**：子结构/子空间/复特征值等模态法基础；白车身 SIM 稳态动态。
- **ch010**：轮胎 import 与共仿真流程（踏板车例即轮胎充气的 import 应用）。
- **ch012**：整车分析（惯性释放、子结构、display body）承接轮胎建模。
- **ch027**：轮胎充气/接地/固有频率的设计灵敏度例题。
- **外部概念**：Archard 磨损模型、Mullins 效应、Westergaard 类欧拉滚动框架、复特征值。
