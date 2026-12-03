# Chapter 002: Analysis Tests / Static stress/displacement analysis

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Beam/gap example、Analysis of an anisotropic layered plate、Composite shells in cylindrical bending、Thick composite cylinder subjected to internal pressure、Uniform collapse of straight and curved pipe segments、Snap-through of a shallow cylindrical roof、Pressurized rubber disc、Uniaxial stretching of an elastic sheet with a circular hole、Necking of a round tensile bar、Concrete slump test、The Hertz contact problem、Crushing of a pipe、Radial stretching of a cylinder

## 核心要点
本章汇集 Abaqus/Standard 与 Abaqus/Explicit 的静力应力/位移 benchmark：接触切换、复合材料层合壳/实体、管道均匀压溃、snap-through、超弹性大变形、多孔塑性颈缩、Drucker-Prager 混凝土、Hertz 接触等。查"某类静力问题该选什么单元/算法、误差量级如何"时用本章。

## 各算例要点（考核对象 → 模型设置 → 对比结论/误差）

### Beam/gap example（间隙接触切换）
- **考核对象**：三根平行悬臂梁在 5 处间隙处的接触开闭切换逻辑（纯线性问题 + 接触非线性）。
- **模型设置**：每梁 5 个三次梁单元 B23；初始间隙 0.01；挤压载荷 0→200，10 个等增量直接给定增量步。
- **对比结论**：间隙按 3→5→2→(3 重开)→1、4 的顺序开闭；间隙 3 重开后恢复对称；载荷再加接触状态不再切换。验证接触状态机正确性。

### Anisotropic layered plate（各向异性层合板）
- **考核对象**：双层正交各向异性方板（±45° 铺层），薄壳解析解（Spilker 等）对比。
- **模型设置**：8×8 S9R5；16×16 S3R / SC6R；8×8 STRI65（discrete Kirchhoff）；均引入人为高横向剪切刚度以匹配薄壳理论；材料方向用局部坐标系或用户子程序 ORIENT 定义。截面非平衡（membrane-bending coupling），必须建整板。
- **注意**：无网格收敛研究；常弯曲应变单元加密应能提高精度。

### Composite shells in cylindrical bending（柱面弯曲层合壳）
- **考核对象**：2 层（90/0）与 3 层（0/90/0）板在正弦分布载荷下的弯曲；跨厚比 4–30。
- **模型设置**：Standard 用 1×10 S8R（每层 5 个截面积分点；general shell section 仅 3 个输出点，线弹性足够）；Explicit 用 2×10 S4R；另有 SC8R 堆叠 continuum shell（每层 1/2/4/8 单元）与 C3D20R composite solid 对照；正弦载荷用 DLOAD 子程序或 DCOUP3D 单元施加。
- **结论**：S4R/S8R/S8RT 考虑横向剪切，适合厚复合壳；continuum shell 堆叠适合局部行为研究。

### Thick composite cylinder（厚复合圆筒内压）
- **考核对象**：composite solid 单元；与 Lekhnitskii 解析解对比。内径 60 mm、外径 140 mm、8 层 [0°,90°]4、内压 50 MPa、平面应变。
- **模型设置**：四分之一模型，环向 4 单元、轴向 1 单元，径向 1/2/4/8 单元（含非均匀网格）；每层 3 个截面积分点；材料用工程常数定义，两种铺层方向定义方法（双材料 vs 单层 orientation）均给输入文件。
- **误差水平**（归一化径向位移，解析解内侧 1.4410/外侧 0.1476）：单层 C3D8 误差 17.9%/263%；2 个非均匀 C3D20R 达 3.75%/0.34%；8 个 C3D20R 达 1.73%/1.35%。内侧径向应力（解析 −1.0）：2 单元 −0.741（25.9% 误差），8 单元仅改善到 −0.926（7.4%）。
- **结论**：厚度方向位移非线性时至少需要 2 个二次单元；单层实体单元不够用。

