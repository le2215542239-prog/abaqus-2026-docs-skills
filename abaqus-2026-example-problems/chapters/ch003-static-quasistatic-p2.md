# Chapter 003: Static Stress/Displacement Analyses / Static and quasi-static stress analyses（2/2）

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Bending of a beam in a sleeve（梁-套筒 surface-to-beam 接触）、Fluid pressure penetration analysis of an O-ring seal of a pipe connection（O 形圈流体压力渗透）

## 核心要点

本章是静力/准静态例题的收尾，聚焦两个进阶接触主题：① general contact 中梁/桁架等线单元的 edge-to-surface 接触及主/次面角色分配规则；② O 形圈密封的流体压力渗透载荷三种实现方式及其可逆性、性能与动态过冲问题。做含梁单元的接触模型或密封件压力渗透分析时查本章。

## 关键概念

- **edge-to-surface contact（线单元）**：Abaqus/Standard general contact 四种公式之一（另有 surface-to-surface、edge-to-edge、vertex-to-surface）。线单元（梁/桁架）默认作为 secondary；仅当其半径超过另一表面典型 facet 尺寸的两倍时才作为主面。大直径线单元做主面、对面用更细 facet 网格，接触分辨更准。
- **流体压力渗透（fluid pressure penetration）**：不显式建模流体，只对"润湿"表面区域施加表面压力；润湿区随接触状态演化而扩张/收缩。
- **PPRESS / CPRESS**：压力渗透载荷大小的场输出变量（PPRESS）；渗透判据依赖局部接触压力 CPRESS 是否低于临界值。
- **润湿可逆性**：local algorithm（类型 1）润湿可逆（压力区可回缩）；wetting advance（类型 2）与 pairwise（类型 3）润湿不可逆（只扩张）。

## 命令与 API

压力渗透三种实现方式：

| 类型 | 载荷形式 | 润湿区控制算法 | 适用求解器 | 可逆性 |
| --- | --- | --- | --- | --- |
| 1 | distributed surface load | local algorithm（按 CPRESS < 临界值逐面判断） | Standard + Explicit | 可逆 |
| 2 | distributed surface load | wetting advance algorithm（从指定暴露节点扩张） | 仅 Explicit | 不可逆 |
| 3 | pairwise fluid pressure penetration loading | 从指定暴露节点扩张 | 仅 Standard | 不可逆 |

- local algorithm 需"明智选择载荷面"；wetting advance 与 pairwise 必须指定初始暴露于流体的节点/节点集。
- pairwise 只能用 contact pairs 的接触状态：此时在全局 general contact 之外另建接触对，general contact 会自动对这些相互作用生成 contact exclusions（避免重复约束）；O 形圈内表面自接触仍由 general contact 处理。
- 渗透载荷按**增量步开始时刻**的接触状态施加 → Standard 中结果对时间增量敏感，建议小增量；Explicit 天生增量小，适合复杂润湿演化。
- 例题输入文件：`O-ring_Thick_local_std.inp`（sequence 3 的第二步从该文件第一步末尾 import 进 Explicit）。

## 代码示例

本章无脚本代码示例；建模要点为输入文件中的接触对/渗透载荷定义（见上表与误区）。

- **说明**：例题主体为 .inp，用 `abaqus fetch job=O-ring_Thick_local_std` 等方式取得（取全部文件时省略扩展名）。

## 参考表

**O 形圈例题模型与求解策略**（O 形圈内径 4 mm、外径 8 mm，槽深 6.1 mm；CAX4R；neo-Hookean C10=1000 MPa、D1=1e-5 MPa⁻¹，K0/μ0=100 为 Explicit 建议上限；周边件按刚性面处理）：

| 项目 | 设置 | 理由/结果 |
| --- | --- | --- |
| Step 1（压入） | 上法兰下移 3.9 mm，0.8 s | 动态步 + 放大密度（0.01 tonne/mm³，远高于真实 2.24e-9）用惯性稳定求准静态解 |
| Step 2（加压） | 压力瞬时升至 750 MPa，0.1 s | 出现动态过冲与回弹，渗透距离被高估；真静态渗透会更小 |
| variable mass scaling | 防止稳定时间增量跌破指定值 | 只在 Step 1 内表面附近畸变单元处局部加质量 |
| 能量判据 | ALLKE 保持远小于 ALLIE | 准静态近似成立的工程判断依据 |
| 性能 | Step 1：Explicit 最快；Standard（general contact）为其 2.3 倍；Standard 渗透步为 Explicit Step 1 的 5.2–5.4 倍 | 本例 Explicit 两步都快；Standard 预载→import 到 Explicit 的 sequence 3 结果一致但并非最快 |

**梁-套筒例题**：半径 10 mm 梁（长 150 mm）穿过半径 15 mm、长 20 mm、厚 1 mm 的套筒；钢，E=200 GPa；无摩擦 hard contact；all-encompassing surface 自接触 general contact；一端固定、另端 20 N 弯曲载荷，套筒刚固。演示 beam 单元做主面的 edge-to-surface 接触。

## 常见误区

- **线单元主/次角色想当然**：默认线单元做 secondary；梁半径 ≤ 2 倍对面 facet 尺寸时强行让其做主面不会生效，反而降低接触精度。
- **在 pairwise 渗透模型里只靠 general contact**：pairwise（类型 3）只读接触对的接触状态，必须显式建 contact pairs；遗漏则渗透不发展。
- **把动态步结果当静态结论**：压力瞬时施加造成动态过冲，渗透前沿被高估；需用 ALLKE/ALLIE 比检查，并以真实密度做动态校核。
- **Standard 渗透分析用大时间增量**：渗透载荷按增量起点接触状态施加，增量过大使润湿演化失真。
- **忽视可逆性差异选算法**：需要润湿区可回缩的物理（如压力卸载后密封重新闭合）只能选 local algorithm（类型 1）。

## 要点速记

1. 梁/桁架接触：默认 secondary；半径 > 2×对面 facet 尺寸才可做主面，且此时配更细的对面网格。
2. 选渗透算法先问三件事：求解器（类型 2 仅 Explicit、类型 3 仅 Standard）、是否要可逆润湿、是否能指定暴露节点。
3. 用 pairwise 渗透就必须建 contact pairs，general contact 会自动 exclusion 对应区域。
4. 动态近似准静态时：放大密度 + 调步长使 ALLKE ≪ ALLIE，并接受动态过冲带来的保守偏差。
5. Standard 渗透分析用小时间增量；或干脆用 Explicit 处理复杂润湿演化。
6. 输出 PPRESS 云图/动画检查润湿前沿位置与演化方向是否符合物理预期。

## 关联

- **ch002**：kiss seal 压力渗透（local algorithm 的轴对称/三维应用）、threaded connection 渗透载荷与本章 O 形圈例题互补。
- **ch007**：sequence 3 的 Standard→Explicit import 流程与导入分析章相关。
- **ch014**：本章"放大密度+动态步求准静态"的技巧在机构分析中同样常用。
- **外部概念**：general contact contact exclusions、Abaqus/Explicit compressibility 上限（K0/μ0 ≈ 100）。
