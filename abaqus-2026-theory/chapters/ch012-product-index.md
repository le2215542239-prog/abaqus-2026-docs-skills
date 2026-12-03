# Chapter 012: Product Index

> 来源：Abaqus Theory Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus/Standard、Abaqus/Explicit、Abaqus/CAE、Abaqus/Aqua、Abaqus/Design 产品索引

## 核心要点
本章是 Theory Guide 各节按产品归属的索引：给定所用产品，可快速定位本手册中适用的理论章节。内容少，本章相应较短。

## 各产品适用的理论章节

### Abaqus/Standard（覆盖最广）
- 基础：Notation、Finite rotations、Deformation/strain/strain rates、Equilibrium/stress/state storage
- 求解：Overview、Nonlinear solution methods（含 Abaqus/Standard 专用节）、Nonlinear dynamics、Complex harmonic oscillations、Steady-state transport analysis
- 多孔介质：Analysis of porous media、Effective stress principle、Discretized equilibrium、Constitutive behavior in porous medium、Continuity statement for wetting liquid
- 耦合场：Coupled fluid-solid analysis、Piezoelectric analysis、Heat transfer、Coupled thermal-electrical analysis、Mass diffusion
- 分析技术：Substructuring、Submodeling、Fracture mechanics
- 单元：Beam elements、Hydrostatic fluid calculations、Special-purpose elements、Frame elements with lumped plasticity
- 本构：Plasticity for non-metals、Granular/polymer models、Other inelastic models、Concrete inelastic model、Concrete damaged plasticity、Hyperelastic material behavior、Hysteresis
- 接触与载荷：Small-sliding interaction、Finite-sliding（deformable/deformable 与 deformable/rigid）、Incident wave loading、Pressure penetration loading、Load stiffness、Multi-point constraints

### Abaqus/Explicit
- 基础：Notation、Finite rotations、Deformation/strain/strain rates、Equilibrium/stress/state storage
- 求解：Overview、Nonlinear dynamics（显式积分）
- 耦合与分析技术：Coupled fluid-solid analysis、Submodeling
- 壳单元：Finite-strain shell formulation、Small-strain shell elements in Abaqus/Explicit、Transverse shear stiffness in composite shells
- 其他：Hydrostatic fluid calculations、Plasticity for non-metals、Granular/polymer models、Other inelastic models、Concrete damaged plasticity、Hyperelastic material behavior、Surface interactions、Incident wave loading

### Abaqus/CAE
仅应力线性化相关：Computing the stress components、Curvature correction for stress linearization、Computing the local coordinate system（对应 ch004 的应力线性化节）。

### Abaqus/Aqua
海洋工程载荷：Drag/inertia/buoyancy loading、Airy wave theory、Stokes wave theory（对应 ch011）。

### Abaqus/Design
设计灵敏度分析（DSA）：About DSA、DSA for static stress analysis、DSA for frequency analysis、Choosing the finite difference interval（对应 ch004/ch005）。

## 常见误区
- **在 Explicit 中查小滑移接触/屈曲/子结构等理论**：这些节只适用于 Standard；Explicit 接触见 Surface interactions 与显式动力节。
- **认为某理论节未列出就不存在**：索引只按产品归并手册内已有节，语法与建模细节在 Analysis User's Guide。

## 要点速记
1. 按产品筛选理论节，先查本索引再深入对应章节。
2. Standard 独有：多孔介质、压电、传热、子结构、断裂力学、MPC 关节、静水压力渗透。
3. Explicit 独有侧重：小应变壳、显式动力、入射波（含空化 total wave）。
4. CAE 仅应力线性化；Aqua 仅波浪/海洋载荷；Design 即 DSA。

## 关联
- **ch003–ch005**：Standard/Explicit 求解过程理论。
- **ch011**：Aqua 波浪载荷与载荷刚度。
- **ch004/ch005**：CAE 应力线性化与 Design DSA。
- **外部概念**：Abaqus 产品体系（Standard/Explicit/CAE/Aqua/Design）。
