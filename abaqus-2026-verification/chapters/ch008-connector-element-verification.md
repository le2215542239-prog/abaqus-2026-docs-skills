# Chapter 008: Element Verification / Connector element verification

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Damped free vibration with initial conditions、Sinusoidal excitation of a damped spring-mass system、Multiple instances of connector elements、Individual connector option tests、Connector elements in perturbation analyses、Tests for special-purpose connectors

## 核心要点

本章验证 connector 单元（CONN2D2/CONN3D2）的连接类型、本构行为（弹性/阻尼/摩擦）、致动与特殊用途连接。设计机构连接或排查 connector 行为时查本章。

## 关键概念

- **Basic connection components**：translational basic（AXIAL、CARTESIAN、PROJECTION CARTESIAN、RADIAL-THRUST、SLIDE-PLANE、SLOT、JOIN 等）与 rotational basic（REVOLUTE、ALIGN、CARDAN 等），以及平动-转动组合连接。
- **Connector behaviors**：connector elasticity、connector damping、connector friction——在连接相对运动分量上定义弹簧/阻尼/摩擦本构。
- **Connector actuation**：用 connector element load 或 available components of relative motion 加幅值曲线驱动相对运动（指定 connector motion）。
- **Material flow DOF（自由度 10）**：SLIPRING 类连接中皮带材料流过滑轮的自由度。
- **Reference lengths/angles**：Explicit 中本构响应的参考长度/角度可与初始几何不同，用于施加初始位移。

## 各组算例要点

### 阻尼自由振动（初始条件）
- **考核功能**：平动/转动基本连接及组合连接在阻尼自由振动下的响应。
- **模型设置**：两节点 connector 弹簧-质量-阻尼系统；二维/三维/轴对称；Standard 用线性几何避免有限转动连接类型的非线性耦合；Standard 两步（静力步施加初始位移→动力步自由衰减），Explicit 单步（用 reference lengths/angles 定义初始位移）。
- **验证结论**：所有可用相对运动分量产生相同的阻尼正弦自由响应，Abaqus 给出预期解。

### 阻尼弹簧-质量系统正弦激励
- **考核功能**：connector elasticity/damping/friction 定义的动力学行为。
- **模型设置**：Standard 用 direct-integration implicit dynamic（小/大位移公式）；Explicit 默认大位移公式；驱动方式为 connector element load。
- **验证结论**：连接类型表（Table 1）所列 AXIAL、CARTESIAN、PROJECTION CARTESIAN（3D）、RADIAL-THRUST（3D）、SLIDE-PLANE（3D）、SLOT 等均给出预期解。

### 多 connector 实例（刚体机构致动）
- **考核功能**：connector motion 驱动铰接结构的相对运动。
- **模型设置**：机器人式起重机装配，刚体对之间用基本连接组合：Base–Arm1 (SLOT+REVOLUTE)、Arm1–Cover (JOIN+REVOLUTE)、Arm1–Arm2 (SLOT+ALIGN)、Arm2–Riser1 (CARTESIAN+CARDAN)、Riser1–Riser2 (SLOT+ALIGN)、Riser2–Crane (JOIN+REVOLUTE)、Crane–Chuck (JOIN+REVOLUTE)、Chuck–Bit (CARTESIAN+CARDAN)。含滑动与双轴转动的致动幅值曲线驱动装配展开成 riser crane、钻孔下移、再收回；分无摩擦与含摩擦两组。

### 单个 connector 选项测试
- **考核功能**：非常用 connector elasticity/damping 选项。
- 用 CARTESIAN 与 CARDAN 连接；施加 connector element load，检查相对位移（弹性）或相对速度（阻尼）是否等于解析解；模型内含等效非 connector 单元对照。
- 弹性测试含：相对运动分量置 1（CARTESIAN）或 4（CARDAN）、场变量依赖数等变体。

### 扰动分析中的 connector
- **Eigenvalue buckling**：AXIAL/CARTESIAN/CARDAN + connector elasticity；扰动载荷用 connector actuation（connector element load 或 available components of relative motion）；后者须区分"施加载荷的 connector motion"与"屈曲模态的 connector motion"。结果与解析解或无 connector 的等效模型对照。

### 特殊用途 connector
- **Frictionless SLIPRING**：无摩擦滑轮-不可伸长皮带系统；用 connector elasticity 给皮带指定高弹性模量实现不可伸长。两套滑轮-皮带系统各由两个共享公共节点的 SLIPRING 单元组成，公共节点加载 10 单位；System 1 在自由端对自由度 10 施加速度型边界条件拉出 2.25 单位皮带材料，System 2 用另一组边界条件实现相同位移；结果与经典解析解对照。

## 常见误区

- **Standard 中有限转动连接用大位移几何做自由振动验证**：会引入非线性耦合，文档明确用线性几何隔离被测行为。
- **混淆两种 connector actuation**：connector element load 与 available components of relative motion 是两种加载途径，屈曲分析中二者的 motion 定义含义不同。
- **SLIPRING 忘记约束材料流自由度（DOF 10）**：皮带材料流不守恒，结果无意义。
- **Explicit 直接给初始位移**：Explicit 无静力预位移步，须用 reference lengths/angles 设置初始状态。

## 要点速记

1. 连接选型先看 basic components：平动（AXIAL/SLOT/CARTESIAN…）+ 转动（REVOLUTE/ALIGN/CARDAN…）。
2. 弹簧/阻尼/摩擦行为分别用 connector elasticity/damping/friction 定义。
3. 机构驱动用 connector actuation + 幅值曲线；验证基准是刚体起重机装配。
4. 扰动分析（屈曲）中 connector 同样可用，注意两种 actuation 的区别。
5. SLIPRING 不可伸长用高弹性模量近似；材料流自由度为 10。

## 关联

- **ch005**：cohesive/gasket 等其他连接类单元验证。
- **ch014**：动力学程序（implicit/explicit dynamic）验证。
- **外部概念**：多体动力学连接副、JOIN/CARTESIAN/CARDAN 运动学。
