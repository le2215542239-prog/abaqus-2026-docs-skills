# Chapter 088: Appendix

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus keyword browser table、Keyword support from the input file reader、Special element types、图形符号表（载荷/边界条件/预定义场、相互作用/约束/connector、特殊工程特征、Visualization 模块）、Element and output variable support

## 核心要点
附录是四张速查表：① keyword → CAE 模块/工具集对照（找某个 keyword 在 CAE 哪里实现）；② input file reader 对各 keyword 参数的支持范围；③ Abaqus/CAE 各模块图形符号（形状+颜色）图例；④ ODB 中特殊单元类型与 CAE 不支持的输出变量。

## 关键概念
- **Keyword browser table**：每个 keyword 标注对应模块（Property/Interaction/Load/Step/Mesh/Assembly/Part/Job/Set/Surface/Filter/Amplitude toolset）或 `Unsupported`、`Not applicable`。不支持的 keyword 大多可用 **Keywords Editor**（Edit Keywords）手工加入模型。
- **Input file reader 支持**：列出导入 inp 时每个 keyword 被支持的参数；`Not supported` 即整个 keyword 不导入；参数列表中 `(All values except ...)` 表示部分取值不支持（如 AMPLITUDE 不支持 BUBBLE、BEAM SECTION 不支持 ELBOW、ELASTIC 不支持 SHORT FIBER）。
- **结果文件类 keyword 一律不支持**：`*FILE FORMAT`、`*NODE FILE`、`*EL FILE`、`*ENERGY FILE`、`*CONTACT FILE`、`*MODAL FILE`、`*RADIATION FILE` 等——CAE 只从 ODB 读结果；`*PRINT` 类（dat 输出）同样不支持。

