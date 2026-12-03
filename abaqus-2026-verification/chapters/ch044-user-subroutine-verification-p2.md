# Chapter 044: User Subroutines / User subroutine verification（2/3）

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：UMAT/UHYPER；UMATHT；URDFIL；USDFLD；UTEMP/VUTEMP/UFIELD/UMASFL/UPRESS；UTRSNETWORK；UVAREL；UVARM；UWAVE/UEXTERNALDB；VDISP；VDLOAD；VFILM；VFRIC/VFRIC_COEF/VFRICTION；VHETVAL；VSDVINI；VUAMP；VUCHARLENGTH；VUCREEPNETWORK；VUEL；VUFIELD；VUGENS；VUHARD；VUHYPER；VUINTER；VUINTERACTION（含 Standard 与 Explicit 两侧）

## 核心要点
本章覆盖材料本构类（UMAT/UHYPER/VUHYPER/VUHARD/VUCREEPNETWORK/UTRSNETWORK/UMATHT）、场量与温度类（USDFLD/UTEMP/UFIELD/VUTEMP/UMASFL/UPRESS/VUFIELD）、输出与文件类（URDFIL/UVAREL/UVARM/UWAVE/UEXTERNALDB）、Explicit 载荷与界面类（VDISP/VDLOAD/VFILM/VFRIC 族/VHETVAL/VUINTER/VUINTERACTION）、Explicit 单元与截面类（VUEL/VUGENS）等。共性判据：子程序结果与内置模型或解析解一致。

