# Chapter 043: User Subroutines / User subroutine verification（1/3）

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：DFLUX；DISP；DLOAD；FRIC；FRIC_COEF；GAPCON；GAPELECTR；HARDINI；HETVAL；RSURFU；SDVINI；UAMP；UANISOHYPER_INV/VUANISOHYPER_INV；UCOHESIVEOFFSET；UCREEPNETWORK；UCURE；UEL；UELMAT；UEPACTIVATIONVOL；UEXPAN；UFLUID；UGENS；UHARD；UHYPER_STRETCH；UINTER（主要属 Abaqus/Standard）

## 核心要点
本章是 Standard 侧用户子程序验证的第一批：载荷/边界类（DFLUX/DISP/DLOAD/UAMP）、接触界面类（FRIC/FRIC_COEF/GAPCON/GAPELECTR/UINTER）、材料与单元类（HARDINI/HETVAL/SDVINI/UANISOHYPER_INV/UCREEPNETWORK/UCURE/UEL/UELMAT/UEXPAN/UHARD/UHYPER_STRETCH）等。验证范式几乎一致：子程序实现 vs 内置 keyword 模型或解析解。

## 关键概念（按子程序）
- **DFLUX**（非均匀分布热通量）：稳态热传导块，一侧温度线性 ramp、对侧通量随当前温度变化（f = k·θ 类关系）；在 DFLUX 中包含通量对温度的导数对收敛至关重要；结果与能量平衡精确解一致（`udfluxxx.inp/.f`）。
- **DISP**（规定节点位移/速度/加速度）：truss 动态分析，同一变化历史一半节点用 DISP、一半用 amplitude；DISP 中须自行实现导数/积分，amplitude 由 Abaqus 自动微分/积分；两者结果相同。
- **DLOAD**：非均匀分布载荷定义；应用示例散见 CAXA 纯弯曲/非对称压力、轴对称 patch test 体力、裂纹面非均匀载荷与 J 积分等节。
- **FRIC**（接触摩擦本构）：粘塑性界面（滑移应变率 ∝ 剪应力，k=0.001）；B31 杆对刚面，三步滑移（切向力模恒 100），逐步核对滑移矢量与剪应力；与解析解吻合（`ufricxxx.inp/.f`）。
- **FRIC_COEF**：μ 依赖滑移率（指数衰减：静→动摩擦系数）+ 压力 + 平均温度；与离散表格参考模型对比，微小差异源于连续指数函数 vs 线性插值；四个变体分别测 FRICTION 选项的默认/LAGRANGE/SLIP TOLERANCE/ELASTIC SLIP 参数。
- **GAPCON**：子程序给定 gap conductance 重复 Gap conductance 基准；间隙、场变量在求解中变化并传入子程序；与精确解一致。
- **GAPELECTR**：耦合热电分析中把 gap 电导定义为两表面温度、间隙、场变量的函数；与 `ei22vsjc.inp` 已验证结果一致。
- **HARDINI**：硬化变量初始条件；M3D4 含 rebar 单轴拉伸，与 `mplchi3nt1.inp`（keyword 指定初始条件）一致。
- **HETVAL**（体内生热）：10×2 块绝热瞬态，r=0.40483、c=0.1431、ρ=0.2829；每增量时间 5 单位 → 节点温度每增量升 50（10 增量到 500），线性表格精确核对。
- **RSURFU**（用户定义刚面几何）：S4R 板片绕半径 5 刚圆柱成形（压力 700），与 Bézier 刚面算例对比；CAX4 圆板 + 轴对称刚冲头算例与 analytical rigid surface 模型对比。
- **SDVINI**：SDV 初始化后在 UMAT（6 个 SDV，含 gasket 单元 GKPS4）与 FRIC（2 个 SDV）中正确读出并可更新。
- **UAMP**：用户幅值驱动集中载荷/BC/connector 运动；支持 sensor 与状态变量；驱动位移 BC 时子程序须自算幅值函数的一/二阶导数或积分；与表格幅值结果一致。文档警告：UAMP 接口极通用，使用须做充分验证。
- **UANISOHYPER_INV / VUANISOHYPER_INV**：各向异性超弹应变能（不变量形式）；三套材料：Holzapfel-Gasser-Ogden 双纤维族（系数 7.64、996.6、524.6、0.226）、polynomial N=2、generalized Fung（两种不变量实现）；单元均匀变形，与内置 anisotropic hyperelasticity 参考单元一致；验证传入变量与应变能导数传递。
- **UCOHESIVEOFFSET**：水力致裂相关；第二步停止注液后裂口因漏失闭合，子程序可把裂口开度保持在恒定 offset 或上一步最大开度。
- **UCREEPNETWORK**：parallel rheological framework 内 2–3 个粘性网络，Bergstrom-Boyce 蠕变；与内置 Bergstrom-Boyce 模型结果完全一致。
- **UCURE**：固化动力学（Kamal 与 tabular 模型），单元素、初温 75、初始固化度 0.001；弹性常数与时温移位函数经场变量关联输出变量 DOC；与原生模型吻合。
- **UEL**：双网格对比（5 个 T3D2 vs 5 个用户单元）；四工况——数据线给刚度/质量矩阵（不用子程序）、子程序线性、modified Riks、implicit dynamics 前 10 增量；结果应完全一致。
- **UELMAT**：4 节点用户单元（对应 CPE4）单轴变形，从材料点访问 Abaqus 内置材料：线弹、Drucker-Prager/Cap、creep、Drucker-Prager、crushable foam、neo-Hookean、hyperfoam、非线性随动硬化、多孔金属塑性；与 CPE4 模型一致。
- **UEPACTIVATIONVOL**：分析中按指定 step time 或 increment 激活 10 个单元；static 与 heat transfer 均测。
- **UEXPAN**：热应变增量；各向同性/正交各向异性/场变量依赖三变体；单 CPE4，E=30×10⁶、ν=0.3；与精确解一致。
- **UFLUID**：fluid cavity 理想气体的密度与柔度；1×1 二维流体块，环境压力 14.7、绝对零度 −460、参考密度 10.0；五步加载与精确解一致。
- **UGENS**：通用壳截面刚度与右端项（S8R/SAX2/SAXA22）；PROPS 数组传截面刚度与厚度；子程序参数经 SDV 数组写入结果文件核验；与无子程序的 general shell section 结果一致。
- **UHARD**：Mises 塑性、combined hardening、多孔金属塑性的各向同性硬化；单 C3D8(/C3D8T) 均匀变形，与 keyword 硬化模型一致；绝热/耦合温度工况（密度、比热、inelastic heat fraction 取 1，导热率 0）的温升与等效 keyword 模型近似解一致。
- **UHYPER_STRETCH**：Valanis-Landel 形式超弹；双重合单元对照（参考：neo-Hookean、polynomial N=2 或 UHYPER）；含温度/场变量依赖系数与 property table 用法；输入文件按单元/载荷路径/可压性细分。
- **UINTER**：界面本构。hard contact（penalty 法）与默认 Lagrange 法对比——penalty 有微小穿透，接触压力差约 7.5%；测 lOpenClose 标志；softened 接触用指数压力-间隙关系 + Coulomb 摩擦，与内置 modified pressure-overclosure + 摩擦模型对比。

