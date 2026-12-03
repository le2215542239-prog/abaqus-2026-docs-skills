# Chapter 017: Creating and analyzing a model using the Abaqus/CAE modules（5/42）—— 材料编辑器操作与各向同性弹性/超弹性定义任务页

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：browsing/modifying material behaviors；rate/temperature/field variable 数据；suboptions/test data；Evaluate 的 X–Y 图（hyper/visco/hyperfoam）；density、depvar、regularization、user material/field/output variables；elastic properties 与 Fail Stress/Fail Strain；isotropic hyperelastic 直接参数与试验数据（uniaxial/biaxial/planar/volumetric/hysteresis）

## 核心要点
本章是材料编辑器的通用操作手册（行为列表、温度/应变率/场变量列、suboption 编辑器）+ General 类与弹性/超弹性行为的具体输入页；在 Edit Material 对话框里边做边查。

## 关键概念：材料编辑器通用操作
- **Selected behavior list**：从下方菜单添加行为；子选项/试验数据缩进显示；点选行为即在下部数据区改参数；删除行为时其子选项一并删除；按住行为按 F1 看该行为帮助。
- **通用数据开关**：`Use temperature-dependent data`（加 Temp 列）；`Use strain-rate-dependent data`（加 Rate 列）；`Number of field variables`（加 Field n 列）；表格右键可排序/从 ASCII 文件读入/生成 X–Y data。
- **Suboption Editor / Test Data Editor**：数据区右上角菜单进入；对话框显示期间主菜单 Help 不可用，须选中控件按 F1。
- **Evaluate 对话框通用项**（Material→Evaluate）：Source 选 Test data（由试验数据算系数）或 Coefficients（用定义中的系数画图）；Standard Tests 逐项给最小/最大应变；失败时看 message area 中 .dat 路径定位曲线拟合问题；结果 X–Y 数据进 X–Y Data Manager，可拷入 .odb。

## General 类行为
- **Density**（General→Density）：Distribution=Uniform 或选 analytical field (A)/discrete field (D) 定义空间变密度；可温度相关+场变量；数据列 Mass Density（ML⁻³）、Temp、Field n。
- **Depvar**（General→Depvar）：Number of solution-dependent state variables=每个积分点/contact secondary node 预留的 SDV 数；Variable number controlling element deletion=控制单元删除标记的状态变量号。
- **Regularization**（General→Regularization，Explicit）：给误差容差，Explicit 把用户表格数据正则化为分段线性（各点误差 < 容差×因变量范围），减少查表成本。
- **User Material**（General→User Material，Standard）：选 User material type；刚度阵非对称时勾 Use unsymmetric material stiffness matrix；Data 表填 Mechanical Constants / Thermal Constants。
- **User Defined Field**（General→User Defined Field，Standard）：引用 USDFLD——场变量定义为时间、材料点输出量、材料方向的函数，材料属性随解变化。
- **User Output Variables**（General→User Output Variables）：Number of user-defined variables=每个材料计算点预留的 UVARM 变量数。

## 弹性（Mechanical→Elasticity→Elastic）
Type 选项与数据：Isotropic（E、ν）；Engineering Constants（三向 E、ν、G，正交各向异性）；Lamina（平面应力正交：E₁、E₂、ν₁₂、G₁₂、G₁₃、G₂₃——后两者定义壳横向剪切）；Orthotropic（9 个刚度参数，FL⁻²）；Anisotropic（21 个刚度参数）；Traction（warping 单元或 cohesive 非耦合：法向+两切向模量）；Coupled Traction（cohesive 耦合：6 个模量）；Shear（剪切模量，线弹性偏量模型）；Bilamina（拉压不同模量的平面应力正交：拉伸/压缩 E、ν、G 各一组）。均可温度/场变量相关。
- **Fail Stress**（Suboptions→Fail Stress）：列=Ten/Com Stress Fiber Dir、Ten/Com Stress Transv Dir、Shear Strength S、Cross-prod Term Coeff（仅 Tsai-Wu，默认 0，给出 X* 时忽略）、Stress Limit X*（仅 Tsai-Wu，非零时忽略 cross-prod 系数）。
- **Fail Strain**（Suboptions→Fail Strain）：列=Ten/Com Strain Fiber Dir、Ten/Com Strain Transv Dir、Shear Strain（X–Y 面）。
- 列多时拉宽对话框才能看全。

