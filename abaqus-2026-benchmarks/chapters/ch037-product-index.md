# Chapter 37: Product Index

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus/Standard、Abaqus/Explicit、Abaqus/CAE、Abaqus/Aqua、Abaqus/Design 产品索引

## 核心要点
本章是 Benchmarks Guide 的产品索引：按产品（Standard/Explicit/CAE/Aqua/Design）列出本指南中适用的基准主题。想快速确认"某个产品在哪些 benchmark 中被考核"时查阅。

## 关键概念
- **产品索引（Product Index）**：每条目是指南中一个算例页面，表示该产品参与该算例。
- **提取异常说明**：Abaqus/Standard 索引页在提取文本中仅保留了 "Fundamental tests of creep behavior"（Test 1A–12C）一节，其余条目（链接文本）在提取中缺失；事实上 Standard 覆盖本指南绝大多数算例。Explicit/CAE/Aqua/Design 四页完整。

## 参考表

### Abaqus/Explicit 适用主题（按类别归纳）

| 类别 | 算例 |
| --- | --- |
| 声学 | Acoustic radiation impedance of a sphere in breathing mode；Acoustic-acoustic tie constraint（2D/3D）；Acoustic-structural interaction in an infinite acoustic medium |
| Adaptivity (ALE) | Adaptivity patch test；Advection in a rotating frame；Indentation with different materials；Compaction wave / Wave propagation in a shock tube；Water sloshing in a pitching tank；Wave propagation with different materials |
| 动力/冲击 | Buckling of a column with general contact；Compression of cylindrical shells with general contact；Explosively loaded cylindrical panel；Free ring under initial velocity（率无关/率相关塑性对比）；Frictional braking of a rotating rigid body；Impact of a copper rod；Oblique shock reflections；Pipe whip；Plate penetration by a projectile；Rigid body dynamics；Steady-state slip of a belt drive；Truss impact on a rigid wall |
| 复合材料 | R0031(1)(2)(3) 三题；Delamination analysis of laminated composites |
| 材料 | Anisotropic hyperelastic modeling of arterial layers；Rubber under uniaxial tension；Transient thermal loading of a viscoelastic slab；Biaxial tests on gray cast iron；Crushable foam（indentation/simple tests）；混凝土三题（notched beam 3-point bending、mixed-mode、one-way slab）；Stretching of a plate with a hole；Pressurization of a thick-walled cylinder |
| Eulerian | Deflection of an elastic dam under water pressure；Eulerian analysis of a collapsing water column |
| 热/热-力耦合 | Coupled temperature-displacement（1D gap conductance/radiation）；Freezing of a square solid（Stefan problem）；Quenching of an infinite plate |
| 无限元 | Wave propagation in an infinite medium |
| 岩土 | Finite deformation of elastic-plastic granular material；Limit load with granular materials；Pressure on infinite geostatic medium |
| NAFEMS | LE1/LE2/LE3/LE5/LE6/LE7/LE8/LE10；T2/T3/T4；Test 5T/13T/21T（瞬态强迫振动） |
| 特殊单元 | Fluid filled rubber bladders |
| 静力/准静态 | Composite shells in cylindrical bending；Concrete slump test；Necking of a round tensile bar；Pressurized rubber disc；The Hertz contact problem |
| 壳单元考核 | Twisted beam；Continuum/shell bending 线性对比；Shell bending under a tip load；Propeller rotation；Skew sensitivity；Barrel vault；Pinched cylinder/sphere；Shallow spherical cap transient；Variable thickness shells |
| 水下冲击 (USA) | 1D underwater shock；Submerged sphere/cylinder；1D cavitation；Plate/cylindrical/spherical shell 对平面 step 与指数衰减波的响应（含 fluid-filled、air-backed、water-backed 耦合版）；Beam elements to a planar wave |

### Abaqus/CAE 适用主题
- Eulerian analysis（Eulerian 分析建模）。
- XFEM 裂纹扩展：Crack propagation in a plate with a hole；Crack propagation of a single-edge notch。

### Abaqus/Aqua 适用主题
- Near bottom pipeline pull-in and tow；Pull-in of a pipeline lying directly on the seafloor；Slender pipe subject to drag（"reed in the wind"）。

### Abaqus/Design 适用主题
- Design sensitivity analysis for cantilever beam；Sensitivity analysis of NAFEMS 3DNLG-1（Z 形悬臂大挠度）；圆孔板应力集中系数灵敏度。

### Abaqus/Standard 适用主题
- 提取文本中仅保留 "Fundamental tests of creep behavior"（Test 1A–12C，见 ch033/ch034）。其余条目在提取文本中缺失；实际上 Standard 参与本指南几乎所有非 Explicit 专属算例（LE/T/FV/强迫振动 H/R、NL、3DNLG、断裂、蠕变、固结、声学、子结构等章节）。

## 常见误区
- **把索引当能力边界**：索引只表示"该 benchmark 使用了该产品"，不代表其他产品不能算该类问题。
- **依据本提取文本判断 Standard 覆盖范围**：Standard 索引页在提取中不完整，勿得出"Standard 只测蠕变"的错误结论。

## 要点速记
1. 按产品反查 benchmark 用本章；按分析类型正查用各章（ch002–ch036）。
2. Explicit 专属特色集中在：水下冲击（USA）、ALE adaptivity、Eulerian、general contact 屈曲/压溃、冲击穿透。
3. CAE 仅索引 Eulerian 与 XFEM 两个建模能力相关算例。
4. Aqua 全部为海底管线算例；Design 全部为灵敏度分析（DSA）算例。

## 关联
- **ch033/ch034**：Standard 索引中保留的蠕变测试正文。
- **ch014**：Abaqus/Aqua 算例正文；**ch018**：Design sensitivity 算例正文；**ch008**：Eulerian 算例正文；**ch019**：XFEM 算例正文。
