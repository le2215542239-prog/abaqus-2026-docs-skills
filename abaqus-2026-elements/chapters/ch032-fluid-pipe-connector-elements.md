# Chapter 032: Special-Purpose Elements / Fluid Pipe Connector Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Fluid Pipe Connector Elements、Thermal Fluid Pipe Connector Elements、Slurry Fluid Pipe Connector Elements、Fluid Pipe Connector Element Library

## 核心要点
流体管路连接件单元模拟两条及以上 fluid pipe 之间的接头（阀、三通、扩压器等），在 Abaqus/Standard 中以纯压力格式求解单相不可压缩稳态流，并提供离散的粘性压损（和热损/浆体损失）项。建管网局部损失、控制阀时查本章。

## 关键概念
- **纯压力格式**：稳态、单相、不可压缩、满流接头；单元几何长度不参与流体平衡方程，两端节点通常建模为几何重合。
- **水力几何**：以水力面积与水力直径表征；水力直径 = 4A/P（A 截面积、P 湿周）。
- **四类损失项**：① 标准常值双向损失系数；② 基于 Reynolds 数的 Hooper 2K / Darby 3K 参数法（2K 要求水力直径以英寸定义）；③ 用户子程序 `UFLUIDCONNECTORLOSS`；④ 层流过渡参数（仅 2K/3K 可用，默认过渡 Re=1.0，低 Re 时切回线性层流格式改善零流量附近收敛）。
- **控制阀**：用户子程序 `UFLUIDCONNECTORVALVE` 返回开度 0.0–1.0；仅与 Hooper 2K / Darby 3K 损失法联用。
- **多流体**：最多 4 种流体；每种流体关联唯一整数标识与一个预定义场变量，积分点处取场变量值最大者为活动流体（全相等时取 fluid identifier 1）；可用 amplitude 或 UFIELD/USDFLD 预定义时空分布。
- **浆体（slurry）**：载液 + 固体支撑剂颗粒混合物；节点除孔压外还有浆体浓度自由度（可选温度）；密度可用混合律由浓度计算，粘度可以浓度表格给出；浆体浓度通过连接件单元保持不变。

## 单元库速查（Abaqus/Standard）
| 单元 | 类型 | 节点 | 自由度 |
|---|---|---|---|
| FPC2D2 / FPC3D2 | 孔压连接件 | 2 节点线性 | 8 |
| FPC2D2T / FPC3D2T | 温度-孔压耦合 | 6 节点线性 | 前 2 节点 8；所有节点 11 |
| FPC2D2AT / FPC3D2AT | 温度-孔压耦合·环空（annular） | 8 节点线性 | 同上 |
| FPC2D2C / FPC3D2C | 浆体-孔压耦合 | 2 节点线性 | 8, 31 |
| FPC2D2Q / FPC3D2Q | 温度-浆体-孔压耦合 | 6 节点线性 | 前 2 节点 8, 31；所有节点 11 |
| FPC2D2AQ / FPC3D2AQ | 温度-浆体-孔压耦合·环空 | 8 节点线性 | 同上 |

自由度约定：8=孔压，11=温度，31=浆体浓度。热类单元需用 offset 创建管壁节点，环空类可模拟接头环空区域。

## 材料与 keyword
- 必须为每个 connector section 关联材料（指流经接头的流体）：密度 + 粘度（牛顿/非牛顿：power law、Bingham Plastic、Herschel-Bulkley）；热类还需流体与管壁的热属性（导热率、比热等，详见 *FLUID PIPE CONNECTOR WALL）。
- 输入文件 keyword：`*FLUID PIPE CONNECTOR SECTION`、`*FLUID PIPE CONNECTOR LOSS`、`*FLUID PIPE CONNECTOR THERMAL LOSS`、`*FLUID PIPE CONNECTOR WALL`。

## 载荷与边界条件
- 节点可施加压力边界或体积流量，**二者取其一**；流量必须非零。
- 不支持重力载荷（几何长度不参与平衡方程）。
- 热/浆体类可施加温度、浆体浓度边界；可定义初始温度/浓度/场分布。

## 常见误区
- **给连接件施加重力**：不支持；需要重力静水压头时用 fluid pipe 单元表达。
- **同节点同时给压力与流量**：不允许，只能二选一。
- **浆体损失项只按载液标定**：损失系数必须按浆体整体流动标定；压损计算用混合密度。
- **控制阀配标准常值损失**：阀行为仅 2K/3K 有效，因为需要层流过渡保证零流量收敛。
- **Hooper 2K 单位陷阱**：2K 参数要求水力直径单位为英寸。

## 要点速记
1. 接头两端节点建为重合点；长度无物理意义。
2. 常规压损选 2K/3K 优于常值系数——含 Re 依赖。
3. 需要开关/调节流量时用 UFLUIDCONNECTORVALVE + 2K/3K。
4. 多流体分析务必让场变量在积分点有唯一最大值。
5. 浆体分析用 FPC*C（无热）或 FPC*Q/FPC*AQ（含热/环空）。

## 关联
- **ch033 Fluid Pipe Elements**：连接件所连接的管路单元（FP/FPT 系列）。
- **外部概念**：用户子程序 UFLUIDCONNECTORLOSS、UFLUIDCONNECTORVALVE、UFIELD/USDFLD；Hooper 2K / Darby 3K 管件损失模型。
