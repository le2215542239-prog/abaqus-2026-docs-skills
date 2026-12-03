# Chapter 004: Analysis Tests / Dynamic stress/displacement analysis

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Subspace dynamic analysis of a cantilever beam、Double cantilever elastic beam under point load、Explosively loaded cylindrical panel、Free ring under initial velocity、Large rotation of a one degree of freedom system、Motion of a rigid body in Abaqus/Standard、Rigid body dynamics with Abaqus/Explicit、Revolute MPC verification、Pipe whip simulation、Impact of a copper rod、Frictional braking of a rotating rigid body、Compression of cylindrical shells with general contact、Steady-state slip of a belt drive、Crash simulation of a motor vehicle、Truss impact on a rigid wall、Plate penetration by a projectile、Oblique shock reflections

## 核心要点
本章是动力应力/位移 benchmark 合集：隐式/显式时间积分精度、刚体动力学与 MPC、冲击/碰撞/穿甲、爆炸加载、率相关塑性对比。查"动力分析时间步/能量误差/接触算法选择/单元沙漏控制"时用本章。

## 关键概念
- **Subspace projection method**：以初始特征模态为全局插值基做非线性动力分析，cheap 但仅适合 mild 非线性/小系统；模态数靠试算收敛。
- **Hilber-Hughes 算子**：Abaqus 默认隐式动力积分算子，α=−0.05 带轻微数值阻尼；能量平衡误差可评估精度。
- **HAFTOL（half-increment residual tolerance）**：自动时间步精度控制，取典型力水平（如屈服力）。
- **Kinematic vs penalty contact（Explicit）**：kinematic 严格无穿透但冲击力依赖时间步；penalty 软化冲击、有穿透、能量存入 penalty spring 并以负 external work 体现。
- **Variable mass scaling**：高速冲击网格畸变时按稳定时间增量下限缩放单元质量。
- **Eulerian analysis + adaptive mesh refinement**：处理极端畸变的替代方案。

## 各算例要点（考核对象 → 模型设置 → 对比结论/误差）

### Subspace dynamic cantilever（子空间动力）
- 20×B21 悬臂梁 + ITSUNI 非线性弹性支座（间隙 12.7×10⁻⁵ mm，弹簧率 35025 kN/m）；基底加速度以分布载荷幅值曲线引入。6 个特征模态的子空间解与 2 个模态差异很小；与直接隐式积分及 Shah et al.(1979) 对照。

### Double cantilever beam（双固支梁突加载荷）
- **考核对象**：时间步长、自动步容差、Newton vs quasi-Newton 的精度；膜效应刚化。
- **设置**：5×B23；固定步 25/50/100 µs 与自动步 HAFTOL 44.48/222.4/4448 N 九种工况；quasi-Newton 不重算 Jacobian，容差选对则精度无损。
- **误差**：最准确解能量误差 0.7%，最差 9.7%；自动步一致优于固定步；half-increment residual 是好的误差指示器。

### Explosively loaded cylindrical panel（爆炸加载柱面板）
- 6061-T6 铝（E=72.4 GPa、屈服 303 MPa、理想塑性），319 mm 长、120° 扇形、R=74.6 mm、t=3.18 mm；60° 对称模型，BLAST 节点集给 144 m/s 初始径向速度。Standard 用全部壳单元类型对比（一阶 8×16、二阶 4×8）；Explicit 用 S4R 三种加密（至 32×64）+ S4RS/S4RSW 小应变 + shell offset 0.5 + ENHANCED hourglass control 对比。

### Free ring under initial velocity（自由环爆炸加载）
- **考核对象**：rate-independent vs rate-dependent（viscoplastic）塑性；与 Clark/Witmer 实验对比。
- **设置**：6061-T6 环 OD 152.4 mm；半环 18×B21（Explicit 另用 S4R）；7 点 Simpson 截面积分；粘塑性 ε̇=D(σ/σ0−1)^p，D=6500/s、p=4；120° 弧段给初速 174.1 m/s，端点 130.55 m/s 以匹配总动能（302.2 N·m）；Standard 自动步 HAFTOL=27600 N。
- **结论/误差**：率相关模型与实验形貌吻合"remarkably good"（作者提示部分侥幸，D、p 取值任意）；2.6 ms 时约 74% 能量耗散为塑性功；总能量与初始动能差仅 0.02%（无数值耗散）。

