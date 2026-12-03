# Chapter 012: Material Verification / Mechanical properties（2/2）

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Creep、Concrete smeared cracking、Concrete damaged plasticity、Two-layer viscoplasticity、Brittle cracking、Cracking tension-shear、Hydrostatic fluid、Composite/mass/rotary inertia damping、Material damping、Mass proportional damping in Explicit、Structural damping、Thermal expansion（Standard/Explicit）、Field expansion、Multiscale materials、Cure modeling、Plasticity corrections

## 核心要点

本章是材料力学性能验证第二半：蠕变、混凝土与脆性开裂、各类阻尼模型、热膨胀/场膨胀、多尺度材料、固化建模与塑性修正。查这些模型的基准参数与判定结论时用本章。

## 各组算例要点

### 蠕变（Mises creep）
- E=20.0E6、ν=0.3；蠕变律基准参数：
  - **Time/strain-hardening power law**：A=2.5E−27、n=5.0、m=−0.2。
  - **Hyperbolic-sine law**：A=2.5E−27、B=4.4E−4、n=5.0、R=8.314。
  - **Anand law**、**Darveaux law**（C1=1.0E6、C2=2.25E−12 等）、**Double power law**（A1=1.5E−10、A2=2.5E−11 等）——参数逐字见原文表格（部分系数名在提取文本中缺失）。
- 单单元均匀变形，全部积分点结果相同。

### 混凝土
- **Smeared cracking**（C3D8/CPS4/T3D2，Standard）：E=4.65E6、ν=0.18；双轴/单轴压应力比 1.18、单轴拉/压比 0.1、塑性应变比 1.25、开裂拉应力/压应力比 0.2；硬化曲线 1300→4650→2000（塑性应变至 0.0035）；开裂拉应力线性降至零：应变准则 5.0E−4，恒定断裂能准则（mcou0o*hut.inp）位移准则 6.0E−4。
- **Damaged plasticity**（Standard+Explicit）：E=2.648E+10、ν=0.167；剪胀角 15.0、流动势偏心 0.1、双轴/单轴压塑性应变比 1.16、不变量应力比 Kc=0.6667、黏度 0.0；压缩行为表（应力 24.019E6→峰值 32.358E6→21.907E6，对应损伤 0→0.714）。

### Two-layer viscoplasticity（C3D8R/CPS4R/SAX1，Standard）
- 三种塑性定义交叉验证：Mises 理想塑性（屈服 200）、Mises 线性运动硬化（200→220@0.0009）、Hill 理想塑性（各向异性屈服比全 1.0，与 Mises 等价）。
- 粘性律：LAW=TIME 与 LAW=STRAIN（A=1.0E−6、n=1.0、m=0.0、f=0.25）；各向异性粘性比全 1.0 时与粘性 1 等价——用"等价退化"验证各向异性实现。

### 脆性开裂（Explicit）
- **Brittle cracking**（CAX4R/C3D8R/CPS4R/CPE4R/B21）：21 个单单元加载/卸载/再加载，穷举单裂缝与多裂缝的全部激活组合；CAX4R/C3D8R 不能同时产生三条裂缝故单独成行。
- **Tension-shear**：验证 shear retention 公式；回应"固定正交裂缝模型剪切过刚"的争议（Rots & Blaauwendraad 1989）——Abaqus/Explicit 的实现因剪切保持处理方式而不过刚。

### Hydrostatic fluid（F2D2/F3D4，Standard）
- fluid cavity 生成的流体块均匀变形；关注腔参考节点的压力、温度、腔体积；pneumatic 流体报告的是**表压**（gauge pressure）；共五步。

### 阻尼模型
- **Composite damping（Standard）**：spring+mass+rotary inertia 特征值系统；MASS/ROTARYI 均指定 composite damping；每模态复合阻尼=单元质量×阻尼值投影到模态并按广义质量归一；六个请求模态的阻尼均等于 0.01；mdacmo1yfr_anis_mass.inp 测各向异性质量；均测 LOAD CASE。
- **Material damping（stiffness proportional + band-limited，Standard+Explicit）**：一维波在单排单元中传播衰减；连续体与结构单元（11 类）；幅值与频率随时间下降直至内能归零、杆获得恒定纵向速度。
- **Mass proportional damping（Explicit，T3D2）**：无质量桁架+端点集中质量（由桁架密度凝聚而成）；预拉伸后释放做小振幅振动，与精确解对照。
- **Structural damping（Standard，13 类单元）**：单单元结构单轴谐激励 steady-state dynamic；材料 A1（线弹性+结构阻尼）与材料 A2（结构等效粘弹性、无结构阻尼）响应应完全相同；覆盖常数与频率相关结构阻尼。

