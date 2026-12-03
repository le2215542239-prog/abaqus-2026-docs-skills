# Chapter 046: Miscellaneous Options / Miscellaneous modeling options

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Adaptive mesh for solid elements in Abaqus/Standard；Adjusting nodal coordinates；Amplitude；Spatially varying element properties；Display-only part instance；Geostatic equilibrium with unknown initial stress；Geometric imperfection and parameter shape variation；Field variables directly in input file；Inertia-based load balancing；Cutting surface；Matrix input；User-defined coordinate system；Pre-tension section；Radiation view factor symmetries and blocking；Release rotational DOFs；Extrapolation；Surface-based fluid cavities；Temperature/field/pressure stress/pore pressure values；Coupled pore-thermal elements

## 核心要点
本章是杂项建模选项的验证合集：Standard 自适应网格（ALE）、节点坐标调整、amplitude 族、distributions 定义空间变化属性、display body、geostatic 平衡、几何缺陷、惯性释放、切割面、矩阵输入、局部坐标系、预紧截面、辐射角系数对称性、转动自由度释放、外推、流体腔、温度/场变量/压力传递、孔-热耦合单元。使用这些"选项级"功能前查对应验证算例。

## 关键概念
- **Standard adaptive mesh（ALE）**：两大类算例——punch indentation（CPE3(H)/CPS3/CPS4/CAX3(H)/CAX4(H)，含 `_gv` 体积平滑+几何增强变体与 surface-to-surface 接触变体）与 gravity 悬臂（CPS4T/CPE4T(H)/CPE4P(H)/CAX4T(H)/CAX4P(H)/C3D8 全系含 P/T/H/R 变体）；UMESHMOTION 子程序实现 cavity/uniform ablation；`ale_constraint*.inp` 验证自适应域中边界条件正确施加。
- **adjust nodal coordinates**：耦合参考节点调整到对应面；新坐标打印到 .dat 核验。
- **amplitude 族**：tabular（非固定时间增量，时间-幅值对）、equally spaced（固定增量）、periodic（Fourier 级数）、modulated（两个正弦乘积）、exponential decay、smooth step（五阶多项式平滑 ramp）、solution dependent（仅 Standard；唯一解参数为最大等效蠕变应变率，与目标蠕变应变率比较）。动态分析中若幅值描述位移/速度，需要函数的导数与积分；三角/指数/五阶多项式类导数连续可用（部分限制在提取文本中截断）。
- **distributions（空间变化单元属性）**：壳/膜的厚度、offset、材料方向、截面刚度；基准是多重 section 指定的等效参考模型。Standard 九步多步序列：frequency→SSD(modal)→modal dynamic→direct SSD→subspace SSD→random response→response spectrum→NLGEOM static→load case static（体力/重力/离心力）；膜模型先加初始 static 步消初始应力；Explicit 用单 NLGEOM 动态步。composite 壳还分布层厚与层角；截面刚度分布可从独立 inp 读入。
- **display-only part instance**：display 实例不参与分析；验证其引用其他实例 0/1/3 个节点的情形。
- **geostatic（未知初始应力）**：单元素孔压+分布载荷；覆盖 CAX4P…C3D20RPH 各阶孔压单元（elastic/porous elastic，线性变化孔压）及 extended Cam-clay/Mohr-Coulomb（零孔压）；含 restart；最大位移绝对值在限值内，与非自动增量结果接近或相同。
- **geometric imperfection / parameter shape variation**：三种定义法——直接给值、特征模态线性叠加、用 static 分析结果；扰动后节点坐标核验。
- **inertia relief**：Standard static 与 direct-integration implicit dynamic。算例：汽车悬架 A-arm（B31，判载荷是否平衡）；火箭装配/起飞（CAX4，预紧螺栓+重力+推力压力+惯性释放，NLGEOM）；潜艇（CPE4，52.5 m 水深重力+静水压，无任何 BC，冲击波压力 ramp）；飞机自由体多 load case；吊车架子结构（T2D2）。给出刚体加速度与平衡载荷。
- **cutting surface**：用平面切单元集生成类横截面（facet/edge/end 逼近），用于预紧与跨面力/力矩输出；覆盖实体/结构/传热/刚体单元，CAE 可视化核验。
- **matrix input（稀疏矩阵直接输入，Standard）**：桁架扰动分析、梁多 load case（TIEMPC 与 equation constraint 连矩阵节点）、矩阵表示的 CPE4 大滑移接触（node-based secondary）、C3D6 面载与预定义温度（矩阵节点温度不影响矩阵行为、共享节点产生正确热应变）、diving board（壳+支撑换成稀疏刚度/刚度+质量矩阵）。全部与单元模型对照。
- **user-defined coordinate system**：S4R 材料方向；基准值：应力分量 1499.9/499.97/−865.97，主应力 2000.0/0.0 等；`xorisrdc.inp` 用局部坐标方向输入。
- **pre-tension section**：预紧力（集中力）或拧紧量（位移）施加装配载荷；第一步预紧、第二步继续加载验证 tightening 保持；截面总力与参考节点反力精确相等；含 submodel（截面全在边界内）与 substructure（保留自由度属截面）算例；完整应用见螺栓法兰连接算例。
- **radiation view factor 对称与 blocking**：无解析解，验证策略是全模型 vs 反射/循环/周期对称模型互比；方管（2D/3D、含 blocking）、方截面管环（DCAX4）、无限立方体阵列（周期对称 NR 重复数）、套管翅片管（周期+循环对称）。
- **release rotational DOFs**：梁中点释放转角构成铰接；与等效 MPC 模型（节点 2/3 分离+MPC）结果相同；线性与 NLGEOM 两步。
- **extrapolation**：linear/parabolic/关闭三种外推，45° 面内转动模型；parabolic 比 linear 省时；restart 传递解历史信息正确。
- **surface-based fluid cavity**：流体行为（等温/绝热气动、液压，含附加坡/最小体积）；气-结构相互作用（体积改变→腔压→节点反力）；fluid exchange（腔-环境/腔-腔，单气/混合气/液压，与 Fluid Exchange Definition 控制方程解析解对照）；fluid inflator 四种属性类型（mass flow+温度、tank volume、dual pressure、mass flow+压力；dual pressure 因热容温度依赖结果不同）。
- **温度/场变量/压力传递**：七组——热→结构结果文件传递（truss，`xtfvtrt*`/`xtfvtrs*` 系列，含幅值设置优先于初始条件、数据线优先于结果文件、OP=NEW 回 ramp、时间缩放）；复合壳层间温度（三层壳：425°/373.2°/336.8°/287.5°，层内线性）；一阶热分析→二阶应力分析的 midside 节点温度插值（逐棱线性）；异网格温度插值（仅 output database）；用户指定区域的异网格插值（DRIVING ELSETS 解决窄缝两侧 parent element 歧义）；质量扩散分析中温度+pressure stress 组合（六步序列）；SDV 作为场变量从热分析传入（record key 201 第二属性）；ODB 标量节点输出（温度/归一化浓度/电位）读入场变量并驱动 volumetric expansion；预定义孔压场（无孔压自由度，与耦合孔压扩散/应力分析对照）。
- **coupled pore-thermal 单元**（C3D8PT/C3D10MPT/COD2D4PT/COD3D8PT）：稳态传热、孔隙流体对流换热、潜热、解映射。