### Uniform collapse of pipe segments（管道均匀压溃）
- **考核对象**：直管与弯管在纯弯曲下的截面椭圆化均匀压溃（Brazier 型），ELBOW31B 与 S8R5 对比。
- **模型设置**：304 不锈钢实测曲线；内压（0–5.17 MPa）作为死载荷先加后保持，弯矩为活载荷；壁厚 7 个积分点（有应变反转时建议 ≥9）；ELBOW31B 用 4/6 阶 Fourier 插值；壳模型端面用 surface-based kinematic coupling（允许椭圆化、禁止翘曲）+ distributing coupling 去刚体模态；预计失稳故 prescribed rotation 而非力矩。
- **对比结论**：弹性直管零压结果与 Brazier 解在峰值前吻合；最高内压使峰值弯矩提高约 28%；弹塑性使弯矩大幅降低、椭圆化减轻；弯管开/闭弯矩响应差异大（闭弯矩仅达直管 20–25%）；ELBOW31B 与 S8R5 结果越过压溃点仍吻合。
- **警告**：真实结构仍可能发生菱形屈曲（diamond-pattern buckling），设计前需用精细壳模型另行考核。

### Snap-through of shallow cylindrical roof（浅圆柱壳跳跃）
- **考核对象**：modified Riks 方法追踪不稳定 snap-through；并与 volume proportional damping 自动稳定对比。
- **模型设置**：四分之一模型；6×6 S4R5、6×6 S4R、8×8 S3R、6×6 SC6R/SC8R；E=3.103 GPa。Riks：总载荷 3000 N、初始增量约 75 N，在 LPF=0.06（720 N）处终止；阻尼法：总载荷 1332 N、初始增量 10%。
- **对比结论**：约 600 N 处失稳，平衡载荷跌落到约 −380 N；与多位作者发表结果吻合良好；阻尼法在稳定段与 Riks 几乎重合，但 snap 段载荷近似恒定、无法指示离静平衡多远；优点是局部失稳时仍可用（Riks 可能失败）。

### Pressurized rubber disc（受压橡胶盘）
- **考核对象**：膜状结构有限应变超弹性；与 Oden(1972)、Hughes & Carnoy(1981) 对比。
- **模型设置**：厚盘 R=190.5 mm、t=12.7 mm（另 1.27 mm 薄盘）；Mooney-Rivlin C10=0.55 MPa、C01=0.138 MPa（等效 Ogden 参数亦给出）；Standard 用 CAX8H（5 单元径向渐变网格）；Explicit 需给定压缩性（默认 D1 使初始体积模量≈20×剪切模量）；外缘 pinned 约束用 equation constraint 实现；Riks 加载，压力超过约 0.07 MPa 后必须用 unsymmetric solver（load stiffness 非对称项）。
- **结论**：三方解吻合紧密；Mooney-Rivlin 与等效 Ogden 结果一致；Explicit 结果带动态效应，加载速率影响显著；演示了 surface-based fluid cavity 加载。

### Elastic sheet with circular hole（带孔弹性板拉伸）
- **考核对象**：四种超弹性模型（Mooney-Rivlin、Biderman、Ogden、Marlow）+ Prony 级数粘弹性组合；与 Oden(1972) 对比。
- **模型设置**：四分之一 2 mm 厚方板，孔半径 6.35 mm；32 个 CPS8R；平面应力不需 hybrid 单元（平面应变/轴对称/三维不可压缩才必须 hybrid）；Treloar 试验数据拟合 Ogden 三对参数；Marlow 分别用单轴/双轴/平面数据。常数：C10=0.1863 MPa、C01=0.00979 MPa 等。

### Necking of a round tensile bar（圆棒颈缩）
- **考核对象**：porous metal plasticity（Gurson-Tvergaard）+ void nucleation；与 Needleman、Aravas 等结果对比。
- **模型设置**：轴对称四分之一模型，中心加密；E=300、ν=0.3，q1=1.5、q2=1.0、q3=2.25，形核参数 εN=0.3、sN=0.1、fN=0.04；Explicit 加 porous failure criteria（fF=0.6、fC=0.59）；Standard 用初始几何缺陷诱发颈缩并限最大增量控制隐式积分精度，Explicit 靠应力波自然起颈。
- **对比结论**：Standard 最大载荷在名义应变约 10.2%，19% 应变处力-应变曲线与空洞体积分数/静水压云图与 Aravas(1987) 吻合；Explicit 最大载荷约 9%，因高速加载耦合动态效应与 Standard 有小差异；对称假设下无法形成真正的 cup-cone fracture。