## 关键概念
- **UMAT / UHYPER**：Mises 塑性 UMAT——单 C3D8 立方体（E=200×10³、ν=0.3；硬化表 200/0、220/0.0009、220/0.0029），改自 Rate-independent plasticity 算例；核查传入变量（材料属性、步时间、应变增量）与传出量（应力、SDV、Jacobian）。UHYPER 测 Mooney-Rivlin 与 neo-Hookean。
- **UMATHT**：Fourier 热传导本构（各向同性导热 + 常比热，经 PROPS 传入），与数据线定义 `ec24dfd2.inp` 结果一致。
- **URDFIL**：任意增量末读结果文件；配 POSFIL 工具例程，用 LSTOP/LOVRWRT 参数使结果文件异于无子程序运行，据此核验调用时机。
- **USDFLD**：运行时在材料点重定义场变量；以带解变量依赖的 Abaqus 材料模型为对照（场变量用上一增量值 → 时间增量越小解越好）；hypoelastic 切线模量不支持场变量依赖，用等效割线模量弹性实现。
- **UTEMP/VUTEMP/UFIELD/UMASFL/UPRESS**：温度与场变量设置。要点规则（`utmpfvs4.inp` 验证）：① 子程序须与其他设置方式（amplitude、结果文件）平滑共存；② 子程序能读结果文件的值并修改；③ 同一步内数据线设置被子程序修改时，数据线值被忽略；④ `KSTEP` 在两个子程序中都可用；⑤ restart 后仍正确（`utmpfvsr.inp`）；UFIELD 可同时设置全部场变量（`utmpfvsn.inp`）。
- **UTRSNETWORK**：parallel rheological framework 的 reduced time shift function；网络一 WLF 形式、网络二 Arrhenius 形式；蠕变+升温，与内置 shift function 完全一致。
- **UVAREL / UVARM**：单元/材料点用户输出变量。UVAREL 配 `getElMPtVar` 工具例程；UVARM 配 `GETVRM`；多为单单元直接把用户输出设为标准量（应力、截面力、HFL/TEMP/FV/GRADT 等），验证传出到输出文件正确。
- **UWAVE / UEXTERNALDB**：随机波浪分析多目标验证——restart；随机种子与波浪谱数据传入核验；中间构形全局更新（增量 1、141）与局部更新（单元 1–10 每隔 10 增量）机制；Step 3 借 NFORC 记录把中间构形写外部文件 UWAVEXX3.017，再经辅助程序 UWAVEXX5.f 转成 .fil 供后处理；UEXTERNALDB 管理外部数据库（Fortran unit 96 写 UWAVEXX3.96）。
- **VDISP**：Explicit 版 DISP；位移幅值排除 cosine 项以避免初始跳变；其余同 ch043 DISP。
- **VDLOAD**：非均匀体力覆盖全部可用单元类型（节点全固定，用反力核对单元载荷计算）；幅值前半步 ramp 后恒定；结果与输入文件顶部解析值一致。
- **VFILM**：Explicit 热分析的非均匀 film coefficient 与 sink temperature；FILM/SFILM/CFILM 三种载荷形式均测，对照直接输入定义。
- **VFRIC / VFRIC_COEF / VFRICTION**：Coulomb 与 rate-dependent（指数衰减）摩擦。基准数：2000 psi 压力、μ=0.15 → 摩擦应力 300 psi、切向负加速度 4.109589×10⁵ in/s²，块滑 4.866×10⁻² in、历时 4.866×10⁻⁴ s 停止（子程序结果 4.866×10⁻² in / 4.878×10⁻⁴ s）；法向反力有惯性振荡。penalty 接触 + VFRIC/VFRIC_COEF 因默认粘性接触阻尼有额外偏差。演示 VGETPARTINFO/VGETINTERNAL 工具例程。
- **VHETVAL**：双块对照（VHETVAL 内生热 vs 外部体积热流），r=0.40483；每增量 Δt=0.961 → 温度升 9.6，53 增量到 500。
- **VSDVINI**：6 个 SDV 经 VSDVINI 初始化、VUMAT 更新；另一例 2 个 SDV 映射到用户场变量用于弹性属性。
- **VUAMP**：Explicit 版 UAMP；新增：幅值属性可在数据线定义，不改子程序即可调幅值。同样有官方"须充分验证"警告。
- **VUCHARLENGTH**：用户定义单元特征长度（节点坐标+单元形状的函数），传入内置材料与材料点子程序；经 VUSDFLD 存为 SDV，第二增量值与手算一致；对照内置 damage initiation/evolution。
- **VUCREEPNETWORK**：Explicit 并行流变框架，power law strain hardening + hyperbolic-sine creep；与内置蠕变律高度一致。
- **VUEL**：Explicit 用户单元——定义质量矩阵、力矢量、稳定时间增量；对照 T3D2/CONN3D2；测温度/场变量依赖材料、多节点单元、非标准自由度排序、节点自由度数目不同、声学自由度、传热能力。同样附"须充分验证"警告。
- **VUFIELD**：blocking size 限制传入节点数；数据线幅值不影响子程序定义的场变量；多场变量同时传入可同时更新，返回值再被幅值调制。
- **VUGENS**：Explicit 壳截面广义行为（截面力/矩与刚度矩阵），与 general shell section 一致。
- **VUHARD**：Mises、Hill、combined hardening、多孔金属塑性四种模型的硬化；C3D8R 单单元对照。
- **VUHYPER**：polynomial N=1 可压材料（C10=80、C01=20、D1=1.0×10⁻³；场变量依赖版 D1=1.5×10⁻³）；双单元对照。
- **VUINTER / VUINTERACTION**：均匀厚度柔顺导热界面材料（法向弹塑性线性硬化、切向纯弹性、膜应变不影响传递应力、电导恒定）；VUINTER 用于接触对——Explicit 不做 strain-free 初始过盈/间隙调整，界面厚度可选（用于 rdisp 计算）也可用状态变量 offset 实现；VUINTERACTION 用于 general contact，三工况：均匀法向应力（不屈服）、均匀剪应力、非均匀法向应力（一端显著屈服），与内置 linear softening 界面参考模型对比。

## 常见误区
- **同一步内数据线与子程序同时设温度/场变量**：数据线值被忽略——不要指望两者叠加。
- **USDFLD 类上一增量取值导致误差**：减小时间增量可改善。
- **VUAMP/VUEL 等通用接口跳过验证**：官方警告要求 extensive verification。
- **VUINTER 期待自动消初始过盈**：Explicit 对 VUINTER 接触对不做 strain-free 调整。
- **penalty + VFRIC 对照解析解时忽略默认粘性阻尼**：会造成系统性偏差。

## 要点速记
1. 材料类子程序全部走"双单元对照"范式：一个内置模型参考元 + 一个子程序测试元。
2. 文件/输出类（URDFIL/UVARM/UVAREL/UWAVE）用结果文件内容本身做验证证据。
3. UTEMP/UFIELD 的四条共存规则是写这类子程序前必读。
4. Explicit 摩擦子程序验证基准：滑距 4.866×10⁻² in、停时 4.866×10⁻⁴ s。
5. VUEL 须自定义稳定时间增量，这是与 Standard UEL 的关键差异。

## 关联
- **ch043**：第一批子程序（FRIC/UEL/UHARD 等的 Standard 侧）
- **ch045**：VUMAT/VWAVE 等
- **ch011/ch012**：被对照的内置材料模型
- **ch038**：摩擦内置模型基准（同一滑块算例）
- **外部概念**：WLF/Arrhenius shift、hypoelastic secant modulus、stochastic wave spectrum
