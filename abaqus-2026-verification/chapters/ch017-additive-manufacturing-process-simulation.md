# Chapter 017: Analysis Procedures and Techniques / Additive manufacturing process simulation

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Heat energy balance / Pattern-based eigenstrain analysis / Metallurgical phase transformations / Material deposition / Moving heat sources / Material removal

## 核心要点

本章验证 Abaqus/Standard 增材制造（AM）专用技术：粉末床工艺的热能量平衡、pattern-based eigenstrain 分析、冶金相变、材料沉积/去除与移动热源。用于确认 AM 仿真中能量守恒、固有应变施加、相变演化与单元激活行为是否正确。

## 关键概念

- **Trajectory-based method**：基于轨迹的粉末床 AM 热-力分析方法，按扫描轨迹施加热源。
- **Pattern-based method**：基于扫描图案（patch）的方法，Abaqus 按图案定义估算沉积能量。
- **Element activation**：单元激活（partial/full），模拟逐层材料堆积；full activation 一次性激活整层。
- **Eigenstrain（固有应变）**：单元激活时施加的正交各向异性固有应变，可带面内旋转角。
- **RLS indicator**：材料状态指示量，Raw(-1) / Liquid(0) / Solid(1)。
- **ALLHUMDFLUX**：输出变量，整个模型的总输入热能，用于与解析解对比能量平衡。
- **EACTIVE**：体积分数输出变量，用于跟踪材料沉积/去除图案。
- **NT11**：节点温度输出变量，用于跟踪移动热源的热分布。

## 命令与 API

- 测试单元：热分析 `DC3D4` / `DC3D8`；力学分析 `C3D8` / `S4`。
- 能量平衡分析：激光输入能量 = 立方体内能增量，由此解析计算最终稳态温度（总扫描时间 = 0.15646，体积 = 1.0）。
- 热源能量分布选项：Concentrated、Uniform、Goldak（轨迹法）；pattern-based 方法使用等效热源分布。

## 参考表

Eigenstrain 算例（20×20×20 立方体，C3D8 网格 20×20×20 或 S4 网格 16800 单元，slice height = 1.0，共 20 层）：线弹性材料 E=10000、ν=0.33；立方体底面全约束；下半部层间扫描图案旋转 0°（前 10 层图案相同），上半部旋转 90°（每 4 层重复一次）。build system I-J-K 与全局 X-Y-Z 对齐，原点在底面中心。

各 patch 的固有应变（局部面内旋转角 / 三个固有应变分量，第三分量均为 −0.0005）：

| Patch | 旋转角 | 分量1 | 分量2 |
|---|---|---|---|
| 1–2 | 0° | −0.001 / −0.002 | 同左 |
| 3–4 | 90° | −0.003 / −0.004 | 同左 |
| 5–6 | 45° | −0.005 / −0.006 | 同左 |
| 7–8 | −45° | −0.007 / −0.008 | 同左 |

对 solid 单元，材料方向更新为与 patch 固有应变旋转角一致。

能量平衡验证结果（提取文本中的公式符号缺失，仅有数值）：轨迹法 DC3D4/DC3D8 的稳态温度约 39.116（Concentrated/Uniform，误差 0.00–0.04%），Goldak 约 39.43（误差 0.81–0.82%）；pattern-based 方法稳态温度 42.75（误差 0.00%），其 ALLHUMDFLUX 高于轨迹法，因为按扫描图案估算沉积能量。partial / full / 无激活（参考）三种情况下结果一致。

冶金相变算例（单单元热分析，温度由 amplitude 曲线驱动）：

- Ti-6Al-4V：马氏体相变条件 < −410°C/s 且 < 650°C；扩散型相变 > 0°C/s 或 > −410°C/s。凝固后全 β 相，快速冷却中 β→α' 马氏体转变；加热与缓冷时发生两个扩散型转变。
- 钢 5140：缓冷 1°C/s 主要生成铁素体+珠光体；10°C/s 出现少量贝氏体；100°C/s 发生马氏体转变，扩散转变可忽略。转变条件区间 333°C–735°C（扩散型，冷却），< 333°C 马氏体。

## 常见误区

- **混淆两种方法的能量输入**：pattern-based 的 ALLHUMDFLUX 高于 trajectory-based，两者稳态温度解析基准不同，不可直接互比。
- **忽略扫描图案旋转**：层间旋转角决定固有应变图案的重复周期（0° 恒定、90° 每 4 层重复），设置错误会改变残余应力结论。

## 要点速记

1. 用 ALLHUMDFLUX 核对 AM 热分析的能量守恒。
2. 能量平衡误差基准：轨迹法 < 1%，pattern-based 0.00%。
3. 用 EACTIVE 输出验证材料沉积/去除路径图案。
4. 用 NT11 验证移动热源的空间分布与运动方向。
5. 相变验证用 RLS 状态量 + 相含量曲线对照材料定义。
6. 沉积/去除算例采用简单几何，便于直观判读 bead 的运动与取向。

## 关联

- **ch023**：model change 的单元删除/激活机制与 AM 单元激活相关。
- **ch013**：热物性（导热、比热）是 AM 热分析输入。
- **外部概念**：增材制造工艺仿真、残余应力固有应变法、TTT/CCT 相变图。