### Concrete slump test（混凝土坍落度）
- **考核对象**：extended Drucker-Prager 三种屈服准则（linear/hyperbolic/exponent）退化为线性模型的参数换算。
- **模型设置**：Famiglietti & Prevost 数据，E=2.25、ν=0.125、密度 0.1；Mohr-Coulomb 参数（c=0.0011547，摩擦角 0°/5°/20°/35°）按平面应变关联流动换算为 linear Drucker-Prager；exponent 模型默认参数 0.1。
- **注意**：hyperbolic/exponent 均无法退化为 0° 摩擦角（Mises）情形；过小换算参数会导致收敛问题。（提取文本中该页前半部分的试验描述与结果缺失，仅含材料参数部分。）

### The Hertz contact problem（赫兹接触）
- **考核对象**：接触能力的经典验证；同时演示 substructuring 与动态接触。
- **模型设置**：两相同无限长圆柱，R=254 mm，E=206 GPa、ν=0.3，无摩擦，直径切面下移 10.16 mm 加载；Standard 二维 20 个 8 节点平面应变单元，三维接触面用 C3D27（保留接触面中面节点，强烈推荐）；Explicit 用 CPE4R/CPE6M/C3D8R/C3D10M；Standard 用 Simpson 积分避免压力振荡；小滑动可选 small-sliding。
- **对比结论/误差**：kinematic contact 最大压力与经典解误差 <1%；penalty contact 因穿透压力显著偏低、应力显著偏低——位移控制加载 + 纯弹性 + 粗网格 + 强约束区域时 penalty 穿透影响大；子结构法大幅省时但含数据管理 overhead，纯线性问题反而变慢。

### Crushing of a pipe / Radial stretching of a cylinder
- **Crushing**：四分之一管段，8 节点全积分 hybrid 平面应变单元（厚向 2、周向 8）；解析刚性面 + 无摩擦 contact pair；另有 SC8R continuum shell 对照（更贵）；与试验合理吻合。
- **Radial stretching**：空心圆柱内缘径向约束、外缘给定位移；20×20 CAX4R/CAX4/CAX8 与 CCL12/CCL24 圆柱单元对照；无收敛研究。

## 常见误区
- **厚复合材料用单层实体单元**：厚度方向应力/位移非线性时单层线性与二次单元都不可靠，至少 2 个二次单元（厚筒例中单层误差高达 17.9%）。
- **penalty contact 用于位移控制纯弹性接触**：穿透会显著低估压力与应力，优先 kinematic contact。
- **受压大变形忽略 load stiffness 非对称项**：橡胶盘压力超 0.07 MPa 后必须 unsymmetric solver，否则效率/收敛恶化。
- **均匀压溃结果直接用于设计**：需另查 diamond-pattern buckling。

## 要点速记
1. 厚复合结构优先壳单元；必须用实体时厚度方向至少 2 个二次单元。
2. 三维二次单元接触面保留中面节点（C3D27 用法）。
3. snap-through 用 modified Riks；局部失稳备选 volume proportional damping。
4. 位移控制接触问题优先 kinematic contact，警惕 penalty 穿透。
5. 不可压缩材料平面应变/轴对称/三维必须用 hybrid 单元，平面应力不必。
6. 超弹性大变形压力加载记得 unsymmetric load stiffness。

## 关联
- **ch020/ch022**：continuum 与 shell 单元在弯曲问题中的性能对比（厚筒例引用）。
- **ch025**：超弹性材料拟合（橡胶盘、带孔板所用模型）。
- **ch026**：Drucker-Prager、多孔塑性材料测试。
- **外部概念**：Hertz 接触理论、Brazier 压溃、Gurson-Tvergaard 多孔塑性、NAFEMS 基准体系。
