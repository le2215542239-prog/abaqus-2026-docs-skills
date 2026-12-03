# Chapter 040: Interactions / Contact formulations

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Small-sliding contact（应力/耦合温度/热-电-结构/孔压单元）；Finite-sliding contact（应力、可变形-刚面、网格刚面、耦合温度/热-电/孔压、同心圆柱 CAXA）；Self-contact；Contact searching for analytical rigid surfaces；Surface-to-surface finite sliding；General contact in Abaqus/Standard；Surface smoothing；Initial contact stress；Contact wear

## 核心要点
本章是接触公式（formulation）的系统验证：small-sliding 与 finite-sliding、node-to-surface 与 surface-to-surface、general contact、自接触、解析刚面全局搜索、面平滑、初始接触应力、接触磨损。选接触算法或核对某单元类型在某公式下的正确性时查阅。

## 关键概念
- **small-sliding contact 验证范式**：接触面初始过闭合→第一步（非线性）消除过盈→线性扰动步相对滑动→改摩擦→扰动步摩擦滑动→direct SSD→频率提取→subspace SSD。generalized axisymmetric 单元加测 twisting（各向异性摩擦贯穿）；cylindrical 单元四步。
- **finite-sliding 单元覆盖**：应力单元（C3D4/C3D8(H)/C3D10M/C3D20/CAX/CGAX/CPE/CPS/CCL12/CCL24/MCL6/MCL9/ITT21/ITT31），多数算例 Step 1 建立接触、Step 2 起滑，含摩擦工况 μ=0.2；接触压力与牵引力对照解析解。
- **可变形体-刚面 finite sliding**：CPRESS 须平衡外加压力；第二步开 NLGEOM 计入接触面积增大。轴对称带扭转单元五步流程（消过盈→滑动/扭转扰动→组合→SSD/频率/subspace）。圆柱膜单元对 analytical rigid surface。
- **meshed rigid surface（2D）**：验证刚面网格生成、面方向与法向平滑；Bèzier 刚面算例标注"该能力已不再支持"。
- **孔压接触（small/finite sliding）**：E=1×10⁸、ν=0、渗透系数 1×10⁻⁴、初始孔隙比 1.0；四个工况：初始孔压（全部节点 −50）、consolidation（一维压缩排水）、steady-state（零应力零孔压，需 solution controls 防收敛困难）、interference（过盈+孔压梯度组合）。非滑动工况界面孔压解析值：2D/3D = 1.5，轴对称 = 1.375。
- **耦合温度/热-电接触**：gap conductance（压力相关：k(p=200)=5.0、k(p=100)=20.0）、gap radiation、frictional heat generation（Lagrange 摩擦把全部相对运动转热；默认 penalty 算法允许微小无耗散滑移，会低估生热约 0.7%）；滑出主面端部后界面传热消失（小块变绝热、温度均一）；摩擦生热 120 单位、0.5 转化为热被两体吸收，绝热装配终温平面 7.5 / 轴对称 0.68。Explicit 侧用长瞬态+质量缩放逼近稳态、降低滑移速率保证准静态。
- **热-电-结构 small-sliding**：四步（建立热/电流→滑动→复位→扰动开缝）；tied contact pair 公式验证；section output 到 .fil/.dat 的总力/热流/电流与接触变量输出一致。
- **同心圆柱 finite sliding（ISL21A slide line）**：非对称-轴对称问题用 slide line 单元；局部加压 207 MPa 建立接触后两外筒强制下滑；含 perturbation 步测 load case。
- **self-contact**：单一面名声明接触对实现自接触；环（内径 2 外径 3）在平刚面上由圆形压头（半径 1）压扁再滚动（平移 −10 + 转角 −8），接触区持续变化；hybrid 单元 + 不可压 neo-Hookean；闭面/开面（去掉一个内周单元）均测；含耦合热工况（半环 100°/0°）。
- **解析刚面全局搜索（Explicit）**：点质量以不同初速射向含深谷的复杂解析刚面（线/圆/抛物线段），时间增量 0.5 s 造成每增量极大相对位移，考核全局接触跟踪鲁棒性。
- **general contact in Standard**：壳/实体初始 opening 三策略（default / resolve opening / remain open）与 overclosure 三策略（default / retain / resolve）；single-sided 面与 SPOS 变体；general contact 下的 gap conduction/radiation（DC/DS 单元，含嵌入裂纹 DC2D4）、gap 电热（DC*E 单元）、beam 作 main 的 edge-to-surface 热相互作用、UINTER 子程序。
- **surface-to-surface finite sliding**：不同 surface behavior/interaction 与主从面不同 facet 类型组合；结论：精度与鲁棒性良好。
- **surface smoothing**：surface-to-surface 接触的面平滑技术，小变形模型相比不平滑显著提高接触应力精度。
- **initial contact stress**：由用户指定的底层单元初始应力自动算初始接触应力；覆盖 finite/small-sliding、node-to-surface/surface-to-surface、general contact、XFEM 含初始裂纹；enhanced geostatic procedure 在给定位移容差内获得应力平衡。
- **contact wear**：Archard 磨损方程变体（磨损∝摩擦系数 或系数不直接出现）；general contact 与 contact pairs、finite/small-sliding 均测；CWEAR 输出节点磨损距离并与手算核对；step cycling 近似大量重复磨损循环，支持提前终止与自动 batch size 缩放磨损系数。

