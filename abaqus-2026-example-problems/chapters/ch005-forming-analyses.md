# Chapter 005: Static Stress/Displacement Analyses / Forming analyses

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：圆柱镦粗（rezoning/自适应网格与耦合温度-位移/绝热）、超塑性成形方盒、半球冲头薄板拉伸、圆杯深拉深、棒材挤压摩擦生热、厚板轧制、轴对称圆杯成形（import/退火）、ALE 系列（杯/槽成形、正弦模锻造、复杂模锻造、平轧、型材轧制、环轧、挤压、两步成形）、金属板热成形失稳、惯性摩擦焊、Moldflow 转换例题

## 核心要点

本章是金属成形工艺例题集：钣金成形（拉伸、深拉深、超塑性成形、回弹）、体积成形（镦粗、锻造、挤压、轧制）与特种工艺（惯性摩擦焊、Moldflow 注塑数据导入）。核心技术线：准静态化的 mass scaling、ALE 自适应网格与 Eulerian 边界、rezoning + mesh-to-mesh solution mapping、Standard↔Explicit import、solution-dependent amplitude 工艺控制。做冲压/锻压/轧制类仿真时按工艺对号入座查本章。

## 关键概念

- **mass scaling**：显式准静态分析的核心加速手段。密度放大 f 倍 ≡ 事件时间缩短 f 倍（对惯性力影响相同），但不改变率相关材料的时间尺度；滚轧问题 Abaqus/Explicit 可据轧制几何与网格**自动**设定逐单元质量缩放。过度缩放会引发动态效应，需对比验证（厚板轧例：2758 倍结果与准静态一致、CPU 仅 1/13；68962 倍出现明显动态效应）。
- **ALE adaptive meshing（Explicit）**：同一网格拓扑内做网格光滑扫掠（mesh sweeps）；频率默认 1（挤压类大畸变用每增量 3 次扫掠，比提高频率省 advection 开销）；步开始时可做大量初始光滑（本例 100 次）。
- **Eulerian boundary / steady-state simulation**：流入/流出 Eulerian 边界 + 固定控制体（adaptive mesh constraints 固定边界网格法向、MPC 保证法向速度均匀），坯料几何取稳态解的"初始猜测"可加速收敛；steady-state detection norms（等效塑性应变、宽展、力、扭矩）判定稳态。
- **rezoning + mesh-to-mesh solution mapping（Standard）**：畸变过大时在 CAE 中提取变形轮廓（`PartFromOdb`→`Part2DGeomFrom2DMesh`）重划网格，映射全部状态变量后续算；续算前加平衡步（geostatic）。
- **solution-dependent amplitude**：超塑性成形中按目标最大蠕变应变率自动调节气压载荷幅值（需给初始/最小/最大载荷乘子），得到实用加载曲线而非精确跟踪。
- **annealing step（Explicit）**：瞬时把应力、（部分）应变、塑性应变、速度等状态变量清零，模拟中间退火；用 import 更新参考构型且不导入材料状态可等效实现。
- **回弹（springback）模拟**：Standard 中最可靠的卸载方式是"固定全部节点→移除接触→恢复边界条件"；Explicit 中移开冲头并加粘性压力载荷（约 ρc_d 的 1%）快速阻尼弹性波达准静态。
- **接触厚度处理**：node-to-surface 忽略壳厚（中面参与接触，需指数 pressure-overclosure 模拟厚度）；surface-to-surface 与 general contact 自动计入壳厚，刚面需偏移半厚度——成形问题推荐 surface-to-surface。

## 命令与 API

- 自动质量缩放（轧制）：基于轧向平均单元长、产品过辊平均速度、横截面节点数计算稳定时间增量并逐单元施加。
- 单元选择速查：镦粗/锻造用 CAX4R（材料计算单点、经济；弯曲占优时 CAX4I）；钣金 SAX1/MAX1（轴对称壳/膜）、S4R/S4/SC8R（三维）；膜单元（M3D4/M3D4R）静力分析中无预应力则奇异，须给小双轴初始应力（如 6.89 kPa 或屈服应力的 5%）；温度-位移耦合 CAX8RT/CAX4RT/CGAX4HT（带扭转自由度的惯性焊）。
- 刚体工具：解析刚面（TYPE=SEGMENTS / REVOLUTION / CYLINDER）比单元刚面更光滑、高效、低噪声；R3D3/R3D4 刚单元可拼任意三维刚面，Abaqus 自动光滑法向突变；刚面应外延防止接触节点"滑落"。
- 挤压网格技巧：四边 mapped mesh，顶点取挤压口两侧、死料区角点与对角，细网格顺挤压壁方向布置。
- `abaqus moldflow job=<名> 3D initial_stress=on`：Moldflow 转换器用法；midplane 结果导出 .pat（网格）+ .osp（材料/残余应力），MPI 6 三维实体用 `mpi2abq.vbs` 导出；转换生成 partial .inp 后自行补边界条件与 step。
- 例题获取：`abaqus fetch job=moldflow_ex1*`（支持通配符）、`abaqus cae -script inertiaweld.py`。

