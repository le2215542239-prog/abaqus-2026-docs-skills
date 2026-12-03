# Chapter 43: Creating and analyzing a model using the Abaqus/CAE modules（31/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Compatible meshes between part instances / Meshing complex solids with hexahedral elements / Parametric modeling / Remeshing rules 概念组（automatic vs manual、procedures、when manual、mesh controls）/ Mesh-geometry association / 多区域 meshing（3D solids、shell regions）/ bottom-up mesh 检查与完成 / Creating a mesh / Seeding 操作组（part/instance seeding、edge by size/number、bias、constraints、删除与 reseed、error dialog）/ Mesh module toolbox

## 核心要点
本章覆盖 Mesh module 的高级与基础操作：remeshing rule（自适应重划分）概念、mesh-geometry association、多区域兼容网格、bottom-up mesh 收尾，以及 seeding（布种）全套 GUI 操作。做网格密度控制、自适应重划分或 bottom-up 网格与几何关联检查时查阅。

## 关键概念
- **Remeshing rule（重划分规则）**：描述自适应网格划分的全部规格（误差指示变量、sizing method、单元尺寸约束），存储于 model database，跨 session 保留；与 edge seeding、element type、meshing method 共同决定每次 adaptivity iteration 的网格。
- **Automatic vs manual adaptive remeshing**：automatic 由 Job module 的 adaptivity process 驱动迭代；manual 由用户手动应用规则、查看网格效果，需指定前次分析生成的 output database（含 error indicator 输出变量）。
- **Mesh-geometry association**：orphan 或 bottom-up 网格实体（element、element face、element edge、node）与相邻几何的关联；载荷、相互作用、边界条件施加在几何上，只有关联正确才能传递到网格。Top-down 网格由 Abaqus/CAE 自动关联；bottom-up/orphan 网格需手动检查。
- **Edge seeds vs part/instance seeds**：edge seeds 显示为 magenta（品红），part/instance seeds 为白色；edge seeds 总是覆盖 part/instance seeds。建议对所有边布种。
- **Bias seeding**：single bias（从一端到另一端渐变）或 double bias（从中心向两端渐变）；可按 size（最粗/最细单元尺寸）或 by number（单元数 + bias ratio，必须 >1）定义。
- **Compatible mesh（兼容网格）**：相邻 3D solid region 的默认 meshing technique 可能不兼容（如 structured 与 swept 的节点无法合并），Abaqus/CAE 会自动尝试替换技术以最小化不兼容界面；2D/3D shell region 的相邻区域总是兼容。
- **Seed constraints**：控制 mesh generator 对布种单元数的遵守程度：完全自由 / 只允许增加（默认，partially constrained，种子显示为三角形）/ 完全固定（fully constrained，慎用于 quad/hex 网格）。

## 命令与 API（GUI 操作路径）

### Remeshing rules（概念与限制）
| 主题 | 要点 |
| --- | --- |
| 适用求解器 | 仅 Abaqus/Standard |
| 适用 procedures | Static（general 与 linear perturbation）、Quasi-static、Heat transfer、Fully coupled thermal-stress、Coupled pore fluid diffusion-stress、Coupled thermal-electrical；不支持 frequency extraction 与 steady-state dynamic |
| 多规则同区域 | 同一区域应用多条规则时取保守（更细）尺寸，定义更细网格的规则优先 |
| dependent instance | 规则作用于原 part，所有 dependent instance 继承同一网格 |
| 首个 job | 规则对第一个 job 的网格无影响，仅用于计算 error indicator 输出变量；后续迭代才按规则调整 |
| manual remeshing 的 ODB 限制 | 可改 sizing method 与 element size constraints 并复用旧 ODB；若改 step、region 或 error indicator 变量则必须重新分析 |
| 配合 mesh controls | 关闭 Mesh Controls dialog 中的 Use mapped meshing where appropriate 可避免 mapped meshing 导致的收敛缓慢 |

何时用 manual：研究 size function / error indicator 对网格的影响；分析耗时久需释放 license；分析中断（如内存不足）后续跑 adaptivity 过程。

### Seeding 操作（Mesh module → Seed 菜单或 toolbox 种子工具）
| 操作 | 路径 | 对话框关键字段 |
| --- | --- | --- |
| Part/Instance 布种 | Seed → Part / Instance | Global Seeds dialog：Approximate element size；Maximum deviation factor（曲率控制，偏离因子，界面显示对应圆周单元数）；Minimum size control（默认全局尺寸的 0.1，或输入绝对最小尺寸） |
| Edge by size | Seed → Edges | Local Seeds dialog：By size + Bias control = None；deviation factor、minimum size factor（曲率控制）；b bias 不可加 curvature control |
| Edge by number | Seed → Edges | Local Seeds dialog：By number，输入单元数 |
| Edge biased | Seed → Edges | Single/Double bias；By size（min/max 尺寸）或 By number（单元数 + bias ratio >1）；可点 Select 反转方向；单 bias 选边时在期望加密的一端附近拾取 |
| Seed constraints | Local Seeds dialog → Constraints tab | Allow number to increase or decrease（圆形种子）/ increase only（默认，三角形朝上）/ do not change（完全约束） |
| 删除 seeds | Seed 菜单的删除工具 | 可选 edges/faces/cells 删除其边种子；part/instance seeds 删除时按提示确认 |
| Reseed 已划分网格区域 | 直接再布种 | 弹窗：Delete Meshes 删除旧网格，或 Cancel 保留；可勾 Automatically delete meshes invalidated by seed changes 本会话内免提示 |

