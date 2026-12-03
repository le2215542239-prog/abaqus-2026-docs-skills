# Chapter 38: Creating and analyzing a model using the Abaqus/CAE modules（26/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：热/电/流体/质量扩散类载荷编辑器（body heat flux、concentrated heat flux、inward volume acceleration、concentrated/surface pore fluid flow、concentrated/surface/body current、surface/body current density、concentrated/surface/body charge、concentrated/surface/body concentration flux、fluid pressure penetration、ion concentration flux、fluid surface current）与边界条件编辑器（symmetry/antisymmetry/encastre、displacement/rotation、velocity/angular velocity、acceleration/angular acceleration、connector displacement）

## 核心要点
本章覆盖 Load module 中非力学类载荷（Thermal、Fluid、Electrical/Magnetic、Mass diffusion 等 Category）的编辑器字段与单位，以及最常用的力学边界条件（对称/固支、位移/转角、速度、加速度、connector 位移）的操作方法。查"某非力学载荷单位与正值方向"或"某 BC 在编辑器里怎么填"时用本章。

## 关键概念
- **正值方向约定**：热流、电流、浓度流的正 magnitude 一律表示"流入"（into the body/surface）；例外是 concentrated pore fluid flow，正值表示流出（out of the body）。
- **User-defined 子程序载荷**：编辑器中输入的 Magnitude/分量仅作为数据传入子程序；还需到 **Job module → job editor → General tab** 指定子程序文件，且一个 job 只能指定一个子程序文件（多个子程序须合并）。
- **电流密度矢量（涡流分析）**：surface/body current density 需输入各分量的实部（in-phase）与虚部（out-of-phase），仅电磁模型可用；User-defined 分别用 UDSECURRENT（面）、UDECURRENT（体）。
- **Method 字段（BC）**：Specify Constraints / Specify magnitude（直接赋值）或 Fixed at Current Position / Fixed at current magnitude（固定为前一 general step 的终值）；仅当两种方法对所选 step 都有效时才出现。
- **Distribution（BC）**：Uniform / User-defined（DISP 子程序）/ analytical field；仅在创建步内可编辑，且 Abaqus/Explicit 分析中不可用。
- **CSYS（BC）**：默认全局坐标系；可在创建步内改用 datum coordinate system。

## 命令与 API
操作路径与 ch037 相同：**Load module → Create Load / Create Boundary Condition → Step → Category → Types for Selected Step → region → 编辑器**。本章载荷对应 Category：Thermal、Fluid、Electrical/Magnetic、Mass diffusion；BC 对应 Mechanical 等。

## 代码示例
本章为 GUI 操作指南，无代码示例。

## 参考表

### 非力学载荷编辑器

| 载荷类型 | Category | Magnitude 单位 | 正值含义 / 备注 |
|---|---|---|---|
| Body heat flux | Thermal | JT⁻¹L⁻³ | 热流入体；User-defined: DFLUX（仅 Standard） |
| Concentrated heat flux | Thermal | JT⁻¹ | 热流入节点；壳单元可在 **Degree of freedom** 填 11–31 |
| Inward volume acceleration | Thermal | L³T⁻² | 体积加速度 |
| Concentrated pore fluid flow | Fluid | L³T⁻¹ | **正值=流出**（与其他流类相反） |
| Surface pore fluid flow | Fluid | LT⁻¹ | 流入表面；土体分析；User-defined: DFLOW |
| Concentrated current | Electrical | CT⁻¹ | 电流流入节点 |
| Surface current | Electrical | CL⁻²T⁻¹ | 电流流入表面 |
| Body current | Electrical | CL⁻³T⁻¹ | 电流流入体 |
| Surface current density | Electrical/Magnetic | 分量实部+虚部 | 涡流分析、仅电磁模型；User-defined: UDSECURRENT |
| Body current density | Electrical/Magnetic | 分量实部+虚部 | 涡流分析、仅电磁模型；User-defined: UDECURRENT |
| Concentrated charge | Electrical/Magnetic | C | 电荷量 |
| Surface charge | Electrical/Magnetic | CL⁻² | 面电荷密度 |
| Body charge | Electrical/Magnetic | CL⁻³ | 体电荷密度 |
| Concentrated concentration flux | Mass diffusion | PL³T⁻¹ | 浓度流入节点 |
| Surface concentration flux | Mass diffusion | PLT⁻¹ | 浓度流入表面；User-defined: DFLUX |
| Body concentration flux | Mass diffusion | PT⁻¹ | 浓度流入体；User-defined: DFLUX |
| Fluid pressure penetration | Mechanical | FL⁻² + Critical pressure + Time period + Wetting type | Wetting type: LOCAL / WETTING ADVANCE（Explicit，需在表中定义 evolution region）；Time period 仅 Standard（不支持线性摄动） |
| Distributed ion concentration body flux | Electrical/Magnetic | JT⁻¹L⁻³（提取文本如此，疑沿用热流单位描述） | 电化学分析 |
| Ion concentration flux | Electrical/Magnetic | JT⁻¹（提取文本如此） | 正值=流入节点 |
| Fluid surface current | Fluid | CL⁻²T⁻¹ | 电流流入流体表面 |