## 代码示例

```python
# 惯性焊多次重划网格自动化（inertiaweld.py 的核心流程）
part = mdb.PartFromOdb(name='pipes', odb=odb, instance='PIPE-1',
                       shape=DEFORMED)
geom = mdb.Part2DGeomFrom2DMesh(name='pipesGeom', part=part,
                                featureAngle=30.0)
# Mesh 模块重划网格 → 写新 .inp → *MAP SOLUTION 映射状态变量 → 续算
```

- **说明**：22 次 remeshing 串成 5 s 焊接模拟；用户单元 UEL 兼作传感器测 weld upset，超过临界缩短量时调 `XIT` 终止当前分析即标记 remesh 点。

## 参考表

| 例题 | 单元/模型 | 关键设置 | 结果要点 |
| --- | --- | --- | --- |
| 镦粗（热耦合/绝热） | CAX8RT/CAX4RT/CGAX4T；率相关粘塑+多孔金属模型 | 全绝热边界放大温升；慢速 100 s vs 快速 0.1 s；最大增量温升限 100°C | 慢速温度均匀（180–185°C），快速中心近 600°C；绝热分析结果接近且机时约 60%；多孔材料外功少、温升低（510°C），外上角空隙率近 10% 预示撕裂 |
| 镦粗（rezone/adaptive） | CAX4R 系列 + CAX6M；hourglass 控制对比 | 粗糙摩擦 + no-separation；Explicit 纯刚度 hourglass 控制（准静态勿用粘性型） | 与 Lippmann 结果一致；自适应网格显著降畸变 |
| 超塑性方盒 | M3D4（704 个）+ R3D3 刚模 | σ_f=A(ε̇^pl)^0.5；目标蠕变率 0.02/s 自动调压；static 步施加初压，VISCO 步发展蠕变；精度容差 0.5% | 自动加载 83.3 s 即达最大压力，远快于恒压 3000 s；surface-to-surface（计厚度）比 node-to-surface 更可靠；底角应变 ~100% |
| 薄板拉伸 | SAX1/MAX1/SAX2、10°扇形 S4R/S4/SC8R/M3D4R | Ramberg-Osgood 折线化；μ=0.275；Standard 壳 9 点厚向积分；膜单元加 5% 屈服应力预应力 | 复现颈缩位置；摩擦系数显著影响峰值应变；Explicit 回弹用粘性压力 0.35 MPa·s/m（≈1% ρc_d） |
| 圆杯深拉深 | CAX4R/SAX1/MAX1/S4R/S4/SC8R | 压边圈两步加载（先位移建接触→换 100 kN 恒力防刚体模态）；μ冲头=0.25、μ模=0.1；STH 监控厚度 | 厚度变化 −12%~+16%（拉胀平衡）；粗网格使力曲线振荡（每越过一个单元一次）；CAX4R 回弹不真实（hourglass 刚度当弯曲刚度），壳模型更可信 |
| 棒材挤压生热 | CAX4RT；Explicit + mass scaling | 完全耦合热-位移；摩擦生热 | 峰值温度在减径区出口（塑性耗散+摩擦热、热传导冷却叠加）；ALE 显著改善单元质量；自适应稳定用自适应阻尼因子更省事 |
| 厚板轧制 | CPE4R / C3D8R（CENTROID+STIFFNESS 最经济） | 辊 6.28 rad/s；坯料初速匹配首触点辊速减冲击；mass scaling 110/2758/68962 对比 + 自动质量缩放 | 2758 倍与准静态一致、CPU 1/13；自动缩放 ~96 也准确；CPE6M/C3D10M 精度相近但 CPU 2×/5.75× |
| 平轧 ALE 四案 | C3D8R | ①纯 Lagrangian ②Lagrangian 自适应域 ③混合 Eulerian（流入边界+equation 约束均速）④稳态 Eulerian 控制体 | 稳态检测范数判定收敛；Eulerian 域网格不动、frequency 可降到 5 且几乎不漂移 |
| 型材/环轧 | C3D8R / CPS4R | I 截面 1/4 对称；环轧 2D 平面应力忽略锥辊，加人工粘性压力 300 MPa·s/m 保圆；mass scaling 2500/2750 | 环轧 ~20 圈 16.5 s；导向辊运动预先规定、只接触不施力 |
| 挤压 ALE 三案 | CAX4R | 反挤压/正挤压瞬态 + 正挤压稳态 Eulerian；初始网格光滑 100 sweeps；每增量 3 sweeps | 初始光滑消除映射网格尖角；稳态案频率改 5 提效 |
| 两步锻造 | C3D8R + R3D4/R3D3 离散刚体 | 第二步删接触对换模具（base 保留） | 30 m/s 恒速为准静态量级；换模即删/建接触对 |
| 惯性摩擦焊 | CGAX4HT/CGAX3HT；UEL 飞轮 + FRIC 摩擦（Moal-Massoni）；Norton-Hoff 率相关 | 360 MPa 压力；48.17 rad/s 成功焊、20 rad/s 能量不足（峰值 700°C）、70 rad/s 熔化（1360°C > 固相线 1250°C）；balanced main-secondary + softened contact 均匀化接触压力；90% 非弹性热分数 | 1.6 s 达 1172°C 开始流动出飞边；5 s 飞轮停转完成焊接；飞边形貌与实验吻合 |
| Moldflow 支架 | S3R（1719 个、7 种厚度、20 层铺层）/实体 | 转换后补边界条件；纤维填充 vs 未填充 | 填充支架前四阶弹性模态 334/430/740/752 Hz，未填充 146/217/363/371 Hz（更软更低频） |
| 热成形失稳 | — | 压力+重力把板压向曲面模→升温降屈服→冷却卸载回弹 | 初始间隙导致刚体模态奇异，用 contact stabilization（刚体运动自动稳定） |

