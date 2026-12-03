# Chapter 034: Creating and analyzing a model using the Abaqus/CAE modules（22/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：elastic foundation、cavity radiation（属性/视角系数/对称）、surface/concentrated film condition 与 radiation、actuator/sensor、contact mass scaling、接触属性选项（摩擦、pressure-overclosure、阻尼、cohesive 行为与损伤、VCCT 断裂准则、几何、热导/生热/辐射、电导/扩散）、film condition 与 cavity radiation 属性、hydraulic/pneumatic fluid cavity 属性

## 核心要点
本章覆盖 Interaction 模块剩余相互作用类型（热/声学/基础）与 **contact interaction property 编辑器**（菜单选 option，逐选项填数据）。查本章的场景：热辐射/对流边界、接触面热-电-力学行为、VCCT 裂纹扩展、流体腔属性。

## 关键概念
- **Elastic foundation**：仅初始步创建，不可停用；填 foundation stiffness per area。
- **Cavity radiation**：仅 heat transfer / coupled thermal-electrical 步；Definition 选 **Closed**（封闭腔）或 **Open**（给 Ambient temperature）；Blocking surface checks 选 All/None/Partial；heat reflection：Yes=灰体（每行给 property 或 Emissivity）、No=黑体；View factors：Accuracy tolerance 默认 0.05（封闭腔超差终止分析）、Infinitesimal facet area ratio 默认 64、Gauss integration points per edge 默认 3（1–5）、Lumped area distance-square 默认 5。
- **腔辐射对称**：Reflection / Periodic / **Cyclic**（Use cyclic symmetric + 总扇区数，扇区须拼成完整 360°；二维/三维有点位方向要求；轴对称不可用）。
- **Film condition / Radiation 相互作用**：仅在热传递、耦合温度-位移、热电、热电化学类步中定义；surface 型选面，concentrated 型选节点/顶点。
- **Actuator/sensor**：仅 Standard、仅初始步、单顶点；接口到 UEL 子程序——⚠ 高级用户功能。
- **Contact mass scaling**：仅 Explicit，创建后对所有后续步有效。

## 命令与 API（contact property editor 菜单选项）

在 contact property editor 菜单栏选选项，逐项配置：

| 选项 | 要点 |
| --- | --- |
| **Friction**（Mechanical→Friction） | Friction formulation：Penalty / Lagrange Multiplier（仅 Standard）等；Directionality；可勾 slip-rate / contact-pressure / temperature 依赖 |
| **Pressure-Overclosure** | **"Hard" Contact**（Standard=Lagrange、Explicit=penalty 执行；可关 Allow separation after contact 仅 Standard）；Constraint enforcement method：Default / **Augmented Lagrange (Standard)**（刚度值/scale factor/零压间隙）/ **Penalty (Standard)**（Linear 或 Nonlinear：Maximum stiffness value 等）；另可选 Linear、Tabular（分段线性）、**Scale Factor**（仅 Explicit general contact，基于默认刚度缩放） |
| **Damping** | Tangent fraction（Standard 默认 0.0、Explicit 默认 1.0）；曲线形状：**Step**（仅 Explicit，接触时常数）/ **Linear**（仅 Standard，c0 处从零线性升）/ **Bilinear**（仅 Standard，c0 达满值、c1 处归零） |
| **Cohesive behavior** | 表面黏聚行为（胶接/裂纹扩展的弹性粘接部分） |
| **Cohesive damage** | Initiation tab：Criterion 选 Maximum nominal stress / Maximum separation / Quadratic traction / Quadratic separation；勾 Specify damage evolution → Evolution tab：Type（Displacement/Energy）、Softening（Linear/Exponential/Tabular 仅位移型）、混合模式（Tabular / Power law / Benzeggagh-Kenane + 指数 η） |
| **Fracture criterion**（裂纹扩展） | Type：**VCCT** 或 **Enhanced VCCT**（均仅 Standard）；混合模式 BK / Power / Reeder；判据容差默认 0.2；失稳扩展容差默认 infinity；黏性正则化系数默认 0.0；填各模态裂纹萌生/扩展能量释放率 |
| **Geometric** | Standard：二维 out-of-plane 厚度或节点面截面积；Explicit：interfacial layer 厚度；Thickness 追踪选项 |
| **Thermal conductance** | Tabular（clearance/pressure 依赖两 tab 页；数据须从零间隙/零压力起，至少两点，末点后导通降零）或 User-defined（子程序 **GAPCON**） |
| **Heat generation** | 摩擦/电流耗能转热比例，默认 1.0 |
| **Radiation** | 主/次面 emissivity + view factor vs clearance 表（0–1，至少两点，零间隙起） |
| **Gap conductance（电）** | Tabular 或 User-defined（子程序 **GAPELECTR**） |
| **Gap diffusivity（电）** | Ion Concentration / Species Concentration 依赖；Cut Off Flow Across 截止间隙 |

其他属性创建（Interaction→Property→Create）：**Film condition**（膜系数 h 表）、**Cavity radiation**（emissivity 表）、**Fluid cavity→Hydraulic**（Fluid density + Fluid Bulk Modulus——Explicit 必填、Standard 可选）/ **Pneumatic**（Ideal gas molecular weight；Explicit 可勾 Specify molar heat capacity：Polynomial 五项系数或 Tabular）。

## 常见误区
- **热导/视角系数表不从零起**：必须从闭合间隙（零 clearance）开始，至少两对点；末点之后立即为零。
- **腔辐射封闭腔容差超差**：分析直接终止；检查面覆盖或放宽 Accuracy tolerance。
- **cyclic symmetry 扇区数不成整圆**：必须拼满 360°，改扇区数要重建几何。
- **film/radiation 建在非热步**：只有热传递/耦合类步可选这些类型。
- **Standard 用 Step 型阻尼曲线**：Step 仅 Explicit；Standard 用 Linear/Bilinear。

## 要点速记
1. 接触热行为三件套：thermal conductance + heat generation + radiation，按需组合。
2. VCCT/Enhanced VCCT 裂纹扩展只在 Standard，且须配合 cohesive 行为与初始部分粘接面对。
3. 灰体辐射每个腔面给 emissivity（可直接填数值，CAE 自动建默认属性）。
4. 液压腔给密度+体积模量；气压腔给分子量（Explicit 加热容）。
5. 接触阻尼 Standard 默认不切向，需要时显式给 Tangent fraction。
6. 自定义热导/电导用 GAPCON/GAPELECTR 子程序，job 中指定文件。

## 关联
- **ch033**：相互作用的创建步骤与接触指派。
- **ch035**：fluid exchange/inflator 等其余属性与约束定义。
- **ch021**：材料级损伤演化（与 cohesive damage 选项同源概念）。
- **外部概念**：UEL、GAPCON/GAPELECTR、Benzeggagh-Kenane 准则、视角系数计算。