注：三类 charge 载荷的 **Amplitude** 字段仅当该摄动步类型允许 amplitude 时出现。

### 力学边界条件编辑器

| BC 类型 | Category | 关键字段 | 注意事项 |
|---|---|---|---|
| Symmetry/Antisymmetry/Encastre | Mechanical | 选项：XSYMM (U1=UR2=UR3=0)、YSYMM、ZSYMM、XASYMM/YASYMM/ZASYMM（仅 Standard）、PINNED (U1=U2=U3=0)、ENCASTRE (U1=U2=U3=UR1=UR2=UR3=0)；CSYS | 只能在创建步编辑；屈曲步需选 **Use BC for** |
| Displacement/Rotation | Mechanical | Method: Specify Constraints / Fixed at Current Position；U1–U3、UR1–UR3 分量；CSYS | 2D 平面仅 U1、U2、UR3；广义平面应变单元的 U3/UR1/UR2 须用 Keywords Editor |
| Velocity/Angular velocity | Mechanical | V1–V3、VR1–VR3；Distribution（Explicit 不可用） | CSYS 仅创建步可改 |
| Acceleration/Angular acceleration | Mechanical | A1–A3、AR1–AR3；Distribution: Uniform/User-defined (DISP)/analytical field | Distribution 仅创建步可见，Explicit 不可用 |
| Connector displacement | Mechanical | Method + 各相对运动分量（仅所选 wires 公共分量） | 无文本框时 toggle on=固定为零（initial step）或固定为前一步终值；超 connector failure criteria 的位移会被忽略 |

## 常见误区
- **把 concentrated pore fluid flow 的正值当流入**：该载荷正值=流出，与 surface pore fluid flow（正值=流入）相反。
- **User-defined 载荷忘记在 job editor 指定子程序文件**：编辑器中的 magnitude 只是传入数据；且一个 job 只能挂一个子程序文件。
- **在 Abaqus/Explicit 步里找 BC 的 Distribution 选项**：不存在，仅 Standard 可用。
- **在非创建步修改 BC 的坐标系或 Distribution**：CSYS 与 Distribution 只能在创建 BC 的步中设置。
- **对广义平面应变单元在 CAE 里直接约束 U3/UR1/UR2**：CAE 不支持，须用 Keywords Editor。
- **charge 类载荷找不到 Amplitude 字段**：仅当摄动步类型允许 amplitude 时才显示，并非缺失。

## 要点速记
1. 热/电/浓度流正值=流入；孔隙流体集中流正值=流出——方向约定先查表再填数。
2. 壳单元集中热流默认 DOF 11，多温度自由度时改 Degree of freedom（11–31）。
3. 涡流分析的面/体电流密度按实部+虚部分量输入，且只在电磁模型出现。
4. BC 三件套：Method（定值/固定当前值）→ Distribution（Uniform/DISP/场）→ 分量值 + Amplitude。
5. 固支用 ENCASTRE，铰支用 PINNED，对称面用 XSYMM/YSYMM/ZSYMM；反对称仅 Standard。
6. Connector BC 只显示所选 wires 公共的相对运动分量，不够时换 wires 或改 connection type。

## 关联
- **ch037**：Load module 通用创建流程、符号含义、力学/热学载荷表。
- **ch039**：base motion、孔压/电位/声压等其余 BC 与 predefined fields。
- **外部概念**：用户子程序 DFLUX、DFLOW、DISP、UDSECURRENT、UDECURRENT；amplitude toolset。
