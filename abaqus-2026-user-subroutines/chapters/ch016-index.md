# Chapter 016: Index

> 来源：Abaqus User Subroutines Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：User Subroutines Index；User subroutine functions listing

## 核心要点
本章是全部 Abaqus 用户子程序的索引：先按功能分组反查子程序名（Standard / Explicit 两表），再按子程序名字母序给出每个子程序的一句话功能说明。已知需求找子程序、或已知子程序名查用途时查阅。

## 关键概念
- **功能索引**：从建模需求（如 Loads, Thermal）反查可用的用户子程序名。
- **功能列表**：按字母序的 Name → Function 说明表，Standard 与 Explicit 各一张。
- **命名规律**：Abaqus/Explicit 子程序多以 V 开头（VUMAT、VDLOAD…），Standard 无此前缀；VU* 系列多为成块（nblock）处理。

## 命令与 API

### Abaqus/Standard 用户子程序功能索引

| 功能 | 相关用户子程序 |
|---|---|
| Amplitudes, User-defined | UAMP |
| Boundary Conditions | DISP, UDEMPOTENTIAL |
| Constraints | MPC |
| Contact Behavior | FRIC, FRIC_COEF, GAPCON, GAPELECTR, UINTER, UMIXMODEFATIGUE, UXFEMCRACK |
| Contact Surfaces | RSURFU |
| Design Response | UELEMDRESP |
| Eigenstrain | UEIGENSTRAIN |
| Element Activation | UEPACTIVATIONFACET, UEPACTIVATIONSETUP, UEPACTIVATIONVOL |
| Element Output | UVARM, UVAREL |
| Elements, User-Defined | UEL, UELMAT |
| Fields, Predefined | UFIELD, UMASFL, UPRESS, USDFLD, UTEMP |
| Fluid Pipe Section Behavior | UFLUIDCONNECTORLOSS, UFLUIDCONNECTORVALVE, UFLUIDPIPEFRICTION |
| Intercalation and Aging Currents（多孔电极电池仿真） | UECHEMECDBV, UECHEMECDDISS, UECHEMECDLPL, UECHEMECDSEI, UECHEMECDSEIREFORM, UEREF |
| Initial Conditions | HARDINI, SDVINI, SIGINI, UPOREP, VOIDRI |
| Interfacing with External Resources | UEXTERNALDB, URDFIL |
| Internal Source Generation, User-Defined | UINTFLUXGEN |
| Loads, Distributed | DLOAD, UTRACLOAD |
| Loads, Electromagnetic | DECURRENT, UDECURRENT, UDSECURRENT |
| Loads, Thermal | FILM, HETVAL, UMDFLUX, UMDFLUXSETUP |
| Material Properties | CREEP, UANISOHYPER_INV, UANISOHYPER_STRAIN, UCOHESIVEOFFSET, UCREEPNETWORK, UCUREUDMGINI, UEXPAN, UFLUID, UFLUIDLEAKOFF, UHARD, UHYPEL, UHYPER, UHYPER_STRETCH, UMULLINS, USUPERELASHARDMOD, UTRS, UTRSNETWORK, UXFEMNONLOCALWEIGHT |
| Materials, User-Defined | UCOUPLEDCONSTRESP, UMAT, UMATHT |
| Motion, Prescribed | UMESHMOTION, UMOTION |
| Orientation | ORIENT |
| Pore Fluid Flow | DFLOW, DFLUX, FLOW |
| Random Response | UCORR, UPSD |
| Shell Section Behavior | UGENS |
| Slurry Transportation | USETTLING |
| Wave Kinematics | UWAVE |

### Abaqus/Explicit 用户子程序功能索引

| 功能 | 相关用户子程序 |
|---|---|
| Amplitudes, User-defined | VUAMP |
| Boundary Conditions | VDISP |
| Contact Behavior | VFRIC, VFRIC_COEF, VFRICTION, VUINTER, VUINTERACTION |
| Elements, User-defined | VUEL |
| Fields, Predefined | VUFIELD, VUSDFLD, VUTEMP |
| Fluid Exchange, User-defined | VUFLUIDEXCH, VUFLUIDEXCHEFFAREA |
| Initial Conditions | VSDVINI |
| Interfacing with External Resources | VEXTERNALDB |
| Loads, Distributed | VDLOAD |
| Loads, Thermal | VDFLUX, VHETVAL, VFILM |
| Material Properties | VFABRIC, VUANISOHYPER_INV, VUANISOHYPER_STRAIN, VUCHARLENGTH, VUCREEPNETWORK, VUEOS, VUEXPAN, VUHARD, VUMULLINS, VUSUPERELASHARDMOD, VUTRS, VUTRSNETWORK, VUVISCOSITY |
| Materials, User-defined | VUMAT, VUMATHT |
| Shell Section Behavior | VUGENS |
| Wave Kinematics | VWAVE |

