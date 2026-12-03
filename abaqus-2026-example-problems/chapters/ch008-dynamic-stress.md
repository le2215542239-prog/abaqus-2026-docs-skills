# Chapter 008: Dynamic Stress/Displacement Analyses / Dynamic stress analyses

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：局部非弹性坍塌非线性动态分析、Detroit Edison 管道甩击实验、刚性/侵蚀弹体撞击侵蚀板、网球拍与球、变厚度燃油箱、汽车悬架、爆破管道闭合（JWL EOS）、膝部缓冲垫 general contact、压接成形、块体堆坍塌、容器跌落（泡沫缓冲+水）、铜杆斜撞击（ALE）、水箱晃动、Koyna 混凝土坝地震、铝型材准静态/动态渐进失效、棘爪-棘轮撞击、陶瓷靶高速撞击（JHB/JH-2）、多圆柱受限压缩

## 核心要点

本章是直接积分动态分析（Abaqus/Explicit 为主，含 implicit dynamic）例题集，覆盖冲击/穿甲/跌落/压溃/地震/晃动六类动态问题。核心技术线：单元删除与侵蚀接触（eroding contact）、损伤起始/演化准则、状态方程（JWL、Mie-Grüneisen、线性 EOS）、general contact 大规模接触定义、非结构质量与双精度等数值技巧。做碰撞、穿甲、跌落或地震类仿真时查本章。

## 关键概念

- **progressive failure + element removal**：等效塑性应变达临界值即瞬时删单元（刚弹撞板例取 100%）；真实材料用 ductile（应力三轴度函数）/ shear（剪应力比函数）/ MSFLD（颈缩失稳）准则 + 塑性位移线性损伤演化（例中演化位移 0.1）+ 默认 maximum degradation 删除单元。
- **eroding contact**：单元删除暴露新表面需能演化的接触面——general contact 支持两种方式：预先把可能暴露的内部面全纳入接触域（省内存可只含预期参与区），或暴露时动态生成激活；contact pair 不支持演化面。默认无 nodal erosion（失效单元的节点变成自由质点仍参与接触，本例动量传递显著故不建议开 nodal erosion）。
- **损伤起始准则选型（金属薄板）**：FLD（限线性应变路径）、FLSD（应力空间，对路径不敏感）、M-K（精确但贵）、**MSFLD**（与 M-K 精度相当、开销小，碰撞仿真推荐；OMEGA=0.001 滤波）；Hooputra 解析式可用少量实验（Erichsen、三点弯、缺口拉伸）标定 ductile/shear 参数，注意 Abaqus 应力三轴度定义与原文差 √3 因子。
- **状态方程（EOS）**：JWL（炸药，本例 A=520.6 GPa、B=5.3 GPa、R1=4.1、R2=1.2、ω=0.35）；Mie-Grüneisen 线性 Hugoniot（陶瓷/金属高压，c0、s、Γ0）；线性 EOS（水，体积模量当罚参数，可低 2–3 个量级）。
- **concrete damaged plasticity**：拉压双损伤变量；DAMAGET（拉伸损伤，单调不减）与 SDEG（刚度退化，随裂纹开闭可恢复）组合判读裂纹开/合；非关联塑性流必须激活**非对称求解器**；拉伸后行为用断裂能型 stress/displacement 曲线避免网格敏感。
- **Westergaard added mass**：坝-库水动力相互作用的简化——附加质量用户单元（UEL）实现；忽略它会漏掉上游面附加损伤区。
- **implicit dynamic application options**：quasi-static（初始化步，借惯性防刚体模态奇异）、moderate dissipation（多数动态接触仿真适用）。

## 命令与 API

