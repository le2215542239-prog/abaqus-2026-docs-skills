# Chapter 045: User Subroutines / User subroutine verification（3/3）

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：VUMAT；VUMATHT；VUSDFLD；VUTRSNETWORK；VUVISCOSITY；VWAVE（全部 Abaqus/Explicit）

## 核心要点
本章是 Explicit 侧子程序验证的最后一批：VUMAT（用户材料）、VUMATHT（热本构）、VUSDFLD（场变量）、VUTRSNETWORK（移位函数）、VUVISCOSITY（EOS 粘度）、VWAVE（波浪载荷）。写 Explicit 用户子程序时以这些算例为模板与基准。

## 关键概念
- **VUMAT（旋转圆柱算例，Longcope & Key 1977）**：考核有限转动算法与大变形运动学。初角速度 4000 rad/s、零初始应力（物理上不成立但纯数值实验可接受）；内表面瞬时加压 67.3 MPa；E=71 GPa、ν=0.3333、ρ=2680 kg/m³；各向同性硬化塑性：初始屈服 286 MPa、硬化模量 3.565 GPa。1/4 环用 equation constraint + MPC 强制周期对称；每材料点定义局部柱坐标系。二维 CPE4R 双网格对照：下网格内置 Mises 各向同性硬化、上网格 VUMAT 实现随动硬化 Mises 模型（见 Models for Metals Subjected to Cyclic Loading）；另测 C3D8R/M3D4R/S4R。对比最大主应力与等效塑性应变时程。该算例同时验证 ch037 提到的 VUMAT 硬化情形。
- **VUMATHT**：Explicit 耦合温度-位移分析的热本构（Fourier 定律、各向同性导热、常比热、PROPS 传入）；须补 dummy 机械属性；对照 `tempdepfilm_xpl_cps3t.inp` / `tempdepfilm_xpl_cps4rt.inp`（数据线定义），结果一致。
- **VUSDFLD**：材料点场变量重定义；多单元类型（B31/C3D8(R)/CAX4R/CPE4(R)/CPS4R/M3D4(R)/PIPE31/S4(R)/S4RS/SAX1/SC8R/T2D2/T3D2）；每单元 Mises 塑性 + 基于用户场的损伤模型，对照内置 damage initiation/evolution 参考单元；输出变量时程一致。
- **VUTRSNETWORK**：parallel rheological framework 双粘性网络；网络一 WLF、网络二 Arrhenius 移位函数；快速加载后持荷蠕变 + 升温；与内置移位函数完全一致。
- **VUVISCOSITY**：EOS 模型粘性剪切行为的用户粘度；Cross 粘度模型；C3D8R 与 CPE4R 双单元对照内置等效粘度定义。
- **VWAVE（Airy 波）**：动态压力与 closed-end buoyancy 载荷；与 `pb_airy_p31_xpl.inp`（内置 Aqua 波）完全相同的竖直桩算例：桩高 175（水下 100/水上 75），管截面 r=1.0、t=0.25，E=1×10⁶；海床高程 100、平均水面 1100、重力 32.2、流体密度 2.0；PB 分布载荷（50 个 PIPE31）与 TSB 集中载荷（1 个 B31）两种加载；总反力与解析峰值吻合。变体：按波长代替波周期输入；优化版只在初始算一次波长并存储波参数（`vwave_airy-opt.f`）。

## 命令与 API
- VUMAT 传入：应变增量、转动、材料点局部坐标系；传出：应力、SDV
- VUMATHT：PROPS 传导热率/比热
- VUSDFLD：场变量→损伤模型耦合
- VUVISCOSITY：Cross 模型参数
- VWAVE：波谱/周期或波长数据；Airy wave theory
- 输入文件：`pb_vwave-airy-period_p31_xpl.inp`、`pb_vwave-airy-length_p31_xpl.inp`、`pb_vwave-airy-period-opt_p31_xpl.inp`、`tempdepfilm_xpl_*_vumatht.inp`

## 常见误区
- **旋转圆柱初始条件物理不合理而误判结果错误**：文档明示这是数值实验，零应力+4000 rad/s 是故意设定。
- **VUMATHT 忘记 dummy 机械属性**：材料定义不完整无法运行。
- **VWAVE 每个增量都重算波长**：由周期算波长昂贵；用优化版缓存波参数。
- **期望 VUSDFLD 损伤与内置模型存在可观测差异**：验证目标就是完全一致；出现差异说明实现有误。

## 要点速记
1. VUMAT 验证首选双网格对照（内置 Mises vs 子程序硬化模型），看应力与等效塑性应变时程。
2. 热类子程序一律与数据线定义的同一问题对照。
3. 场变量/粘度/移位函数类用双单元对照范式。
4. 波浪子程序与内置 Aqua 算例逐点对比，并验证总反力解析峰值。
5. 计算昂贵的派生量（波长）在子程序里缓存，别每次重算。

## 关联
- **ch043**：Standard 侧硬化/场变量对应子程序（UHARD/USDFLD）
- **ch044**：VFRIC/VUEL 等 Explicit 子程序
- **ch037**：Rolling of steel plate（VUMAT 理想塑性验证）
- **ch025**：Abaqus/Aqua analysis（内置波浪载荷基准）
- **外部概念**：Airy wave theory、Cross viscosity model、parallel rheological framework
