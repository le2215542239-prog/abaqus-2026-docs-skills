# Chapter 003: Analysis Tests / Buckling analysis

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Buckling analysis of beams、Buckling of a ring in a plane under external pressure、Buckling of a cylindrical shell under uniform axial pressure、Buckling of a simply supported square plate、Lateral buckling of an L-bracket、Buckling of a column with general contact

## 核心要点
本章覆盖屈曲 benchmark 的标准两阶段方法：eigenvalue buckling prediction 估计临界载荷与模态 → 含几何缺陷的 load-displacement（Riks）后屈曲分析。查"屈曲分析流程、缺陷施加方式、各单元临界载荷精度、explicit 屈曲种子"时用本章。

## 关键概念
- **Eigenvalue buckling prediction**：线性摄动过程，求活载荷的放大系数使结构刚度奇异；仅对"stiff"结构（屈曲前小弹性变形）有设计价值；预载荷需另行叠加。
- **Imperfection sensitivity**：后屈曲刚度非正时，压溃载荷强烈依赖初始几何缺陷；通常以最低屈曲模态形状引入缺陷，幅值取厚度的 0.1%–10%。
- **Modified Riks method**：处理不稳定（载荷反转）后屈曲路径的标准算法。
- ** follower force（随动压力）**：环受外压屈曲时忽略随动效应可使临界载荷高估达 50%（Boresi, 1955）。
- **Geometric imperfection seeding（Explicit）**：先在 Standard 跑线性屈曲存 .fil，Explicit 读模态按比例扰动节点坐标；高对称模型必须种子缺陷，否则出现波长仅几个单元的虚假屈曲模态。

## 各算例要点（考核对象 → 模型设置 → 对比结论/误差）

### Buckling analysis of beams（梁屈曲）
- **考核对象**：I 截面细长梁的 Euler（弯曲）、lateral（侧向）、torsional（扭转）屈曲，与 Timoshenko & Gere 解析解对比。
- **模型设置**：12 m 梁，20×B31OS 或 10×B32OS；E=211 GPa、ν=0.3125；侧向屈曲载荷为 PZ 分布载荷 1 N/m；后屈曲用 Riks，缺陷取第一模态、最大转角=翼缘宽 1%；general beam section 配开口截面单元须指定 warping constants。
- **误差**：侧向屈曲解析 62.5 N/mm，20 个线性开口截面梁单元预测 62.47 N/mm；elastica 大变形后屈曲加载至 6 倍临界载荷；各模态屈曲载荷表与解析吻合，实际只需最低阶。

### Buckling of a ring under external pressure（环屈曲）
- **考核对象**：轴对称结构的非对称屈曲；验证 B21/B22、S8R/S8R5/S9R5/STRI65/STRI3、SAXA1n/SAXA2n、CAXA8n/CAXA8Hn（Fourier 模态 n=2,3,4）。
- **模型设置**：环 R=2.54 m，25.4×25.4 mm 方截面，E=206.8 GPa、ν=0.0；特征值分析用 45° 扇形——加载时两端对称、屈曲提取时 45° 端反对称（用第二套 boundary condition 实现）；载荷位移分析须改用两端对称的 90° 模型；缺陷幅值 10%/1%/0.1% 厚度。SAXA/CAXA 模型用 equation constraint 消 x 向刚体模态，且不能施加几何缺陷（只能加载荷缺陷）。
- **对比结论**：参考解临界压力 0.05171 MPa；除最粗网格外各模型均相当准确；5 个 B21 梁模型因线性插值偏刚；缺陷越小响应越接近特征值预测的突变。

### Buckling of a cylindrical shell under uniform axial pressure（圆柱壳轴压屈曲）
- **考核对象**：R/t=400 薄壳（L=20.32 m、R=2.54 m、t=6.35 mm）的密集模态屈曲；对特征值算法是严峻考验——数百个模态的临界应力在最低值的 15% 以内。
- **模型设置**：只建 1/4 环向波 + 半轴向长；加载边简支；S4R5/S4R/STRI3/STRI65/S9R5；活载边界条件与屈曲模态边界条件分两套定义；后屈曲网格改为对称边界（反对称假设对非线性不再成立）；缺陷用 Fortran 例程读 results file 生成扰动网格，或用 IMPERFECTION option（要求两分析网格一致）。
- **对比结论**：最低临界模态 (m=1, n=4)；Euler 柱模式 (1,0) 临界应力高出 250 倍以上；S9R5 精度最高，S4R5/S4R 略偏高，STRI3 因常膜应变偏刚，STRI65 与解析解非常接近且稳健；缺陷 1%、10% 厚度时峰值载荷与特征值解基本一致，100% 时降低约 12%。
- **注意**：高 m/n 模态临界应力几乎相同，粗网格无法分辨纵向高阶半波，特征向量图会显示"过多"模态。

