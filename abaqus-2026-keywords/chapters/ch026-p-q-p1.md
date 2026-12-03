# Chapter 026: P, Q（1/3）

> 来源：Abaqus Keywords Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：*PAPERBOARD HARDENING · *PAPERBOARD PLASTICITY · *PAPERBOARD THICKNESS COMPRESSION ELASTIC · *PAPERBOARD THICKNESS COMPRESSION PLASTICITY · *PAPERBOARD TRANSVERSE SHEAR PLASTICITY · *PARAMETER · *PARAMETER DEPENDENCE · *PARAMETER SHAPE VARIATION · *PARAMETER TABLE · *PARAMETER TABLE TYPE · *PART · *PARTICLE GENERATOR 族 · *PARTICLE OUTLET(FLOW) · *PERFECTLY MATCHED LAYER · *PERIODIC · *PERIODIC MEDIA · *PERMANENT MAGNETIZATION · *PERMEABILITY · *PHYSICAL CONSTANTS · *PIEZOELECTRIC · *PIEZOELECTRIC DAMPING

## 核心要点
P/Q 第一段，五大块：纸板（paperboard）专用本构族、inp 参数化（*PARAMETER 族）、DEM/SPH/LKM 粒子发生器与出口、多孔介质渗透 *PERMEABILITY、压电材料 *PIEZOELECTRIC；另有 *PART、*PHYSICAL CONSTANTS 等高频基础 keyword。

## 关键概念
- **参数化输入**：*PARAMETER 用 Python 表达式定义参数；DEPENDENT/INDEPENDENT/TABLE 三参数联动实现表格插值参数；*PARAMETER DEPENDENCE 定义表格本体（NUMBER VALUES=因变量数+自变量数，因变量值在前）。
- **纸板模型**：面内塑性 *PAPERBOARD PLASTICITY（EXPONENT 必须正偶数）+ *PAPERBOARD HARDENING；厚度方向压缩弹塑性、横向剪切屈服面各由独立 keyword 定义。
- **渗透律**：*PERMEABILITY 先定义全饱和渗透率（TYPE=ISOTROPIC/ORTHOTROPIC/ANISOTROPIC，需 SPECIFIC 给湿液体重度），再重复本选项用 TYPE=SATURATION（k(s) 表）/TYPE=VELOCITY 修正非饱和/高速流。
- **压电**：*PIEZOELECTRIC 的 TYPE=S（应力系数，默认）/E（应变系数，剪切项对应工程剪应变），系数矩阵占三行。

## 命令与 API
| Keyword | 用途 | 关键参数/数据行 |
| --- | --- | --- |
| `*PARAMETER` | 定义 inp 参数 | 数据行为 Python 赋值表达式；表格依赖时 DEPENDENT=(...)、INDEPENDENT=(...)、TABLE=name 三者必须同写 |
| `*PARAMETER DEPENDENCE` | 参数依赖表 | 必需 NUMBER VALUES、TABLE=name；数据行每行给一组（因变量值在前、自变量值在后），行数任意 |
| `*PARAMETER SHAPE VARIATION` | 形状变化（形状灵敏度设计梯度） | 必需 PARAMETER=name；FILE（前次 BUCKLE/FREQUENCY/STATIC 结果，配 STEP、可选 INC/MODE/NSET，不支持 part instance 装配）或 INPUT 或直接数据行（节点 + 坐标三分量 + 法向三分量；SYSTEM=R/C/S 仅本选项内生效） |
| `*PARAMETER TABLE` / `*PARAMETER TABLE TYPE` | 表集合中的参数表 / 参数表类型（INTEGER/FLOAT/STRING） | *PARAMETER TABLE 只能作 *TABLE COLLECTION 或 *MATERIAL 的子选项 |
| `*PART` | 开始 part 定义 | 配 *END PART、*ASSEMBLY、*INSTANCE；无数据行 |
| `*PARTICLE GENERATOR` | DEM/SPH/LKM 粒子发生器（Explicit） | NAME、TYPE（PD3D/PC3D）、MAXIMUM NUMBER OF PARTICLES；LKM 加 CAVITY VOLUME、FLUID CAVITY REFNODE |
| `*PARTICLE GENERATOR FLOW` | 发生器入口速度与质量流率 | 必需 GENERATOR=name；DEFINITION=SPEED（默认）/NATURAL（SPH）；LKM：FLUID INFLATOR PROPERTY、FLOW AMPLITUDE、GENERATION TIME AMPLITUDE；MASS FLOW RATE TYPE=PER UNIT AREA（默认）/TOTAL；数据行：速度幅值名 + 各组分质量流率幅值名（顺序同 *PARTICLE GENERATOR MIXTURE，≤16/行） |
| `*PARTICLE GENERATOR INLET/MIXTURE`、`PARTICLE OUTLET`、`PARTICLE OUTLET FLOW` | 入口面/粒子组分配比/出口/出口无反射或压力边界 | 均 Explicit；出口族用于 SPH |
| `*PERFECTLY MATCHED LAYER` | PML 吸收层（Standard，声学/无限域） | 必需 ELSET、NAME；TYPE=CARTESIAN；数据行给定义域对角两点坐标 |
| `*PERIODIC` | 空腔辐射周期对称（Standard） | 必需 TYPE=2D/3D/ZDIR（轴对称）；NR（默认 2，镜像数=2×NR）；数据行给参考线/平面点 + 周期距离向量（向量须指向模型域内） |
| `*PERIODIC MEDIA` | 周期性介质（Explicit） | 数据行每段一行，从进口到出口排序 |
| `*PERMANENT MAGNETIZATION` | 永磁体矫顽力（Standard） | 仅配 *MAGNETIC PERMEABILITY（可再加 *NONLINEAR BH）；数据行给矫顽力向量 |
| `*PERMEABILITY` | 多孔介质渗透（Standard） | 全饱和必需 SPECIFIC=湿液体重度（FL⁻³）；STABILIZE（一阶全积分实体，默认系数 100，消除低渗透压力振荡）；ISOTROPIC 数据行：k（LT⁻¹）、孔隙比 e、温度、场变量；ORTHOTROPIC 给 3 主值；ANISOTROPIC 给 6 分量 |
| `*PHYSICAL CONSTANTS` | 物理常数 | ABSOLUTE ZERO（摄氏时 −273.15）、AVOGADRO NUMBER、BOLTZMANN、ELEMENTARY CHARGE、FARADAY CONSTANT、SPL REFERENCE PRESSURE（空气 20 μPa）、STEFAN BOLTZMANN、UNIVERSAL GAS CONSTANT；无数据行 |
| `*PIEZOELECTRIC` | 压电材料（Standard） | TYPE=S（默认）/E；数据行三行系数矩阵 + 温度/场变量 |
| `*PIEZOELECTRIC DAMPING` | 压电阻尼（Standard） | 必需互斥参数选刚度比例 Rayleigh 或结构阻尼（均可温度依赖）；可分位移/压电耦合/介电三部分；非 SIM 架构 Lanczos/Subspace 模态分析中被忽略 |
| `*PAPERBOARD PLASTICITY` 等五个 | 纸板本构（Standard/Explicit） | PLASTICITY 必需 EXPONENT（正偶数），数据行给拉/压塑性泊松比；THICKNESS COMPRESSION ELASTIC 必需 VOID RATIO=e₀；各屈服面 keyword 配套使用 |