- nonstructural mass：把集中质量改为非结构质量分布到单元上，同时增加单元质量与转动惯量 → 提高稳定时间增量（膝部缓冲垫例增量数减 40%，时间增量由梁单元控制时有效）。
- general contact inclusions 全自动 all-inclusive surface：多体接触（595 对块体、仪表板总成）最简定义方式；配 property assignment 赋摩擦等非默认属性。
- **feature angle criterion**：块体堆例中 edge-to-edge 接触必须包含几何特征边（cutoff 20°），否则棱-棱接触漏检。
- 刚性块分析无变形单元控制时间增量：需给固定时间增量（1e-6 s），注意接触罚刚度 ∝ 1/Δt²。
- 刚性弹撞半无限板：周边 CIN3D8 无限元；球面解析刚面优先（精度+性能），复杂面才用 R3D4 facet。
- 网球：T3D2 弦（初始应力 44.48 N）、R3D4 刚框、S4R 球 + surface-based fluid cavity（分子量/摩尔热容定义气体）；Explicit 超弹性必须给可压缩性（D1=0.0145 MPa⁻¹，K0/μ0=80）；初始双轴膜应力 pr/2t=155 kPa 由内压平衡算出。
- 水箱晃动：水 = Newtonian 粘性剪切模型 + 线性 EOS；剪切粘度按"等效剪切模量×稳定时间增量"取（datacheck 预估 Δt），使偏量内力比体量内力低几个量级；低/零剪切强度材料默认 hourglass 力不足，须提高 hourglass scaling factor；初始 geostatic 应力场平衡自重。
- JHB/JH-2 陶瓷内置用户材料：`ABQ_JHB_*` / `ABQ_JH2_*` 材料名调用（内置 VUMAT），SDV 输出见参考表；Case 3 演示用扩展 Drucker-Prager + Mie-Grüneisen EOS + Johnson-Cook 率相关 + ductile 准则标定出等价 JH-2 响应的完整换算流程（强度 a/b 标定、塑性功等效换算 ε̄^pl）。
- 长时程显式（Koyna 坝 10 s、Δt 6e-6 s，>100 万增量）：用**双精度**防舍入累积；此时 Standard 反而更经济。Explicit 不支持 HP 型静水压力 → VDLOAD 实现。
- Rayleigh 刚度比例阻尼：β = 2ξ/ω1，由频率提取得 ω1=18.61 rad/s → β=3.23e-3 s（3% 阻尼比）。
- Butterworth 滤波：显式反力曲线去高频振荡（铝型材 1000/1500 Hz、SLB 500 Hz）。

## 代码示例

本章无脚本代码示例；关键用户子程序与内置材料调用方式：

```text
*MATERIAL, NAME=ABQ_JHB_SiC      # 内置 JHB 陶瓷用户材料（VUMAT）
*MATERIAL, NAME=ABQ_JH2_SiC      # 内置 JH-2 陶瓷用户材料
```

- **说明**：JHB 假设 ω=1 时立即失效（损伤不渐进），JH-2 损伤随塑性变形渐进累积；附加质量用 2 节点 UEL 实现，静水压力在 Explicit 中用 VDLOAD 实现。

## 参考表

| 例题 | 模型/单元 | 关键设置 | 结果要点 |
| --- | --- | --- | --- |
| 管道甩击 | 广义平面应变单元（CPEG4I/CPEG6M）+ B21 梁 | 静力矩-曲率关系灌入非线性梁截面；轴力-应变由单向应力×当前面积（不可压缩） | 弯曲主导时弯-拉解耦近似合理 |
| Detroit Edison 甩击 | B23 三次梁 + truss 约束 | 塑性区应力+50% 近似率效应；7 点 Simpson 截面积分 | 率效应宜直接用率相关粘塑模型 |
| 刚弹/侵蚀弹撞板 | C3D8R + CIN3D8；CENTROID + 组合 hourglass | 删单元后内部节点暴露→node-based surface 接触；ductile+shear 准则、损伤演化能 500 N/m | general contact 演化面两法对比；自由飞散节点动量传递显著 |
| 膝部缓冲垫 | S3R/S4R + B31/T3D2 + R3D4 | all-inclusive general contact；6 m/s 初速；nonstructural mass | 少 40% 增量 |
| 块体堆坍塌 | 单 C3D8R/块；刚性 vs 可变形 | feature angle 20° 启用棱-棱接触；μ=0.15；重力×10 缩短演示时间 | 刚体罚刚度随 Δt 变化 |
| 容器跌落 | C3D8R（水/泡沫）+ 壳罐 + PC3D（SPH 版） | 主从角色反转（壳硬固须 shell 为 main）；两组 section controls 对比 | 泡沫顶面应力时程与压力传感器对比 |
| 铜杆斜撞击 | CAX4R + 解析刚面 | Johnson-Cook（A=90 MPa、B/n/m/C 等）、热分数 50%、绝热 | 120 μs 高速冲击 ALE 应用 |
| Koyna 坝 | CPS4R（760 个）；Standard+UEL 附加质量 / Explicit | 先重力（GRAV）+静水（HP）→地震加速度；半增量残差容差 1e7、最大 Δt 0.02 s | 4 s 后大振幅开裂；坝踵与下游折坡两条主裂缝交替开合、坝体整体稳定；Explicit 忽略水动力相互作用漏掉上游面损伤 |
| 铝型材失效 | S4R/S3R | ductile+shear+MSFLD 三准则；塑性位移演化 0.1；各向同性假设可接受（需与实验核对） | 三点弯与轴向压溃的载荷-位移、断裂形貌均在实验散布带内 |
| 棘爪-棘轮 | C3D8/C3D8R + CONN3D2 revolute 连接器（扭转弹簧 2000 Nmm/rad、参考角 45°） | implicit dynamic + Standard general contact；初始化步 quasi-static、响应步 moderate dissipation；4 步细化冲击段增量（2 步的 1/5） | 冲击段增量细化使 PEEQ 8%→10%，继续细化不敏感——冲击相必须小增量 |
| 陶瓷靶 | 11.5° 扇形；343980+2000 单元 | JHB / JH-2 / 标定 D-P 三案；general contact + 元素/节点侵蚀 | 三案 3/5/7 μs 穿透深度与发表结果吻合；加大扇形角可改善波传播 |
| 多圆柱压缩 | CPS3/CPS4R + R2D2 | 软硬两组材料差 3 个量级；盖与容器面重叠+contact exclusions；>100 万增量双精度 | 反力在压缩相指数上升 |