通用提示：选完对象后点 Done；Local Seeds dialog 中点 Apply 预览（magenta 种子出现）再 OK 提交；可勾 Create set with name 将所选边/面/胞存为 set 便于复选；若之前混用过多种布种方式，对话框提供 As Is 选项保留原设置。

### 其他关键操作
- **Creating a mesh**：Mesh → Part / Instance / Region。Object 选 part 或 assembly。颜色（Mesh defaults color mapping 下）：green/pink/yellow 可划分；orange 需 partition、bottom-up 技术或改 tet；light tan 为已指定 bottom-up；white 为 independent instance 不可直接划分。对 tet 实体区域可勾 Preview boundary mesh 先预览外表面三角形网格再决定是否继续内部划分。
- **Bottom-up 收尾（示例）**：Mesh → Create Bottom-Up Mesh → 选 bottom-up region → Create Bottom-Up Mesh dialog：选 Sweep method，Select 指定 Source side（源面）、勾 Connecting sides 选连接侧单元面（可用 angle 法批量选）、勾 Target side 选目标面 → 点 Mesh 生成。
- **检查 bottom-up 关联**：对施加载荷/边界的面、边、顶点逐一核对 association；Abaqus/CAE 按 proximity 尝试关联 node↔vertex、element edge↔geometric edge；若一条边上所有单元已与该边相邻面关联，单元边自动关联到几何边。完成后保存模型并做网格质量验证。

## 代码示例
本章为 GUI 操作指南，无代码示例。

## 参考表
- **复杂实体 hex 网格化**：自由网格可用 tet 划分旋转+平移（如弹簧）或扭转拉伸体；用 hex 时，swept mesh 要求 source side 与 target side 之间的每个连接侧面只含单一 face。旋转超过 180° 再平移时 Abaqus/CAE 会在表面插入 rings（不切穿实体），需用 N-sided patches 选 rings 做 partition 后才能扫掠划分。
- **Parametric modeling**：修改 part 后 Mesh module 会重新生成 partitions、seeds、Mesh Controls 与 Element Type 设置（主菜单相应图标打开这两个对话框）；但网格本身必须重建；改动过大时 seeds/partitions 可能重生失败需重做。
- **实例间兼容网格的替代方案**：合并为单一 part；Assembly module 用 Merge/Cut 合并实例（可在公共界面做 partition 保留实例概念）；orphan 网格也可用 Merge/Cut 合并重复节点；或用 tied contact（非真兼容，精度可能受损）。

## 常见误区
- **过度约束 seeds**：quad/hex 自动网格生成时 fully constrained 种子可能导致无法成网；失败时错误对话框会高亮过约束种子并提供 relax 选项。
- **删除 solid region 的 mesh-geometry associativity 后想恢复原生网格**：只能用 Edit Mesh dialog 的 Undo，或给该区域指定 bottom-up 技术后重建关联。
- **以为 constraint 控制节点位置**：seed constraint 只控制边上单元数，不控制节点位置。
- **手动删网格再布种**：不必先删网格，直接布种让 Abaqus/CAE 提示删除即可。

## 要点速记
1. Edge seeds（magenta）覆盖 part/instance seeds（白色）；推荐对所有边布种。
2. Adaptive remeshing 仅 Abaqus/Standard，且只支持 Static/Quasi-static/Heat transfer 等列出的 procedures。
3. Bottom-up 网格用于分析前必须检查载荷/边界施加面的 mesh-geometry association。
4. 改 part 后网格必须重建，但 seeds、partitions、mesh controls 可参数化重生。
5. Bias ratio 必须大于 1；biased seeding 不支持 curvature control。
6. 3D 多区域网格不兼容时，让 Abaqus/CAE 自动替换 meshing technique（element shape 不变）。

## 关联
- **ch044**：mesh controls、mesh algorithm、wedge boundary layer、element quality verify、mesh part 等操作延续本章。
- **ch042（前置分块）**：seeding 概念、bottom-up meshing 基础。
- **外部概念**：Abaqus/Standard error indicator 输出变量（如 ENDENERI、HFLERI）、tied contact、adaptivity process（Job module）。
