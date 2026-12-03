# Chapter 016: Analysis Procedures and Techniques / Substructuring

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Substructure rotation/mirroring/transformation/constraints、Recovery with nodal transformation、Degenerated elements、Load case（centrifugal/nodal pressure）、Thermal-stress、Preload history、Removal、Damping、Rebar、Frequency extraction、Large rotations、Coupled structural-acoustic

## 核心要点

本章验证子结构（substructure）全功能链：生成（含载荷工况、rebar、退化单元）、使用（旋转/镜像/变换、恢复变量、移除）、以及在各分析程序（热应力、动力学、频率提取、声-结构耦合）中的行为。使用子结构技术前查本章。

## 关键概念

- **Substructure load case**：在生成级定义载荷向量（离心、压力、温度、集中载荷），在使用级施加。
- **Retained degrees of freedom**：子结构保留自由度；生成时可用 unsorted retained DOF。
- **变量恢复（recovery）**：子结构内部节点/单元变量、材料方向、积分点坐标的恢复；连续体单元的应力应变在全局系报告，其余在旋转系报告。
- **基态假设**：子结构生成用弹性刚度矩阵，初始应力刚化效应计入；usage 级响应叠加在 preload 基态之上。

## 各组算例要点

### 旋转/镜像/变换与约束
- 10×1×1 矩形子结构，端部压力 −200.0，旋转 30° 后固端；2×5（实体/壳）或 10 单元（梁）网格；与不用子结构的旋转网格全等对照——位移/应变/应力、积分点坐标、材料方向一致，且与解析单轴解差 <0.05%。
- CPE4 子结构上测试 equation constraints、MPC、nodal transformation（usage 与 creation 两级）；三级嵌套子结构（2×1 CPE4 → 两个一级 → 三级结构）。

### Nodal transformation 下的恢复（CPE4/CPEG4）
- 1.0×1.0 平面子结构两相邻节点定义局部系：45° Cartesian、cylindrical（轴∥全局 z）、spherical 等四种；指定位移产生全局 x 向纯拉伸；usage 级 retained node 的变换不影响内部变量恢复。

### 退化单元（CPS8 → 6 节点三角形）
- 标准与退化 CPS8 混合组成子结构；x=1.0 三节点指定 0.2 位移；解析应力 6×10⁶，结果一致。

### 载荷工况
- **离心载荷**（CPE8R）：load types CENT 与 CENTRIF 定义 load case；四个子结构拼成 1/4 旋转环盘；内/外半径位移 0.1833/0.2388，与解析解差 <2%，与无子结构分析相同。
- **节点压力**（C3D8+SFM3D4）：机翼模型；kinematic 与 distributing coupling 连接参考节点；SFM3D4 非结构载荷网格用 tie 约束贴到机翼；load type NP 在载荷网格上定义压力向量，tie 约束完成映射。

### 热应力（B21/CPS4R）
- 双金属悬臂梁：固定端与梁尖全部位移 DOF 保留；load case 定义全节点温度载荷，usage 级施加均匀温升；单 B21 子结构测热 preload（一端全约束、一端轴向自由，preload 步升温）。

### 预加载历史（T2D2 弹塑性桁架）
- preload 使材料进入非弹性（S11=32721、E11=1.499E−3、EE11=1.0907E−3、PEEQ=4.082E−4，对应位移 .0015）；随后 perturbation 与 general 步各加载荷 1000（S11=1003、E11=EE11=3.342E−5）；general 步 PEEQ 增量 4.082E−6。验证：子结构按弹性刚度生成、考虑初应力刚化，usage 级应力应变叠加在 preload 之上。

### 子结构移除（CPE8R）
- 三个子结构模拟开挖：先加重力，逐层移除顶部与中间子结构，底层因卸荷膨胀；结果与无子结构分析完全一致。

### 阻尼（T3D2）
- 两个 T3D2 子结构串联，一端全约束、另一端仅 x 向自由；自由端预位移 25.4 mm（1 in）后释放；direct-integration implicit dynamic 或 modal dynamic 步记录位移历史；与无子结构分析完全一致。

### Rebar（CAX4/MAX/MGAX/SAX/SFMAX/SFMGAX 系）
- 单元素子结构（psupreb1–4_gen1.inp）与五单元子结构（psupreb5–13_gen1.inp）；hoop 测试用 load case 定义壳面压力、radial rebar 测试定义集中载荷在 usage 级施加。

### 频率提取（B21）
- 三个生成文件各含 10 个 B21 的相同子结构：psupfre2_gen1.inp 全节点定义局部系、psupfre3_gen1.inp 用 substructure property 定义旋转 90°；频率结果与无子结构分析一致。

### 大转动刚体运动
- 子结构在 retained DOF 上受边界与集中载荷，产生大转动但应变/应力可忽略；static 分析用弹簧约束防数值奇异；static 与 direct-integration implicit dynamic 均验证；位移、转动、反力与无子结构网格一致。

### 声-结构耦合（CPE4×2 + AC2D4）
- 三单元耦合模型（两固体 tie 到一声学单元）；用全部可提取特征模态生成子结构，并为集中载荷生成 load case；随后用于 frequency extraction、steady-state dynamic、modal dynamic、direct-integration implicit dynamic；恢复结果与无子结构分析完全一致。文件：substr_small_ac2d4_gen.inp / _use.inp。

## 常见误区

- **忘记子结构按弹性刚度生成**：非线性 preload 只通过基态与初应力刚化进入，usage 级不重走材料非线性历史。
- **旋转子结构中误读应力报告系**：连续体单元在全局系、其余在旋转（局部）系报告。
- **刚体大转动分析不加弹簧**：static 分析中会产生数值奇异，文档用弱弹簧约束。
- **声-结构耦合子结构截断模态**：验证算例用全部可提取特征模态，截断会损失精度。

## 要点速记

1. 子结构验证的黄金判据：与不用子结构的同网格模型结果完全一致。
2. 载荷工况（load case）把载荷向量从生成级搬到 usage 级：CENT/CENTRIF/NP/温度/集中力。
3. 旋转/镜像/变换不影响变量恢复；材料方向与积分点坐标同步恢复。
4. preload 基态假设：弹性刚度 + 初应力刚化；usage 响应叠加。
5. 嵌套子结构与 unsorted retained DOF 均受支持（三级嵌套验证）。
6. 离心载荷基准：1/4 环盘内外半径位移 0.1833/0.2388。

## 关联

- **ch014**：动力学程序（modal/direct-integration dynamic、频率提取）。
- **ch010**：rebar 验证（本章为其子结构化版本）。
- **ch006**：耦合/约束（kinematic、distributing coupling、tie）验证。
- **外部概念**：Craig-Bampton 模态综合、Guyan 缩聚。