## 命令与 API
- `*CONTACT PAIR`（small-sliding/finite-sliding，node-to-surface/surface-to-surface）；`*CONTACT`（general contact，Standard/Explicit）
- `*CONTACT CONTROLS`（稳态零应力收敛）；`*SURFACE BEHAVIOR`；接触输出变量 CPRESS、CWEAR
- `*INITIAL CONDITIONS`（初始应力→初始接触应力）；enhanced geostatic procedure
- smoothing factor 0.05（接触对平滑）；Lagrange friction formulation
- 典型输入文件族：`gcontact_shell_op*/ov*.inp`、`gcontact_solid_op*/ov*.inp`、`ei*_surf.inp`（surface-to-surface 变体）、`*_auglagr.inp`（augmented Lagrangian 接触模型）

## 常见误区
- **用默认 penalty 摩擦算法做摩擦生热标定**：微小无耗散滑移使生热低估约 0.7%；摩擦生热验证须用 Lagrange 摩擦。
- **稳态零应力零孔压工况不用 solution controls**：力与残差都接近零会导致收敛困难。
- **忘记 secondary 滑出主面后传热消失**：界面传热随之消除是正确行为，不是错误。
- **把 meshed rigid surface 的 Bèzier 选项当作可用**：文档明确该能力已不再支持。
- **XFEM/初始应力场景漏验初始接触应力**：初始接触应力在零增量报出，须与底层单元初始应力一致。

## 要点速记
1. 接触验证标准序列：消过盈→滑动→摩擦变化→SSD/频率——判断一个新单元接触行为就按此对照。
2. 摩擦生热验证用 Lagrange 摩擦；penalty 会系统性低估。
3. 孔压接触界面孔压基准：2D/3D=1.5，轴对称=1.375（上下孔压 2.0/1.0）。
4. general contact 初始 opening/overclosure 各有三种处理策略，建模时显式选择。
5. surface smoothing 只在小变形下显著提升精度。
6. 磨损验证看 CWEAR 与 Archard 手算；大量循环用 step cycling + 自动 batch。

## 关联
- **ch038**：Contact properties（摩擦/热/粘聚属性）
- **ch039**：Interference fit（初始过盈处理）
- **ch041**：Interactions / Miscellaneous（接触控制与面定义细节）
- **ch037**：工程接触算例
- **外部概念**：Archard wear equation、penalty vs Lagrange enforcement、node-to-surface vs surface-to-surface discretization