## 常见误区
- **DISP/UAMP 驱动位移类 BC 时漏掉导数/积分**：子程序不会自动微分；amplitude 方式才自动。
- **DFLUX 不给出通量对温度的导数**：收敛变差。
- **期望 UINTER penalty 法零穿透**：penalty 本质允许小穿透，接触压力与 Lagrange 法有约 7.5% 差异。
- **UAMP 不做独立验证就上生产模型**：官方明确警告须 extensive verification。

## 要点速记
1. 验证范式：子程序实现 vs 内置 keyword / 解析解，双模型对照。
2. 材料类子程序多用单单元均匀变形，全积分点结果应相同。
3. 硬化/初始状态类（HARDINI/SDVINI/UHARD）核查 SDV 在子程序间正确传递。
4. UEL 验证须覆盖数据线与子程序两条路径及 Riks、动力学过程。
5. 文件命名规律：`u<name>xxx.inp` + 配套 `.f` 子程序。

## 关联
- **ch044 / ch045**：其余子程序（UMAT/VUMAT 等）
- **ch011 / ch012**：Material Verification（被替换的 keyword 模型基准）
- **ch038 / ch040**：接触属性与公式（FRIC/UINTER 对照模型）
- **外部概念**：Valanis-Landel form、Holzapfel-Gasser-Ogden、Bergstrom-Boyce、Kamal cure kinetics