## 代码示例
```
*PARAMETER
thk = 2.0
*PERMEABILITY, TYPE=ISOTROPIC, SPECIFIC=9800.
k, e, theta
*PERMEABILITY, TYPE=SATURATION
1.0, 1.0
0.5, 0.9
*PIEZOELECTRIC, TYPE=E
d11, d12, ..., d18
d21, ..., d28
d31, ..., d33, theta
```
- **说明**：参数定义；饱和各向同性渗透（重度 9800 N/m³）后紧跟饱和度修正表（s=1 时 k(s)=1）；压电应变系数矩阵三行输入。

## 常见误区
- **渗透定义顺序**：TYPE=SATURATION/VELOCITY 是对同一材料的重复调用，必须跟在 fully saturated 定义之后；饱和度表必须含 s=1 处 k(s)=1。
- **SPECIFIC 与重力**：要总压力解必须用 GRAV 分布载荷施加重力，且 SPECIFIC 必须非零正值。
- **表格参数不可再参数化**：*PARAMETER/*PARAMETER DEPENDENCE/*PARAMETER SHAPE VARIATION 数据行内的数值不能再引用参数。
- **PERIODIC 向量方向**：周期距离向量必须背离参考线/面指向模型域，反了会生成错误镜像空腔。
- **纸板 EXPONENT**：屈服函数指数必须是正偶数，奇数会被拒绝。

## 要点速记
1. 参数化三件套：*PARAMETER 定义、*PARAMETER DEPENDENCE 建表、DEPENDENT/INDEPENDENT/TABLE 联动引用。
2. *PERMEABILITY 先饱和后再叠加 SATURATION/VELOCITY 修正，SPECIFIC 不可省。
3. 物理常数不自动存在——辐射换热记得给 STEFAN BOLTZMANN，声学 SPL 记得给 SPL REFERENCE PRESSURE。
4. 粒子发生器流向：INLET 定面、MIXTURE 定组分、FLOW 定速度/质量流率、OUTLET(FLOW) 收粒子。
5. 形状灵敏度用 *PARAMETER SHAPE VARIATION 绑到设计参数上，可读屈曲/频率模态作形状基。
6. 压电 TYPE=E 的剪切系数对应工程剪应变，不是张量剪应变。

## 关联
- **ch022**：*MATERIAL 是 *PAPERBOARD */*PIEZOELECTRIC 的宿主；*MAGNETIC PERMEABILITY 配 *PERMANENT MAGNETIZATION。
- **ch014/ch015**：*FLUID CAVITY 与粒子发生器 LKM、*GEL/*MOISTURE SWELLING 与 *PERMEABILITY 同属多孔介质链条。
- **外部概念**：DEM/SPH/LKM 粒子法、PML 无限域、Butler-Volmer、纸板 ZD（厚度方向）响应。
