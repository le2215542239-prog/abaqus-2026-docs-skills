# Chapter 041: Interactions / Miscellaneous

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Contact between discrete points；Automatic element conversion for surface contact；Automatic surface definition and surface trimming；Contact surface extensions；Adjusting contact surface normals at symmetry planes；Contact controls；Multiple surface contact with penalty method；Automated contact patch algorithm for finite-sliding deformable surfaces

## 核心要点
本章覆盖接触的辅助功能验证：GAP 单元（离散点接触）、二次单元自动转换、自动面生成与 trim、面扩展、对称面法向调整、contact stabilization 控制、Explicit 多面 penalty 接触、自动 contact patch 与单元重排。处理接触建模边角问题时查阅。

## 关键概念
- **GAP 单元（GAPUNI/GAPCYL/GAPSPHER）**：单向/圆柱/球形间隙单元，梁模型验证；支持正/负初始 clearance，用闭合方向或柱轴方向余弦定义；GAPSPHER 算例用 NLGEOM；结论：接触约束正确满足。
- **automatic element conversion**：二次单元作为 secondary 面且接触面无 midface 节点时，Abaqus 自动生成 midface 节点并改单元定义（C3D20→C3D27、C3D15→C3D15V、S8R5→S9R5）；自动节点的温度与场变量由插值得到（验证：均匀温升 50°，热膨胀系数 1×10⁻⁶ → 均匀热应变 5×10⁻⁵）；转换模型结果与显式 C3D27/C3D15V/S9R5 模型一致。
- **自动面生成与 trimming**：不给 face 标识时，单元集外表面自动成面；trimming 递归消除 2D 面端点与 3D 面棱边，控制开放面范围；对封闭面无影响。默认 trim 所有接触面，**例外**：finite-sliding 接触对中的 main 面不 trim。
- **contact surface extensions**：small-sliding 中扩展 main 面使初始略超主面边界的 secondary 节点找到交点并算出正确 clearance；finite-sliding 中扩展防止节点"跌落"或困于主面之后（secondary 进入扩展区时核查 clearance、slip distance、contact pressure）。
- **对称面法向调整**：1/4 对称同心圆柱模型（初始间隙 0.1，加压 100 再卸载）；small-sliding 验证 secondary 节点在对称面处与曲面 main 的交点与 clearance；finite-sliding 验证法向调整与 2D 面端段平滑；因主面平滑，finite-sliding 的 clearance 略大于离散值；部分算例用局部节点坐标系。
- **contact stabilization**：在接触未完全建立前用粘性阻尼（法向+切向）控制刚体运动；阻尼默认自动算，可改系数、步内变化、作用范围、法切比；可对全模型或单个 contact pair 指定并逐层覆盖，跨步保持直到修改或重置；restart 支持。输出 CDPRESS/CDSHEAR1/CDSHEAR2 与预期一致；中间自由块无 solver 警告。
- **多面 penalty 接触（Explicit）**：penalty 是 kinematic 的非默认替代；刚板（analytical rigid surface）+ 刚球（R3D4 element-based）+ 可变形壳三体三对接触。要点：analytical 面只能作 main——球须作 secondary 故必须用单元面；penalty 法允许 element-based 刚面作 secondary（kinematic 不允许），从而能建刚面-刚面接触。考核 penalty 刚度计入稳定时间增量、壳厚度。注明：本算例展示特性，不提供独立精度验证。
- **automatic contact patch / element reordering**：三维 deformable-deformable finite-sliding 中自动生成接触单元并最小化波前；基块 10×6×1（C3D10M 300 元 / C3D8 60 元两种网格）+ 两个 1×1×1 滑块（C3D8R），Abaqus 生成 18 个接触单元；核查接触应力、滑块应力、节点位移与 restart/后分析数据库访问。

## 命令与 API
- `*GAP` 单元数据（clearance、方向余弦）
- `*SURFACE`（自动面、trimming 控制）；面扩展参数；对称面法向调整（可配局部坐标系）
- `*CONTACT CONTROLS`（stabilization 参数：阻尼系数、步内变化、作用范围、法切比；model 级与 pair 级）
- Explicit：penalty 接触强制方法
- 接触阻尼输出变量：CDPRESS、CDSHEAR1、CDSHEAR2
- 代表输入文件：`controlsstab_3d.inp`、`controlsstab_restart1/2.inp`、`controlsstab_free_2d/3d.inp`、`controlsstab_dyn.inp`、`ele_trim2d.inp`、`ele_trim3d.inp`、`ele_trimdef.inp`

## 常见误区
- **指望 analytical rigid surface 当 secondary**：不可能；需 secondary 角色的刚体必须改用 element-based 刚面，且只有 penalty 法支持其作 secondary。
- **以为默认 trim 作用于所有面**：finite-sliding main 面默认不 trim。
- **对封闭面做 trim**：无效果。
- **忘记自动转换单元的场量来源**：自动 midface 节点的温度/场变量是插值来的，不能独立指定。
- **把 penalty 多面算例当精度基准**：该页明示只演示特性，不作独立响应验证。

## 要点速记
1. 离散点接触用 GAPUNI/GAPCYL/GAPSPHER，注意方向余弦与正负 clearance 语义。
2. 二次单元作 secondary 接触面时记住 C3D20→C3D27 等自动转换规则。
3. 主面边界问题两类解法：small-sliding 靠扩展找交点，finite-sliding 靠扩展防跌落。
4. contact stabilization 可调且逐对覆盖、跨步保持、支持 restart；验证看 CDPRESS/CDSHEAR。
5. 对称模型接触必须验证对称面法向调整（1/4 圆柱基准）。

## 关联
- **ch040**：Contact formulations（主公式验证）
- **ch038**：Contact properties
- **ch036**：Constraints / Miscellaneous（接触过约束）
- **ch034**：Constraints（GAP 相关 MPC 对照）
- **外部概念**：penalty vs kinematic enforcement、surface trimming、wavefront minimization