## 参考表

### Abaqus/Standard 子程序功能列表（字母序，功能为压缩译述）

| Name | 功能 |
|---|---|
| CREEP | 定义时间相关粘塑性行为（蠕变与膨胀） |
| DECURRENT | 定义电流密度大小（位置、时间、单元号、场变量的函数），用于热电/热-电-位移/热电化学耦合分析 |
| DFLOW | 固结分析中的非均布孔隙流体速度 |
| DFLUX | 热传导或质量扩散分析中的非均布分布通量 |
| DISP | 指定位移边界条件 |
| DLOAD | 非均布分布载荷 |
| FILM | 热传导分析的非均布膜系数与汇温度 |
| FLOW | 固结分析的非均布渗流系数与汇孔压 |
| FRIC | 接触面摩擦行为 |
| FRIC_COEF | 接触面摩擦系数 |
| GAPCON | 接触面/节点间热传导（热-位移、热电结构耦合或纯热传导） |
| GAPELECTR | 面间电导（热电/热电结构耦合） |
| HARDINI | 初始等效塑性应变与初始背应力张量 |
| HETVAL | 热传导分析的内部生热 |
| MPC | 多点约束 |
| ORIENT | 局部材料方向/运动耦合局部方向/惯性释放刚体方向的 orientation |
| RSURFU | 定义刚面 |
| SDVINI | 初始解相关状态变量场 |
| SIGINI | 初始应力场 |
| UAMP | 指定幅值 |
| UANISOHYPER_INV | 不变量形式的各向异性超弹性 |
| UANISOHYPER_STRAIN | 基于 Green 应变的各向异性超弹性 |
| UCOHESIVEOFFSET | 孔压 cohesive 单元的 cohesive offset |
| UCORR | 随机响应载荷的互相关性质 |
| UCOUPLEDCONSTRESP | 基于不同物理场的全耦合本构响应 |
| UCREEPNETWORK | 并行流变框架（PRF）模型的蠕变 |
| UCURE | 固化动力学（cure kinetics） |
| UDAMAGEMF | 平均场均匀化复合材料的宏观损伤演化 |
| UDECURRENT | 涡流/静磁分析的非均布体电流密度 |
| UDEMPOTENTIAL | 涡流/静磁分析表面非均布磁矢势 |
| UDMGINI | 损伤起始准则 |
| UDSECURRENT | 涡流/静磁分析的非均布面电流密度 |
| UECHEMECDBV | 多孔电极电化学分析的 Butler-Volmer 嵌入电流 |
| UECHEMECDDISS | 电极溶解老化电流 |
| UECHEMECDLPL | 析锂（LPL）老化电流 |
| UECHEMECDSEI | SEI 老化电流 |
| UECHEMECDSEIREFORM | SEI 重整电流 |
| UEIGENSTRAIN | 不同物理场产生的特征应变 |
| UEL | 定义单元 |
| UELEMDRESP | 单元设计响应及其导数 |
| UELMAT | 可访问 Abaqus 材料的自定义单元 |
| UEPACTIVATIONFACET | 单元激活时对流/辐射冷却作用的面积分数 |
| UEPACTIVATIONSETUP | 与 toolpath-mesh 模块交互并指定可激活单元列表 |
| UEPACTIVATIONVOL | 单元激活时加入的材料体积分数 |
| UEREF | 开路电势（OCP） |
| UEXPAN | 增量热应变或场应变 |
| UEXTERNALDB | 管理用户外部数据库、计算模型无关历史信息 |
| UFIELD | 预定义场变量 |
| UFLUID | 静水流体单元的密度与柔度 |
| UFLUIDCONNECTORLOSS | 流体管路连接单元的损失系数 |
| UFLUIDCONNECTORVALVE | 流体管路连接单元的阀门开度 |
| UFLUIDLEAKOFF | 孔压 cohesive 单元的滤失系数 |
| UFLUIDPIPEFRICTION | 流体管单元的摩擦系数 |
| UGENS | 壳截面的力学行为 |
| UHARD | 各向同性/混合硬化模型的屈服面尺寸与硬化参数 |
| UHYPEL | 亚弹性（hypoelastic）应力-应变关系 |
| UHYPER | 超弹性材料 |
| UHYPER_STRETCH | 主伸长形式的超弹性材料 |
| UINTER | 接触面表面相互作用行为 |
| UINTFLUXGEN | 不同物理场产生的材料内部生热 |
| UMASFL | 对流/扩散热传导的规定质量流率 |
| UMAT | 材料力学行为 |
| UMATHT | 材料热行为 |
| UMDFLUX | 热传导分析中移动或静止的非均布热通量 |
| UMDFLUXSETUP | 与 toolpath-mesh 模块通信并指定受移动通量载荷的单元 |
| UMESHMOTION | 自适应网格时的网格运动约束 |
| UMIXMODEFATIGUE | 疲劳裂纹扩展的混合型 Paris 定律 |
| UMOTION | 空腔辐射热传导/稳态传输分析中的运动 |
| UMULLINS | Mullins 效应的损伤变量 |
| UPOREP | 初始孔隙压力 |
| UPRESS | 规定等效应力（压力）条件 |
| UPSD | 随机响应载荷的频率依赖 |
| URDFIL | 读结果文件 |
| USDFLD | 重定义材料点场变量 |
| USETTLING | 浆体输送分析的沉降速度场 |
| USUPERELASHARDMOD | 随塑性应变修改超弹性模型常数 |
| UTEMP | 规定温度 |
| UTRACLOAD | 非均布面力载荷 |
| UTRS | 粘弹性材料的折合时移函数 |
| UTRSNETWORK | PRF 模型的折合时移函数 |
| UVAREL / UVARM | 生成单元输出 |
| UWAVE | 波浪运动学 |
| UXFEMCRACK | 小滑动富集单元开裂面间相互作用 |
| UXFEMNONLOCALWEIGHT | 裂纹扩展方向平均应力/应变的权函数 |
| VOIDRI | 初始孔隙比 |