### Large rotation 1-DOF system（单自由度大转动）
- 压杆刚化失稳（shallow arch 型）：T2D2（对数应变+恒体积面积更新）与 SPRING 单元两种模型，应变小时两者差异微小、大应变会显著；位移控制，无未知数，关闭自动增量取等间隔解。此类问题不能用 eigenvalue buckling。

### Rigid body motion / dynamics（刚体运动，Standard & Explicit）
- 无力自由转动对称刚体：ROTARYI（I1=0.25, I2=1, I3=2）+ MASS 激活平动自由度 + BEAMMPC 挂 dummy 节点追踪主轴；三维转动惯量产生非对称矩阵项，须 unsymmetric solver；去掉数值阻尼。200 增量、每增量 1 次迭代；进动频率 6.268 与解析一致（大转动下主轴随体旋转，观测周期 0.5 而非 1.0）。
- Explicit 刚体动力学：弹簧+接触刚体平面运动，MASS/ROTARYI 在参考节点 vs 表面点质量两种建模（转动惯量等效则解析解相同）；dummy continuum 单元控制时间增量。

### Revolute MPC verification（曲柄转动）
- 三段 400 mm 杆（B31H hybrid 梁，大转角刚构件收敛快），REVOLUTE MPC 连接：关节两侧各一节点 + 第三节点定义转轴，其自由度 6 为相对转角。

### Pipe whip（管道甩击）
- 两钢管（OD 168.275 mm、壁 10.97 mm、跨 1270 mm），撞击管绕支点 75 rad/s 初速；S4R + 中部加密；Explicit 用 general contact，Standard 用 contact pair；附 ENHANCED hourglass control 对照。

### Impact of a copper rod（铜杆撞刚性墙）
- 32.4 mm 铜杆、227 m/s；CAX4R 10×36 与 C3D8R 2700 单元；对比 hourglass control 选项与 kinematic formulations（section controls 减少单元级计算、不改稳定步长）；CAX6M/C3D10M 修正单元对照；variable mass scaling 防畸变单元拖小步长；另有 Eulerian + adaptive refinement（等效塑性应变 >0.1 区域加密）与粗 Eulerian 对照。无摩擦无分离时可直接约束端面代替接触。

### Frictional braking（旋转刚体摩擦制动）
- 刚性鼓（R=200 mm，60 rad/s，M=5 kg，I=0.175 kg·m²）被超弹性垫（polynomial N=1，C10=0.552 MPa 等）以 0.35 MPa 压紧、Coulomb μ=0.15 制动至停。二维鼓：analytical rigid surface vs 72×R2D2；三维五种建模：analytical surface、R3D4、M3D4R/S4R/C3D4 零密度单元纳入 rigid body；参考节点在质心时用 MASS+ROTARYI 定义惯量；垫背面刚性板约束只许法向运动。二维/三维共同验证。

### Compression of cylindrical shells with general contact（薄壳压扁）
- 三个钢壳在刚性盒中以 130 m/s×10 ms 压至原体积约半；考核 double-sided shell 接触：general contact（全包含表面最简）vs penalty / penalty+kinematic contact pairs；contact pair 有 "bull-nose" 边缘延伸而 general contact 没有，结果有差异；故意反转部分单元法向验证双面法向自动识别。

### Belt drive steady-state slip（带传动稳态滑移）
- 预紧弹性带绕 1 m 刚性鼓 180°，端部 50000 N，μ=0.2；两步：先预紧（鼓固定）再加速鼓至给定角速度；smooth-step amplitude 平滑加载 + mass proportional damping 抑制振荡；稳态滑移时两端力差×0.5 m 即抵抗力矩。