## 参考表 1：keyword → 模块（高频节选）
| Keyword | CAE 位置 |
|---|---|
| *BOUNDARY | Load 模块（不支持 fluid cavity pressure 与 generalized plane strain 边界） |
| *CLOAD/*DLOAD/*DSLOAD/*CFLUX/*DFLUX/*DSFLUX/*CECHARGE 等载荷 | Load 模块 |
| *INITIAL CONDITIONS | Load 模块（TYPE 不支持 ACOUSTIC STATIC PRESSURE、CONCENTRATION、MASS FLOW RATE、POROSITY、PRESSURE STRESS、RELATIVE DENSITY、SOLUTION、SPECIFIC ENERGY） |
| *TEMPERATURE/*FIELD/*PREDEFINED FIELD 类 | Load 模块 |
| *MATERIAL 及全部材料行为（*ELASTIC/*PLASTIC/*HYPERELASTIC/*DAMAGE INITIATION…） | Property 模块 |
| *SOLID/*SHELL/*BEAM/*MEMBRANE/*COHESIVE/*GASKET/*SURFACE SECTION | Property 模块 |
| *DISTRIBUTION/*DISTRIBUTION TABLE | Property 模块 |
| *CONTACT PAIR/*CONTACT(INCLUSIONS/EXCLUSIONS/CONTROLS…)、*SURFACE INTERACTION、*TIE、*COUPLING、*EMBEDDED ELEMENT、*FASTENER、*MPC、*EQUATION、*RIGID BODY、*ENRICHMENT | Interaction 模块（*EQUATION 仅支持数据行含节点集） |
| 分析步（*STATIC/*DYNAMIC/*FREQUENCY/*HEAT TRANSFER/*SOILS/*GEOSTATIC/*VISCO/*BUCKLE/*STEADY STATE DYNAMICS/*MODAL DYNAMIC/*RANDOM RESPONSE/*RESPONSE SPECTRUM/*DIRECT CYCLIC/*SUBSTRUCTURE GENERATE…） | Step 模块 |
| *OUTPUT/*ELEMENT OUTPUT/*NODE OUTPUT/*CONTACT OUTPUT/*ENERGY OUTPUT/*INTEGRATED OUTPUT/*RADIATION OUTPUT | Step 模块（输出请求编辑器） |
| *AMPLITUDE/*BASELINE CORRECTION/*SPECTRUM | Amplitude toolset（不支持 bubble loading） |
| *FILTER | Filter toolset |
| *ELSET/*NSET | Set toolset；*SURFACE 仅 element-based（node-based 导入后按集合处理） |
| *NODE/*ELEMENT/*HOURGLASS STIFFNESS/*SECTION CONTROLS | Mesh 模块 |
| *PART/*END PART/*ASSEMBLY/*END ASSEMBLY/*INSTANCE/*END INSTANCE | Part/Assembly 模块 |
| *HEADING | Job 模块；*RESTART：Step 模块存 restart 数据、Job 模块做 restart 分析 |
| *NGEN/*NFILL/*NMAP/*ELGEN/*ELCOPY/*NCOPY | Not applicable——CAE 划分网格/草图复制/实例化替代 |
| *SPRING/*DASHPOT/*MASS/*ROTARY INERTIA/*HEATCAP | Property+Interaction 模块；仅线性且不含场变量；非线性须用 connector |

## 参考表 2：图形符号图例（形状/颜色）
- **载荷**：箭头为主——concentrated force/body force/gravity/bolt load=黄，moment=violet，pressure/traction=pink，rotational body force 与惯性释放（球+箭头）=绿；热/电/质量扩散类用 square（黄/绿/白）与 circle。
- **边界条件**：对称/位移/connector 位移箭头——自由度 1–3 橙色、4–6 蓝色；速度类 sandy brown（1–3）/magenta（4–6）；加速度黄/蓝；substructure retained DOF 定义中=蓝箭头、使用期=蓝十字；温度/孔压/声压等=square 黄；Eulerian boundary=绿箭头。
- **预定义场**：速度=箭头 sandy brown；应力/geostatic=蓝 circle；hardening=magenta circle；材料指派=sandy brown circle；初始状态=黄 circle；fluid cavity pressure=绿 diamond。
- **相互作用**：多为黄 square（接触、model change、cyclic symmetry、elastic foundation、cavity radiation、film/radiation、acoustic impedance、incident wave 另加 source/standoff 点）；fluid cavity=绿 filled circle+square；co-simulation=magenta filled circle；pressure penetration 2D=绿箭头、3D=绿三角。
- **约束**：tie/rigid body/shell-to-solid/embedded/equation=黄 circle；coupling=pink circle+灰线；MPC=绿 circle+绿线。
- **Connector**：wire 第一点橙 square、第二点黄 triangle、方向 triad 与标签橙色。
- **工程特征**：crack front=绿十字；fastener assembled=浅绿 square、point-based=绿 square、discrete=绿 circle；point mass/nonstructural mass=绿 filled square；spring/dashpot=品红球+连线（连地=单品红球），带 K/C 标签；优化：design area=绿 diamond、geometric restriction=品红 circle、stop condition=黄 square。
- **Visualization**：两节点 dashpot/spring 有专用符号（曲线细化全开时退化为直线）；刚面参考节点=十字；tracer particle=方框内十字。

## 参考表 3：ODB 特殊单元类型
`ARSC/ARSR/ARSSE/ARSSS`（解析刚面：圆柱/旋转/拉伸/分段）；`LSURF1–6`（面上的 2/3 节点线、二次三角面）；`PSURF1–3`（面上节点）；`QSURF1–3`（3D 面 4/8/9 节点 facet）；`TSURF1`（3/6 节点三角 facet）；`RNODE2D/RNODE3D`（参考节点）。

## 参考表 4：CAE 不支持的后处理输出变量（节选）
当前值类：`CHRGS/ECURS/FILM/FLUXS/FOUND/LOADS/RAD`；混凝土：`CONF/CRACK`；模态相位：`GPU/GPV/GPA`、`PH*` 系列（PHS/PHE/PHPOT/PPOR/PU/PRF/PTU 等 steady-state 幅值相位）；截面量：`SOAREA/SOCF/SOD/SOE/SOF/SOH/SOM/SOP`、`MAXSS`；ITS substresses `SS/SSn`；`SSAVGn` 壳截面平均应力；`SJP`（须用 contour averaging 获得）；connector 的 steady-state 输出与 user element 单元输出也不支持。

## 常见误区
- **在 CAE 找 dat/res 输出控制**：CAE 只写 ODB，*PRINT/*FILE 类不支持。
- **导入 inp 后期望 node-based surface 仍是 surface**：会被当成 set。
- **关键词在 CAE 界面找不到即放弃**：多数 unsupported keyword 可用 Edit Keywords 加入。

## 要点速记
1. 不知道某 keyword 在哪定义，先查 keyword browser table 的 Module 列。
2. 导入 inp 前查 input file reader 支持表，不被支持的参数会被丢弃。
3. 看图认符号：先形状（箭头/方/圆/十字/菱形）后颜色。
4. 自由度 1–3 与 4–6 的边界符号颜色不同（橙/蓝）。
5. 不支持的输出变量改用 ODB 可用变量或 contour averaging 等替代手段。

## 关联
- **ch010**：Edit Keywords（Model → Edit Keywords）添加 unsupported keywords。
- **ch083**：属性符号的显示控制（Attribute 页）。
- **外部概念**：Abaqus Keywords 指南（完整 keyword 语法）；Abaqus Output 指南（输出变量全集）。
