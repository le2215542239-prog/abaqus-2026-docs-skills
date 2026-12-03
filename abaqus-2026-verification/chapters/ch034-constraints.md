# Chapter 034: Constraints

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Boundary conditions；Multi-point constraints；Surface-based tie constraint

## 核心要点
本章验证三类约束功能：复数边界条件（direct-solution steady-state dynamics 中的实/虚部 BC）、各类 multi-point constraint（MPC），以及 surface-based tie constraint。查 MPC 语义（PIN/TIE/LINK/SLIDER/SS LINEAR/CYCLSYM/ELBOW/BEAM）或 tie 约束覆盖范围时用本章。

## 关键概念
- **complex boundary conditions**：在 direct-solution SSD 中对自由度分别施加实部、虚部或同时施加非零 BC；实部与虚部工况响应幅值相同、相位差 90°，同时施加时相位差 45°（结构与声学分析均验证）。
- **LINEAR MPC**：通用线性约束；悬臂杆拉伸验证，Standard/Explicit 均测。
- **BEAM MPC**：两节点间刚性梁式约束（平动+转动全耦合）；悬臂梁端部横向载荷验证，含 RIKS 屈曲（引入一阶屈曲模态缺陷）。
- **ELBOW MPC**：连接不同截面方向的 elbow 管单元，保证位移连续；4 种积分/Fourier ovalization 模式配置结果一致，dynamic 中有无 MPC 结果相同。
- **LINK MPC**：两节点间铰接刚性连杆——平动自由度等大反向、转角相同。
- **PIN MPC**：仅令两节点平动自由度相等（铰接）。
- **SLIDER MPC**：保持节点位于另两节点连线上，但允许沿线滑动且线长可变化（"平面保持平面"假设的强制手段）。
- **SS LINEAR MPC**：把壳节点约束到实体单元节点线上，壳节点的平动与转动绑定到实体节点的位移与转动，实现壳-实体界面的位移/转角连续。
- **TIE MPC**：两节点所有激活自由度（平动+转动）相等；结果与连续悬臂梁相同。
- **CYCLSYM MPC**：循环对称约束；1/4 圆盘模型 + CYCLSYM 的结果与完整圆盘在循环对称力/温度边界下一致（分别用 direct-integration implicit dynamic 与 fully coupled thermal-stress steady-state 验证）。
- **内部 MPC（BEAMRIGID/BEAMTIE）**：与 nodal transformation 联用的内部生成 MPC，边界与载荷在局部转换系中给出。
- **follower force + joint 旋转耦合**：JOINTC 类算例中轴向跟随力与后续 45° 规定转角耦合，即使材料模量很高也会引起节点侧向挠曲。

## 命令与 API
- `*BOUNDARY`（含实/虚部形式，SSD 复数 BC）
- `*MPC, type=...`：LINEAR、BEAM、ELBOW、LINK、PIN、SLIDER、SS LINEAR、TIE、CYCLSYM
- `*TIE`（surface-based tie constraint）；配套选项：不绑定转动自由度（no rotation）、不考虑壳厚（no thickness）、shell offset、`CONSTRAINT RATIO` 参数、edge-to-edge tie
- 相关过程：static、`NLGEOM` 大位移、RIKS、frequency extraction、direct-integration implicit dynamic、modal dynamic

## 参考表

**复数边界条件验证判据**（结构 `xbccplxs.inp` / 声学 `xbccplxa.inp`，50/100 Hz）：

| 步 | BC 施加方式 | 预期响应 |
|---|---|---|
| Step 1 | 非零实部 BC | 基准响应 |
| Step 2 | 非零虚部 BC | 幅值与 Step 1 相同，相位差 90° |
| Step 3 | 实部+虚部同时非零 | 幅值 √2 倍，相位差 45° |

数值验证（结构分析，U21 幅值）：Step 1 = 1.110，Step 2 = 1.110，Step 3 = 1.570（≈√2×1.110），相位符合 180°/0°、−90°/90°、−135°/45° 组合。

**Tie 约束覆盖的单元/分析组合**（部分）：
- 实体/壳/梁互绑：solid-solid、shell-shell（含垂直壳、no-rotation、no-thickness、offset）、shell-beam、solid-shell、一阶↔二阶（C3D20-C3D8）、轴对称（CAX4-SAX1、CAX8-SAX2）
- 刚体：实体→刚体单元面（R2D2/R3D4）、实体→analytical rigid surface
- 热/耦合：heat transfer、coupled thermal-stress（S4T/S4RT/S3RT/CPE3T/CAX3T/C3D4T/C3D6T/SC6RT/SC8RT）、coupled electrical-heat、pore pressure（CPE4P/CPE8P/CPE6MP/C3D8P/C3D10MP/C3D20P）、piezoelectric、C3D8PT
- 声学-结构耦合：AC2D3–ACAX8 与 CPS4/CPS8/C3D8/C3D15/C3D20/CAX4/CAX8 组合（含 acoustic secondary-only 情形），以及 DYNAMIC/MODAL DYNAMIC 中的 tie
- 特殊情况：isolated nodes、edge-to-edge tie（ACIN3D4、M3D4、S8R、SFM3D4、M3D4-R3D4）、多对 tie（2D 两对、3D 五对）、主从面分离时的转动传递（B21-CPS4、B31-M3D4、SAX1-CGAX4 等）

## 常见误区
- **以为 SLIDER MPC 固定节点位置**：它只约束节点留在两点连线上，允许滑动与线长变化。
- **混用 PIN 与 TIE**：PIN 只等平动自由度，TIE 连转动也绑定；选错会引入虚假约束或丢失转角连续。
- **在弯曲问题中用一阶完全积分 brick（C3D8）**：SS LINEAR/SLIDER 算例明确展示 C3D8 弯曲响应过刚。
- **CYCLSYM 模型忘记约束参考节点**：CPEG4T 模型中参考节点须单独 clamp，且受 CYCLSYM 影响的节点其全部自由度被约束。
- **假定壳-壳 tie 自动处理厚度/转动**：需显式选择 norot、nothick、offset 变体。

## 要点速记
1. 验证 MPC 的标准做法：简单几何 + 易核查响应，static 为主，Explicit 侧取准静态解。
2. 大位移（NLGEOM）工况验证 initial stress 项是否正确计入——每个 MPC 类型都跑线性+NLGEOM 两步对比。
3. tie 约束验证矩阵覆盖几乎全部单元类型组合；查某对单元能否 tie 时先翻本章输入文件清单。
4. 复数 BC 三步法（实部/虚部/同时）是验证 SSD 边界处理的基准。
5. ELBOW MPC 对积分点数与 Fourier 模式数不敏感——4 种配置结果一致。

## 关联
- **ch035**：Rigid bodies（刚体约束、tie/pin node sets）
- **ch036**：Constraints / Miscellaneous（overconstraint 检查、约束热膨胀）
- **ch024**：Cyclic symmetry 分析（CYCLSYM 的完整应用）
- **ch022**：Acoustic and shock analyses（声-固耦合 tie 的应用场景）
- **外部概念**：Lagrange multiplier、master/secondary surface