### 热膨胀
- **Standard**（tangent 与 secant）：弹塑性材料（E=193.1×10⁹、ν=0.3 等六表参数），温度 0°→100° 线性升高；热应变与解析解吻合。
- **Explicit**（21 类单元 × 22 种模型）：isotropic/orthotropic/anisotropic/lamina 弹性、hyperelastic（polynomial/Ogden/Arruda-Boyce/Van der Waals）、hyperfoam、各塑性模型、visco-hyperelastic、visco-hyperfoam 的预定义温度场热膨胀单单元测试。

### 场膨胀（C3D8PT/QEC3D8，Standard）
- 多孔材料立方体无约束热膨胀与场膨胀；各向同性、几何非线性；无应力膨胀下总体积比=固体颗粒体积比、孔隙率 n 恒定；对数膨胀应变定义固体/孔隙流体两相伸长；全饱和假设；内置能力与用户子程序 UEXPAN 均测。

### 多尺度材料（C3D8R，mean-field homogenization）
- 四种线弹性复合体系：①钢基体（250 GPa）+ 两组各 10% 无限长圆柱对齐夹杂（750/1000 GPa）；②3.16 GPa 基体 + 73.1 GPa 球形夹杂变体积分数；③70 GPa 基体 + 10% 长径比 20 的 prolate 对齐夹杂（300 GPa）；④4.5 GPa 基体体系。机械与热载荷单单元测试。

### 固化建模（Standard，10 类单元含 …T 耦合与 DC 系）
- 验证固化度、固化收缩应变与生热量；两种实现：内置专用材料选项（Modeling the Cure Process in Thermosetting Polymers）与专用固化建模选项及输出变量（Curing Processes in Polymers）；单单元、无应力/热载荷、初始温度 75，用初始条件赋予小固化度启动过程。

### 塑性修正（Neuber 与 Glinka 规则，Standard）
- 四单元单轴拉伸；三种塑性定义途径：Ramberg-Osgood、tabular、Mises yield surface；Ramberg-Osgood/tabular 在 general 与 static perturbation 程序中都计算修正，Mises 只在 static perturbation 中计算；等效应力应变与解析解吻合。

## 常见误区

- ** pneumatic 流体压力读数当绝对压力**：文档明确报告的是表压。
- **Mises 塑性在 general 步中期待 Neuber/Glinka 修正**：只有 static perturbation 程序计算。
- **Hill/各向异性粘性验证用非对称比值**：基准测试故意用全 1.0 比值退化为各向同性等价验证。
- **混凝土 smeared cracking 两种软化准则混用**：应变准则 5.0E−4 与断裂能位移准则 6.0E−4 对应不同文件族。

## 要点速记

1. 蠕变六律（power/hyperbolic-sine/Anand/Darveaux/double power）各有基准参数表，写 inp 前逐字核对。
2. 混凝土两模型分工：smeared cracking（Standard）与 damaged plasticity（Standard+Explicit）。
3. 阻尼四族：composite（模态归一）、stiffness proportional/band-limited（波衰减）、mass proportional（单自由度精确解）、structural（等效粘弹性对照）。
4. 结构阻尼验证技巧：用结构等效粘弹性材料做交叉验证。
5. 热膨胀分 tangent/secant（Standard）与 22 模型单单元（Explicit）。
6. 多尺度验证看 mean-field homogenization 四种夹杂几何。

## 关联

- **ch011**：弹性/塑性/损伤验证第一半。
- **ch014**：结构阻尼与稳态动力学程序。
- **ch013**：热性能（导热、比热、gap conductance）。
- **外部概念**：Ramberg-Osgood 关系、Neuber/Glinka 缺口修正、mean-field homogenization。
