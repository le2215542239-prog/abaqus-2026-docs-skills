# Chapter 033: Special-Purpose Elements / Fluid Pipe Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Fluid Pipe Elements、Thermal Fluid Pipe Elements、Slurry Fluid Pipe Elements、Fluid Pipe Element Library

## 核心要点
Fluid pipe 单元在 Abaqus/Standard 中模拟管网内的粘性与重力压损：纯压力格式，基于 Bernoulli 方程（单相、不可压缩、满流、恒定截面稳态流），用于地应力/耦合孔压扩散-应力分析中的压降与流量计算，也可模拟一维井筒。热类与浆体类在此基础上增加温度场与支撑剂浓度输运。

## 关键概念
- **纯压力格式**：Bernoulli 方程 + Darcy-Weisbach 粘性损失；单元内截面恒定故流速恒定；单元由两个**不重合**节点定义（与 connector 不同，长度参与计算）。
- **水力直径** = 4A/P（截面积/湿周）。
- **摩擦因子四种定义**：Blasius（层流/湍流分段经验式，过渡处有跳变）、Churchill（含管壁粗糙度、光滑过渡、贴合 Moody 图）、Re–摩擦因子表格（线性插值，超范围取最近值）、用户子程序 `UFLUIDPIPEFRICTION`。
- **层流过渡**：默认 Re=1.0 以下用纯层流线性格式（Blasius），改善近零流量收敛；低于过渡值时不调用 UFLUIDPIPEFRICTION。
- **附加损失项**：损失系数可含附加管长与管长缩放因子；方向性连接损失项按流向（1→2 或 2→1）分别生效。
- **对称模型**：可给 0<对称值≤1（按弧度比例缩放圆管几何，1 对应 2π、0.5 对应 π）；全模型流量需按该值缩放，无需对称约束。
- **多流体**：最多 4 种；仅粘度可随流体不同，密度/热属性假定相同；场变量最大值决定积分点活动流体。

## 热管单元（Thermal Fluid Pipe）
- 常规单元每端 3 节点（共 6）：第 1 个为 flow node（孔压+温度），第 2、3 个为 wall node（仅温度，描述壁厚方向温度梯度）；可用 offset 创建壁节点。
- 环空（annular）单元每端 4 节点（共 8）：模拟中心管外环空回流（中心与环空流向可相反、温度不同）。
- 环空与中心管间连续性：常规管最外壁节点与环空最内壁节点的温度自由度必须 tie；回流时底部 flow node 的孔压与温度也要 tie。
- 热模型：流体内 1D 瞬态对流-扩散方程 + 沿管长与径向壁内导热；流体-壁界面用 Newton 冷却定律，对流类型决定恒温或恒热流计算。
- 管壁几何按圆形截面给定内、外壁半径。

## 浆体管单元（Slurry Fluid Pipe）
- 浆体 = 载液 + 支撑剂颗粒；浓度 = 固相体积/浆体体积；颗粒假定以浆体平均流速运动；浓度控制方程为标量对流方程，用 **Petrov-Galerkin** 格式离散。
- 重力沉降间接建模：通过 Turian and Yuan (1977) 扩展压损模型把沉降影响并入摩擦损失；按流型分区——滑动床（Regime 0）、跃移（Regime 1）、非均匀悬浮（Regime 2）、均匀悬浮（Regime 3）；压降按载液压降 + 颗粒附加压降叠加，关联式含浆体浓度、载液摩擦因子、单颗粒沉降阻力系数、修正 Froude 数。

## 单元库速查（Abaqus/Standard，与 connector 命名平行）
| 单元 | 类型 | 节点 | 自由度 |
|---|---|---|---|
| FP2D2 / FP3D2 | 孔压管 | 2 节点线性 | 8 |
| FP2D2T / FP3D2T | 温度-孔压 | 6 节点线性 | 前 2 节点 8；所有节点 11 |
| FP2D2AT / FP3D2AT | 温度-孔压·环空 | 8 节点线性 | 同上 |
| FP2D2C / FP3D2C | 浆体-孔压 | 2 节点线性 | 8, 31 |
| FP2D2Q / FP3D2Q | 温度-浆体-孔压 | 6 节点线性 | 前 2 节点 8,31；所有节点 11 |
| FP2D2AQ / FP3D2AQ | 温度-浆体-孔压·环空 | 8 节点线性 | 同上 |

自由度：8=孔压，11=温度，31=浆体浓度。2D 单元同时用于二维与轴对称分析。

## 材料与 keyword
- 材料（指管内流体）：孔压类需密度+粘度；粘度支持牛顿与 power law、Bingham Plastic、Herschel-Bulkley 非牛顿模型；热类另需流体/管壁热属性；浆体密度/比热可用混合律由浓度计算。
- keyword：`*FLUID PIPE SECTION`、`*FLUID PIPE FLOW LOSS`、`*FLUID PIPE THERMAL`、`*FLUID PIPE WALL`。

## 载荷与边界
- 节点压力或体积流量二选一；管单元**支持重力载荷**（用于节点静水压头，与 connector 不同）。
- 热类可指定进/出口流体温度与管壁温度；支持初始温度与场分布。

## 常见误区
- **把管单元两端建成重合点**：管单元长度进入 Bernoulli 方程，必须是不重合两节点；局部损失请用 connector 单元。
- **期望多流体不同密度**：管单元多流体仅粘度可变，密度/热属性必须相同。
- **表格摩擦因子超范围**：超界时取表中最近值而非外插，注意覆盖实际 Re 范围。
- **环空忘记 tie 自由度**：中心管与环空壁温、回流 flow node 自由度不 tie 会导致温度/压力场不连续。

## 要点速记
1. 压损用 FP 系列管单元，接头局部损失用 FPC 系列 connector（ch032）。
2. 优先 Churchill 摩擦公式；Blasius 在层流-湍流过渡处有跳变。
3. 近零流量工况开启/依赖层流过渡（默认 Re=1.0）。
4. 热-流耦合选 FP*T，环空回流选 FP*AT 并正确 tie 自由度。
5. 水力压裂类浆体输运选 FP*C / FP*Q / FP*AQ，沉降效应由 Turian-Yuan 模型自动计入。

## 关联
- **ch032 Fluid Pipe Connector Elements**：阀/三通等局部损失单元，keyword 与子程序体系共享。
- **外部概念**：Darcy-Weisbach 方程、Moody 图、Turian and Yuan (1977) 浆体流型模型、Geostatic / 耦合孔压扩散-应力分析。