### Abaqus/Explicit 子程序功能列表（字母序）

| Name | 功能 |
|---|---|
| VDFLUX | 显式动态热-位移耦合的非均布分布通量 |
| VDISP | 指定边界条件 |
| VDLOAD | 非均布分布载荷 |
| VEXTERNALDB | 在分析关键时刻与用户子程序/外部程序交换数据 |
| VFABRIC | 织物（fabric）材料行为 |
| VFILM | 非均布膜系数与汇温度 |
| VFRIC / VFRICTION | 接触面摩擦行为 |
| VFRIC_COEF | 接触面摩擦系数 |
| VHETVAL | 内部生热 |
| VSDVINI | 初始解相关状态变量场 |
| VUAMP | 指定幅值 |
| VUANISOHYPER_INV / VUANISOHYPER_STRAIN | 各向异性超弹性（不变量形式 / 基于 Green 应变） |
| VUCHARLENGTH | 材料点特征单元长度 |
| VUCREEPNETWORK | PRF 模型的蠕变 |
| VUEL | 定义单元 |
| VUEOS | 状态方程材料模型 |
| VUEXPAN | 热应变增量 |
| VUFIELD | 预定义场变量 |
| VUFLUIDEXCH | 流体交换的质量流率/热能流率 |
| VUFLUIDEXCHEFFAREA | 流体交换有效面积 |
| VUGENS | 壳截面力学行为 |
| VUHARD | 屈服面尺寸与硬化参数 |
| VUHYPER | 不变量形式各向同性超弹性 |
| VUINTER | 接触面相互作用 |
| VUINTERACTION | general contact 算法的面间接触相互作用 |
| VUMAT / VUMATHT | 材料力学 / 热行为 |
| VUMULLINS | Mullins 效应损伤变量 |
| VUSDFLD | 重定义材料点场变量 |
| VUSUPERELASHARDMOD | 随塑性应变修改超弹性模型常数 |
| VUTEMP | 节点规定温度 |
| VUTRS / VUTRSNETWORK | 粘弹性 / PRF 模型的折合时移函数 |
| VUVISCOSITY | EOS 模型的剪切粘度 |
| VWAVE | 波浪运动学 |

## 常见误区
- **Standard 子程序用于 Explicit**：两套子程序不通用；Explicit 用对应的 V* 版本，没有 V* 版本的功能多半在 Explicit 不可用。
- **功能索引表遗漏核对**：个别索引条目与字母序列表用词略有差异（如索引中 Material Properties 含 `UCUREUDMGINI`，而字母序列表中分列 `UCURE` 与 `UDMGINI`），以字母序功能列表为准。

## 要点速记
1. 先按功能表反查子程序名，再按字母序表确认功能，最后查对应章节签名。
2. Explicit 子程序以 V 开头且多按块（nblock）处理数据。
3. 电池/电化学专用：UECHEMECD* 系列与 UEREF（Standard 独有）。
4. 单元激活/移动热源：UEPACTIVATION* 与 UMDFLUX/UMDFLUXSETUP，配合第 15 章 toolpath-mesh 例程。

## 关联
- **ch013 / ch014**：材料点数据 utility routines，常与 USDFLD/VUSDFLD/UVARM 同用。
- **ch015**：UEPACTIVATIONSETUP、UMDFLUXSETUP 涉及的 Ptk* 例程。
- **外部概念**：Abaqus/Standard 与 Abaqus/Explicit Output Variable Identifiers。
