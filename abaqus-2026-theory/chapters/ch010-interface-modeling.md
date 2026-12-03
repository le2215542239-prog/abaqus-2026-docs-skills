# Chapter 010: Interface Modeling

> 来源：Abaqus Theory Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Small-sliding interaction、Finite-sliding between deformable bodies、Finite-sliding deformable/rigid、Contact pressure definition、Pressure and fluid flow in pore pressure contact、Coulomb friction、Thermal interface definition、Frictional heat generation、Electrical current heat generation、Surface-based acoustic-structural interaction

## 核心要点
本章讲 Abaqus/Standard 接触/相互作用公式的理论核心：小滑移与有限滑移的运动学、接触压力本构（hard/softened/黏性阻尼）、扩展 Coulomb 摩擦、界面热（传导/辐射/摩擦生热/焦耳热）、孔隙压力接触与声-结构表面耦合。公式部分在提取文本中丢失处已标注。

## 关键概念
- **Small-sliding 接触**：核心近似——每个 secondary 节点始终与同一组 main 面最近邻节点交互（由输入处理器在初始构形确定，分析中不追踪）。由此参数化一个接触切平面：anchor point X₀ 由"secondary 节点与 X₀ 的连线沿 main 面法向"确定；主面节点法线由相邻段平均得到（用户可指定）；切平面随 main 节点坐标经 barycentric（仿射）组合演化，保证在平移/缩放/转动下正确映射。
- **Finite-sliding（可变形体间，slide line 单元）**：对 secondary 节点找 main 段上最近点及法/切向；线性段最近点方程线性可解，二次/三次段得 3/5 阶方程，用二分+Newton 迭代。过盈 h 与滑移 γ 由位置方程线性化得到；初应力刚度项需二阶变分——h 方向对称、滑移方向非对称；无滑移时二阶变分为零。支持 smoothed 段（线性滑线 3 节点、二次滑线 5 节点）。
- **可变形体-刚体有限滑移**：Abaqus 自动按接触对生成接触单元；每个积分点计算过盈与相对剪切滑移量，配 Lagrange 乘子引入接触/摩擦（"surface constitutive models"库）。过盈 h 沿刚体面法向度量；h≥c₀（接触间隙阈值）则无接触。
- **接触压力定义（surface constitutive models）**：
  - **Hard contact**：压力-过盈为理想约束（提取文本公式缺失）；Lagrange 乘子混合公式。
  - **Softened contact**：指数型（用户给初始接触距离 c₀ 与零过盈压力 p⁰）、表格型、线性型 p–h 关系。实现用混合公式（指数刚度直接用会减慢收敛/发散）；局部 Newton 循环求与当前 p 对应的过盈；为避免 Jacobian 对角零元引入小参考刚度 k 拆分压力；过盈误差容限随量级线性插值，可在 solution controls 中指定。
  - **黏性阻尼选项**：阻尼压力与接近/分离速度成正比（μ₀ 为零过盈处系数），用于 snap-through 接触问题的正则化。
- **扩展 Coulomb 摩擦**：临界剪应力 τcrit=min(μp, τmax)；μ 可依接触压力、滑移率、平均温度、场变量；等效剪应力 τeq=√(τ1²+τ2²)；各向同性时滑移方向与摩擦应力同向。Standard 默认 elastic stick（penalty）：以刚度 ks=τcrit/γcrit 的弹性黏着近似不滑动，γcrit 默认 = 全部接触单元平均长度的 0.5%（可视为 Zhong/Oden-Pires 非局部摩擦模型的实现）；可选 Lagrange 乘子实现精确黏着（代价：增加乘子、刚性约束拖慢 Newton 收敛）。Rough friction = 无界剪应力（接触即不滑），用 Lagrange 实现。Explicit：kinematic 算法+硬切向行为时黏着精确为零（增量末调整节点位置）；penalty 算法时相对滑移 = 摩擦力/罚刚度。率相关摩擦不能用于静力 Riks（速度无定义）。
- **孔隙压力接触（pore pressure contact）**：surface-based，全饱和多孔介质；只考虑法向流动。无限界面渗透率时两侧孔压恒相等 p₂−p₁=0；界面在分离阈值内充满流体，连续性约束法向流量与相对速度；虚功增广含压力与流量乘子项；稳态时略去瞬态项、流量写率形式；小滑移公式中若干线化项消失。
- **界面热传导与辐射**：传导 q=k(θA−θB)，k 为 gap conductance（可对平均温度 θ̄ 求导进 Jacobian）；辐射 q=C[(θA−θZ)⁴−(θB−θZ)⁴]，C=Fσ/(1/ϵA+1/ϵB−1)，F 为有效角系数（两无限大近距平板时 F=1，其余情形作缩放因子）。tied 热接触用 Lagrange 乘子强制 θA=θB。
- **摩擦生热**：耦合温度-位移/热-电-结构分析中，用户给 η（摩擦功转热比例）与 f₁/f₂（两面分配比）；界面无热容，热瞬时导入两体；界面热流 = 摩擦生热（τ·Δs/Δt）+ 间隙传导 + 间隙辐射。温度场插值可与位移插值不同阶（二阶单元配线性温度）。
- **电流生热（界面焦耳热）**：间隙导电 J=σg(φB−φ)，界面耗散电能按 f 与 ηg 分配到两面成热（见 ch004 热-电耦合）。
- **声-结构表面耦合**：surface-based 法中 main 侧的牵引/体积加速度通量以形函数插值后以点载荷形式加给 secondary 侧（无 Lagrange 乘子）；流体或固体均可作 main/secondary。ASI 单元要求流体与固体单元几何与节点共形、形函数一致，耦合阵按单元面装配。

## 常见误区
- **小滑移用于大滑移问题**：配对集在初始构形固定，滑移大时物理错误；须用有限滑移。
- **默认 elastic stick 当作"不滑动"**：它允许 ≤γcrit 的弹性滑移；须精确黏着时用 Lagrange 乘子（注意收敛代价）。
- **静力 Riks 中用率相关摩擦**：速度未定义，不允许。
- **软接触用于真实冲击**（见 ch003）：softened 关系不耗能，冲击工况产生 chattering。
- **界面辐射把 F 当精确角系数**：除近距平板外它只是经验缩放因子。

## 要点速记
1. 接触运动学分两档：小滑移（固定邻居+切平面）与有限滑移（追踪最近点）。
2. 摩擦判据 τeq vs min(μp, τmax)；黏着用 penalty（默认）或 Lagrange。
3. 接触压力本构：hard、softened（指数/表格/线性）、黏性阻尼正则化。
4. 耦合场界面三件套：gap conductance、gap radiation、摩擦/焦耳生热分配系数。
5. 孔隙压力接触只传法向流量，默认两侧孔压相等。
6. 声-结构耦合优先 surface-based；ASI 单元要求网格共形。

## 关联
- **ch003**：Intermittent contact/impact（冲击冲量方程）、Riks 弧长法。
- **ch004**：耦合热-电分析中的界面项、声-结构介质公式。
- **ch011**：压力渗透载荷与 MPC 约束。
- **外部概念**：非局部摩擦模型（Oden & Pires）、罚函数 vs Lagrange 乘子法。