## 各向同性超弹性（Mechanical→Elasticity→Hyperelastic）
- **Strain energy potential 列表**：Arruda-Boyce（eight-chain）、Marlow、Mooney-Rivlin（=Polynomial N=1）、Neo Hooke（=Reduced Polynomial N=1）、Ogden、Polynomial、Reduced Polynomial、User-defined（UHYPER 子程序，仅 Standard；可勾 Include compressibility，默认不可压；须给 Number of property values）、Van der Waals（Kilian）、Yeoh（=Reduced Polynomial N=3）、Unknown（配合 Evaluate 选势）。
- **直接给参数**（Input source=Coefficients；Marlow 与 Unknown 不可用）：Ogden/Polynomial/Reduced Polynomial 须选 Strain energy potential order N；各模型参数（μ、α、D、Cᵢⱼ、a、β 等——符号详见原文，提取文本中公式符号缺失）；viscoelastic 材料还须设 Moduli time scale（long-term/instantaneous）。
- **试验数据**（Input source=Test data）：deviatoric 响应由 Uniaxial/Biaxial/Planar 数据定义；volumetric 响应四种方式：Ignore test data（Standard 视为不可压；Explicit 按 ν=0.475）、Volumetric test data、Poisson's ratio、Lateral nominal strain（随主试验数据提供）；Van der Waals 的 Beta 可 Fitted value 或 Specify（仅一种试验数据时建议 β=0）。
- **试验数据编辑器**（Test Data→Uniaxial/Biaxial/Planar/Volumetric Test Data）：均可 Apply smoothing（Marlow 强烈推荐；设置左右各取几点做最小二乘多项式拟合）；Marlow 可加 Include lateral nominal strain、温度、场变量。数据列：Uniaxial/Biaxial/Planar=Nominal Stress、Nominal Strain、（Lateral Nominal Strain）、Temp、Field n；Volumetric=Pressure p、Volume Ratio J、Temp、Field n。注意：**含 lateral nominal strain、温度相关或场变量时，Evaluate 只能评估 Marlow 势**。
- **Hysteresis**（Suboptions）：定义循环加载下应变率相关的滞回行为。
- **Evaluate（hyper）**：可同时勾选 viscoelastic 评估；Test data 源须勾选所用数据类型；评估 Marlow 时指定 deviatoric 数据类型、拉/压/两者、是否用 volumetric 数据。

## Viscoelastic 评估（时域）
前提：时域定义且与 hyperelastic/elastic 数据共存。Source：Test data 或 Coefficients（Prony/relaxation/creep 定义时用 hyperelastic/elastic 系数；frequency 定义时用频率系数）。Test data 中 **Combined 不能与 Shear/Volumetric 同选**。Normalized Response Plots：勾 Stress Relaxation / Creep 并给时间段；频率数据定义时此项不可用，改为输出对数频率轴的剪切/体积模量曲线（Prony 项由时域转频域得到——建议在使用域内独立验证）。

## 常见误区
- **用 Coefficients 源评 Marlow/Unknown**：无效组合，Marlow 必须由试验数据定义。
- **Fail Stress 的 Tsai-Wu 项乱填**：X* 非零时 cross-prod 系数被忽略。
- **试验数据不平滑直接拟合 Marlow**：噪声会被原样采用，先 Apply smoothing。
- **频域粘弹想画图评估**：CAE 内不能评，评估数据只写 .dat。

## 要点速记
1. 行为数据缺列？先勾温度/应变率/场变量开关。
2. 超弹性首选 Evaluate 对比试验曲线再定势与阶次 N。
3. 体积行为别忘定义：不可压假定与 Explicit 的 ν=0.475 差别很大。
4. 表格右键从 ASCII 读数据，比手敲快且少错。
5. 动态分析材料必须有 Density，否则 Job 报错。

## 关联
- **ch016**：材料/截面/Evaluate 总流程与材料库。
- **ch018**：hyperfoam、low-density foam、hypoelastic、porous elastic、viscoelastic 定义、塑性硬化。
- **ch003**：表格数据通用编辑技巧。
- **外部概念**：UHYPER/USDFLD/ORIENT 用户子程序、Prony 级数、Tsai-Wu 理论。