### Crash simulation of a motor vehicle（汽车斜碰撞）
- 车架比例模型 13.89 m/s（50 km/h）撞 30° 斜刚性墙；B21 梁单元；node-based surface + analytical rigid surface 无摩擦 contact pair；与实验变形形态合理吻合。

### Truss impact on a rigid wall（桁架撞墙）
- **考核对象**：kinematic vs penalty contact 的能量/接触力特性（提取文本中该页的 Problem description 段缺失，仅有结果讨论部分）。
- **结论**：kinematic 接触压缩起始提前一个增量、峰值接触力估计很好，但初始冲击力依赖时间步长（步长缩小 0.25 倍时冲击力被高估——接近速度须在更短间隔内归零）；penalty 软化冲击、需极细网格才见力突变，峰值估计合理；回弹后动能不完全恢复：penalty 耗散主要来自 bulk viscosity + 默认 viscous contact damping，kinematic 耗散来自 bulk viscosity + 算法本身吞掉接触节点动能；penalty spring 能量以负 external work 记录，不计入 strain energy；两种算法随网格加密都趋向解析解。

### Plate penetration by a projectile（弹体穿板）
- 2024-T4 铝板（t=1.3 mm、Ø50 mm）被 20 mm、40° 锥角、0.11 kg 刚性弹体以 400/600/800/1000 m/s 穿透；轴对称 5×50 网格向中心偏斜；轴心节点不加径向约束（弹体开孔），弹尖给微小负径向位置防漏接触；单元失效删除后节点作为质点仍参与接触（动量传递）；必须用 node-based surface（失效单元不能定义 element-based surface）。
- **方法**：三个 parametric study（.psf）：网格收敛（厚向 5/7/9 × 径向 50/70/90）、接触算法对比、材料模型对比（Mises+各向同性硬化 σ=44.2+29.2ε̄^p ksi vs 高屈服理想塑性，剪切失效应变 50%）。弯曲显著时厚向至少 4 个线性减缩积分单元；无失效删除则分析因畸变提前终止。

### Oblique shock reflections（斜激波反射）
- 理想气体激波在二维通道遇 15.13° 楔形产生规则反射→Mach 反射（Mach stem、triple point）；CPE4R；ideal gas EOS（气体常数 0.2、cv=0.5，非真实气体）；隔膜瞬时移除起爆；与 Amsden & Ruppel(1981) 参考解对照。

## 常见误区
- **kinematic contact 的时间步敏感性**：接触区附近单元稳定步长远大于实际步长时，冲击力被高估；要冲击力历史用 penalty 或核实步长。
- **penalty spring 能量不在 strain energy 中**：能量平衡分析时找负 external work。
- **高速冲击不做单元失效**：严重畸变使稳定步长崩溃、分析提前终止。
- **失效单元上定义 element-based surface**：应改用 node-based surface。
- **用动态仿真求准静态解**：加载速率显著影响结果（橡胶盘、本冲击算例均证实）；动能 <0.1% 内能才可视为准静态。

## 要点速记
1. 非线性动力先控三件事：网格离散、时间步（自动步+HAFTOL）、步内平衡收敛。
2. 能量平衡是精度标尺：好解能量误差 <1%。
3. 率相关塑性对高速爆炸问题影响巨大，参数须谨慎标定。
4. 冲击接触力对比：kinematic 准确但步长敏感；penalty 软化但稳健。
5. 大转动刚体分析用 unsymmetric solver 并关掉数值阻尼。
6. 显式准静态用 smooth-step amplitude + 质量比例阻尼，并监控动能占比。

## 关联
- **ch005**：模态叠加类动力分析（subspace 方法的近亲）。
- **ch002**：静力 Riks / 接触算法对照。
- **ch008**：Eulerian 分析（铜杆冲击的 Eulerian 变体）。
- **外部概念**：Hilber-Hughes-HHT 积分、Courant 稳定步长、mass scaling、hourglass control（ENHANCED 选项）。