## 命令与 API
- `*AMPLITUDE`（tabular/equally spaced/periodic/modulated/exponential decay/smooth step/solution dependent）
- `*DISTRIBUTION`；`*IMPERFECTION`；`*PRE-TENSION SECTION`；`*MATRIX INPUT`；`*ORIENTATION`；`*RELEASE`；`*FLUID CAVITY` / `*FLUID EXCHANGE` / `*FLUID INFLATOR`
- `*TEMPERATURE` / `*FIELD` / pressure stress / pore pressure 预定义场；OP=NEW
- UMESHMOTION 子程序（ALE ablation）
- 代表输入文件族：`ale_*`、`distrib_*`、`xtfvtr*`、`xpresspt.inp`、`xorisrdc.inp`

## 常见误区
- **把显示实例当作分析对象**：display-only 实例不进入分析。
- **异网格温度映射不指定区域**：窄缝附近 parent element 选择歧义导致温度错配——必须用 DRIVING ELSETS/用户指定区域。
- **以为矩阵节点上的预定义温度会影响矩阵**：矩阵无热行为；只有共享节点向单元传递正确热应变。
- **同变量多重定义**：温度/场变量既有数据线又有结果文件时数据线优先；初始条件在幅值设置下被忽略。
- **dual pressure inflator 与其他类型结果不一致即误判错误**：热容温度依赖本身就会导致差异。

## 要点速记
1. 每类选项的验证基准是"等效参考模型"（多 section、单元模型、解析解）。
2. amplitude 用于动态位移/速度时确认导数可用；solution dependent 仅 Standard 且只有蠕变应变率参数。
3. inertia relief 用于无外载平衡信息的自由体；输出刚体加速度与平衡载荷。
4. 预紧截面第二步必须验证 tightening 保持；总力对照参考节点反力。
5. 辐射对称验证无解析解，只能靠对称模型与全模型互比。
6. ALE Standard 算例按 punch indentation 与 gravity cantilever 两族检索，`_gv` 后缀为体积平滑+几何增强变体。

## 关联
- **ch031**：Adaptive remeshing（ALE 在 Explicit/误差指示器侧）
- **ch039**：Interference fit（螺栓预紧相关）
- **ch044**：UTEMP/UFIELD（子程序方式设置场变量的对照）
- **ch047**：Miscellaneous output options（跨截面力输出等）
- **外部概念**：Arbitrary Lagrangian-Eulerian、view factor、cavity radiation