## 常见误区

- **准静态 Explicit 用粘性 hourglass 控制**：应选纯刚度（STIFFNESS）形式；粘性型引入非物理阻尼。
- **回弹直接删接触**：会导致不平衡力瞬时释放，正确做法是固定节点→删接触→恢复边界（Standard），或移开工具+粘性压力阻尼（Explicit）。
- **CAX4R 单层算回弹**：其弯曲模态即 hourglass 模态，表现为纯弹性，回弹被严重高估；用壳单元或厚度方向多层单元。
- **膜单元无预应力做静力分析**：平板初始构型法向奇异，必须先给双轴初始应力。
- **质量缩放"越大越省"**：缩放因子增大惯性效应渗入，需以最低有效因子为准并用能量/力对比验证；率相关材料不能靠缩短事件时间绕过，只能用质量缩放。
- **Eulerian 域提高扫掠次数**：稳态控制体网格几乎不动，提高 frequency 已够，多余扫掠纯属浪费。

## 要点速记

1. 钣金成形厚度敏感，接触一律 surface-to-surface（或 general contact），刚面偏移半厚度。
2. 先二维平面应变试 mass scaling 因子与工艺参数，再上三维。
3. 大畸变体积成形三板斧：ALE 自适应网格（Explicit）、rezoning+映射（Standard）、Eulerian 稳态控制体。
4. 超塑性/蠕变成形用 solution-dependent amplitude 按目标应变率自动排压。
5. 深拉深成败在压边圈与摩擦：太紧颈缩、太松起皱；压边力用"位移建接触→换恒力"两步施加。
6. 工艺窗口类问题（如惯性焊飞轮能量）用参数化对比成功/失败案例标定，不靠单点计算。
7. 一切例题先 `abaqus fetch`（支持通配符 `job=moldflow_ex1*`）拿官方输入文件。

## 关联

- **ch002**：镦粗标准题在本章两页中分别做热耦合与 rezoning；ALE 厚板压入见 ch002 aleindent。
- **ch007**：深拉方盒与二维拉弯回弹是 Standard↔Explicit import 的成形应用延伸。
- **ch008**：crimp forming、堆叠块坍塌等 general contact 成形/压溃动态例题。
- **ch010**：铆钉成形用 CEL 方法处理极端变形，是本章 ALE 思路的升级。
- **外部概念**：Ramberg-Osgood 本构折线化、Norton-Hoff 粘塑律、Moldflow MPI 接口、Lippmann 镦粗标准题。