### Buckling of a simply supported square plate（方板屈曲）
- **考核对象**：L/t=200 薄板单向受压，解析解 Ncrit=4π²D/b²。
- **模型设置**：1/4 板，2×2 或 4×4 网格；二阶单元（S8R5/S9R5/STRI65）边载荷按 Simpson 1:4:1 分配点载荷，一阶单元等值分配；另有热膨胀等效加载变体（α=10⁻⁶，临界温升 90°）。
- **对比结论**：除 4×4 S3R 外各网格均合理（S3R 常弯曲应变偏刚）；S8R5/S9R5 最准；最小缺陷（0.1% t）在载荷约 90 处刚度锐降，即特征值解 90.4；后屈曲始终正刚度，非灾难性失稳，不需要 Riks；热载荷情形用 Riks 亦验证可行。
- **实践**：近完善几何必须保持严格的默认平衡容差，否则解可能不切换到屈曲分支。

### Lateral buckling of an L-bracket（L 支架侧向屈曲）
- **考核对象**：0.6 mm 薄支架拉伸下的侧向屈曲触发。
- **模型设置**：S4 全积分 17/68/272 单元三种网格 + S4R 对照；参考解为 272×C3D20 面内 + 厚度 2 单元；以基本特征模态作为缺陷做非线性后屈曲。
- **要点**：第一模态对应压缩屈曲（反向），拉伸的相关模态是第二模态；默认 Abaqus 按绝对值升序同时算正/负特征值——要只取正特征值，用 Lanczos eigensolver 并将最小感兴趣特征值设为 0，保证缺陷方向与加载方向一致。

### Buckling of a column with general contact（含接触的柱屈曲，Explicit）
- **考核对象**：X 形截面柱被刚性压板 7 ms 内推转 31° 压屈；general contact vs penalty/kinematic contact pairs；壳侵蚀（shell erosion）。
- **模型设置**：柱高 1 m，翼缘宽 0.2 m、厚 3 mm；钢 E=200 GPa、屈服 250 MPa 理想塑性；端部 node-based surface 用 tie constraint 接压板；general contact 全包含表面最简；contact pair 不支持 >2 面片共边，故每条腿需双面表面做自接触；失效演示用 shear failure model（等效塑性应变 40% 删除单元）。
- **缺陷种子**：Standard 线性屈曲存 .fil → Explicit 读前三阶模态，缩放因子随模态号递减（最低模态分别取壳厚 1%/10%/100% 三个文件）；准静态下后屈曲形状应接近最低模态，加载率越高高阶模态参与越多；特征模态按最大变形 1.0（长度单位）归一化。

## 常见误区
- **完美几何直接做载荷-位移屈曲**：模型无后屈曲模态方向的位移，可能永不屈曲；必须种子缺陷。
- **把 eigenvalue buckling 用于弹塑性压溃**：塑性屈曲只能靠含缺陷的载荷-位移分析，特征值仅用于指导网格设计。
- **环/壳压力屈曲忽略随动载荷刚度**：薄环临界载荷可高估 50%。
- **忽略特征值符号**：拉伸构件的屈曲模态可能是第二（正）模态而非第一；用 Lanczos + 最小特征值 0 过滤。
- **高对称 Explicit 模型不加缺陷**：会出现仅跨几个单元的虚假短波屈曲模态。

## 要点速记
1. 屈曲分析两阶段：先 eigenvalue 估计载荷/模态并做网格收敛，再含缺陷 Riks 载荷-位移分析。
2. 缺陷取最低屈曲模态形状，幅值从厚度 0.1%–10% 扫描敏感性。
3. 周期对称结构屈曲用对称+反对称两套边界条件缩小模型；载荷-位移阶段回到全对称模型。
4. 开口截面梁单元配 general section 时必须给 warping constants。
5. Explicit 屈曲先用 Standard 算模态存 .fil 再做 imperfection seeding。
6. 薄壳轴压屈曲模态密集，S9R5/STRI65 精度最佳，S3R/STRI3 偏刚。

## 关联
- **ch002**：snap-through（Riks 与阻尼稳定对比）、管道压溃等相邻主题。
- **ch031**：NAFEMS NL4 snap-back、NL7 Lee's frame 屈曲 benchmark。
- **ch036**：3DNLG 系列几何非线性/屈曲测试。
- **外部概念**：Timoshenko & Gere 屈曲解析解；Lanczos eigensolver；IMPERFECTION option；Riks 算法见 Unstable Collapse and Postbuckling Analysis。