## 常见误区

- **用 contact pair 做删单元问题**：pair 不支持演化面，必须 general contact 并预先包含可能暴露的内部面或开启动态激活。
- **MSFLD/FLD 不看应变路径**：FLD 只适用于线性应变路径；碰撞仿真用 MSFLD 并设 OMEGA=0.001。
- **混凝土损伤模型不开非对称求解**：非关联塑性流导致收敛恶劣，必须 unsymmetric solver。
- **Default 小时glass 参数用于近零剪切强度材料**：水类无粘流体需显式提高 hourglass scaling factor。
- **刚体主导模型忘给时间增量**：无变形单元时稳定增量无人控制，且罚刚度随 Δt 变化会改变接触响应。
- **超长时程硬用 Explicit**：地震类 10 s 级事件增量以百万计，模型不大时 Standard 隐式动态更划算；必须 Explicit 时用双精度。
- **Explicit 超弹性不给 D1**：完全不可压在显式中不可行，给 K0/μ0 ≈ 100 以内的小可压缩性（无约束橡胶可更软）。

## 要点速记

1. 冲击穿甲问题三件套：损伤起始准则 + 损伤演化 + 元素删除/侵蚀接触，缺一不可。
2. 多体接触一律 general contact all-inclusive；棱-棱接触另开 feature angle criterion。
3. 隐式动态做撞击时，初始化步用 quasi-static、撞击相拆步细化时间增量。
4. 率相关材料禁止提速模拟；用质量缩放或接受真实速率成本。
5. 陶瓷类脆性材料优先内置 ABQ_JHB/ABQ_JH2，需要定制时按塑性功等效原则标定 Drucker-Prager 等价模型。
6. 能量诊断看 ALLKE/ALLPD 分阶段（冲击前-冲击-回弹），反力曲线先 Butterworth 滤波再与实验比。
7. 水/近不可压流体用线性 EOS + 罚体积模量 + 等效剪切粘度三参数套路。

## 关联

- **ch005**：crimp 成形与成形章工艺互补；质量缩放理论见厚板轧制。
- **ch006**：损伤准则理论基础与准静态断裂例题。
- **ch009**：模态法动态（响应谱、稳态动态）是长时程线弹性动态的低成本替代。
- **ch010**：CEL/共仿真做流固耦合冲击（水瓶跌落、踏板车）。
- **ch023**：水下爆炸（UNDEX/CONWEP）同属冲击波-结构相互作用。
- **外部概念**：Johnson-Cook 本构、JWL/Mie-Grüneisen EOS、Westergaard 附加质量、Barlat 屈服轨迹、Hooputra 失效模型。
