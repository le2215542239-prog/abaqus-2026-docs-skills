# Chapter 002: Static Stress/Displacement Analyses / Static and quasi-static stress analyses（1/2）

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：bolted pipe flange（轴对称螺栓管法兰）、elbow collapse（薄壁弯管坍塌）、elastic pipeline 参数研究、elastomeric foam 半球压头压入、concrete slab 坍塌、jointed rock slope、notched beam 循环加载、单轴 ratchetting、airspring 静水流体单元、pipe joint 壳-实体子模型/耦合、stress-free element reactivation、viscoelastic bushing、ALE 厚板压入、复合材料板损伤失效、boot seal、air duct kiss seal 压力渗透、jounce bumper 自接触、rubber gasket 自接触、堆叠钣金子模型、threaded connection、cylinder head 直接循环分析、油井出砂侵蚀、压力容器封头子模型、游艇船体复合材料 layup、接触能量计算

## 核心要点

本章是静力/准静态应力分析例题的上半部分，覆盖五大类问题：① 管件与连接（法兰、弯管、螺纹连接）；② 橡胶/泡沫大变形接触（密封件、缓冲块、压入）；③ 材料非线性（混凝土开裂、循环塑性、粘弹性、复合材料损伤）；④ 岩土与施工（边坡、隧道、出砂）；⑤ 建模技术（子模型、壳-实体耦合、自适应网格、直接循环、接触能量诊断）。当需要找"同类静力问题怎么建模、用什么单元和 keyword"时查本章。

## 关键概念

- **Gasket elements（GKAX6/GK3D18）**：专用垫片单元，用 pressure/closure 关系（有效法向刚度 = E/厚度）代替连续体建模，配 membrane 行为参数。
- **ELBOW31/ELBOW32/ELBOW31B**：弯管单元，用 Fourier 模态描述截面 ovalization；ELBOW31B 忽略轴向应变梯度（等效忽略直管-弯管相互作用）。柔性大的弯管 6 模态仍偏刚。
- **small-sliding contact**：双变形体三维接触且相对滑动小时必须用小滑动接触对公式。
- **automatic "shrink" fit**：首个分析步内自动把初始过盈线性缩放到零；限第一步、不能用于自接触。
- **pressure penetration load**：表面型压力渗透载荷，从暴露节点起向接触面内渗透，直到接触压力超过临界值截断；用于密封性能评估。
- **kinematic/distributing coupling**：运动耦合把壳端节点约束到单个刚板节点；distributing coupling 允许截面自由 ovalize（不约束端部变形）。
- **shell-to-solid submodeling / coupling**：子模型先做壳全局模型再驱动实体子模型（支持 driven 变量 scale factor）；耦合在一次分析内混合壳区与实体区。
- **direct cyclic analysis**：直接循环分析，用 Fourier 级数直接求循环稳态响应，免去逐步重复加载；可自动判断 elastic/plastic shakedown 或 ratcheting。
- **tension stiffening**：混凝土开裂模型的裂纹后强度线性衰减参数（如应变 10⁻³ 处强度归零），主导受弯板响应。
- **CTRQ / CMS2**：轴对称接触对可传递的最大扭矩输出变量（CTRQ 需乘摩擦系数估算实际扭矩；CMS2 为 CGAX 模型摩擦应力产生的真实扭矩）。
- **VOLC**：自适应网格域侵蚀体积变化历史输出，乘 (1−孔隙率) 得实际出砂体积。

## 命令与 API

- 轴对称螺栓连接：螺栓用平面应力单元 CPS8R（不承担环向应力），8 个螺栓的截面积通过 solid section 厚度属性（厚度×8）折算进二维模型；螺栓孔区用正交各向异性弱化模量（弹性模量折减系数 = 节圆净面积/环面积，本例 0.754），环向模量取极小值（~10⁻⁶ 倍）。
- 混凝土板：`Abaqus/Standard` 用 modified Riks 法（弧长法）跟踪开裂后的不稳定响应；`Abaqus/Explicit` 用极慢速度加载 + mass scaling（密度×100 → 稳定时间增量×10）获得准静态解。
- 循环塑性：非线性 isotropic/kinematic hardening 模型，参数 C、γ（背应力演化）、Q∞、b（屈服面尺寸指数律）；多背应力（本例 2 个）显著改善单调过渡区与大应变段拟合，再增加收益递减。
- 直接循环：`*DIRECT CYCLIC`，固定时间增量 0.25、循环周期 30（每迭代 120 增量）、Fourier 项数 40、最大迭代 100；Fourier 项减到 20 或增大增量可省 3 倍机时而结果形状基本不变。
- 压力渗透：定义暴露节点、压力幅值与临界接触压力（默认 0 = 次节点脱开即渗透）。
- 出砂侵蚀：表面划入 adaptive mesh domain，用 velocity adaptive mesh constraint + 用户子程序 `UMESHMOTION` 施加侵蚀速度（依赖 PEEQ、FLVEL、VOIDR；用 `GETVRMAVGATNODE` 取节点平均材料点值）；过度畸变时 rezoning（`PartFromOdb` + `Part2DGeomFrom2DMesh` 提取变形轮廓重划网格）+ mesh-to-mesh solution mapping，续算前加 geostatic 步重建平衡。
- 例题输入文件用 `abaqus fetch job=<问题名>` 获取（见 ch001）。

## 代码示例

```python
# 从 ODB 提取变形后的二维轮廓并重划网格（出砂例题 rezoning 流程）
odb = openOdb('erosion_job.odb')
part = mdb.PartFromOdb(name='eroded', odb=odb,
                       instance='ROCK-1', shape=DEFORMED)
geom = mdb.Part2DGeomFrom2DMesh(name='erodedGeom', part=part,
                                featureAngle=30.0)
# 随后：重建载荷/边界/集合 → 重划网格 → 建 consolidation 步 → 写 .inp
```

- **说明**：演示 Abaqus/CAE 脚本把变形后网格转成几何以便 rezoning；`PartFromOdb` 的 `shape` 可取 UNDEFORMED/DEFORMED。静态子模型还可用边界条件 scale factor（本例 2.0）放大驱动位移而不重跑全局模型。

## 参考表

| 例题 | 单元/模型 | 关键设置 | 结果要点 |
| --- | --- | --- | --- |
| 螺栓管法兰 | CAX8R / C3D20R / GKAX6 / GK3D18 / 子结构 | 小滑动接触；子结构三级反射建模 22.5°→90°；~75 万未知量降至 ~8 万 | 轴对称需正确折算螺栓面积与孔区弱化模量 |
| 薄壁弯管坍塌 | S8R5（S9R5/STRI65/S8R 变体）、ELBOW31/32、C3D27R 子模型 | 7 个壁厚积分点；压力先加后保持、弯矩 follower force | 壳模型高估实验坍塌弯矩 ~15%（材料曲线偏强）；ELBOW31B 忽略相互作用偏保守 |
| McNeice 混凝土板 | 8 节点壳（Std）、S4R 6/12/24 网格（Exp） | tension stiffening 5e-4/1e-3/2e-3；Riks；mass scaling ×100 | 1e-3 的 tension stiffening 与实验吻合最好；Explicit 网格中/细结果接近 |
| 泡沫半球压入 | CAX4R、RAX2 刚面 | hyperfoam N=2 + Prony 级数粘弹性；Explicit mass scaling ×10 | 弹性可逆、粘弹有滞回；DSA 与 OFD 有限差分吻合 |
| 循环缺口梁 | CPE8R | 组合硬化；max increment 0.125 跟踪幅值曲线 | 复现 Bauschinger 效应、平均应力松弛、ratcheting；Neuber/Glinka 塑性修正与全弹塑性吻合（Neuber 偏保守） |
| 316 钢 ratchetting | CAX4R/CAX3 | 单/双背应力对比 | 双背应力显著更好，三个以上无实质改进 |
| airspring | S4R（3D 半模）/ SAX1（轴对称）/ MAX1、MGAX1 | surface-based fluid cavity，参考节点 50000 单自由度表压力 | 刚性盘边界 3D 用 surface elements、2D 无面单元改用结构单元 |
| 管-板接头 | S4R + C3D20R（耦合/子模型）、C3D10M（Exp） | distributing coupling 加载；子模型 center zone = 10% 壳厚 | 耦合解与全实体参考解几乎一致（Mises 59.8/59.9 MPa）；子模型偏柔的全局壳模型使应力偏高 |
| 隧道衬砌 | CPE4 + CINPE4 无限元；衬砌 CPE4I 或梁 | 开挖载荷 40% 释放后激活衬砌（stress-free reactivation） | 开挖面推进三维效应用多步渐进释放模拟 |
| 粘弹衬套 | CPE4R | Mooney-Rivlin N=1 + Prony（2 项）；static 步纯弹性，VISCO 步才激活粘性 | 预载/扭矩瞬时施加后长时保持达稳态；蠕变精度容差 5e-4 |
| boot seal | 混合 brick（C3D8H 类）+ 解析刚面 | 三步：shrink fit→20° 转角→整周转动；自接触 | 用 UMAT 写 neo-Hookean 与内置模型结果一致（教学） |
| kiss seal 压力渗透 | CAX4H/C3D8H，Ogden N=4 | PPRES 面暴露节点 597，临界接触压力默认 0 | 气压 ~51.7 kPa 起渗透加速，82.7 kPa（约 80% 大气压）完全穿透 |
| jounce bumper | CAX3 / CAX4R | Standard shrink fit；Explicit 三种过盈处理（shrink/径向推入/import） | CAX4R 显式解捕捉到局部屈曲，CAX3 偏刚捕捉不到 |
| 螺纹连接 | CAX4 / CGAX4（带扭转自由度） | shrink fit（μ=0）→改 μ=0.1→压力渗透 0.689 MPa→轴向位移→扭转 | CTRQ×0.1=1.22e5 lb-in 与 CMS2=1.18e5 lb-in 差 3.7%；CPRESS/COPEN 检查密封 |
| 缸盖直接循环 | C3D8/C3D6（~8 万 DOF） | two-layer viscoplasticity；热分析 .fil 读循环温度 | 第 75 迭代首现 plastic ratcheting；机时约为经典瞬态（20 步）的 70% |
| 油井出砂 | C3D8P/M3D4（3D）、CPE4P（平面） | geostatic→单元移除（开挖）→steady-state soils→consolidation 4 天/32 h | 井筒-射孔交界处侵蚀最大；VOLC×(1−n) 得出砂量 |
| 封头子模型 | C3D20R/C3D10M/C3D8R | 对比 node-based vs surface-based submodeling | 载荷控制区+几何差异大时 surface-based 明显更准；去特征（defeaturing）区域内任何子模型都不可信 |
| 接触能量 | — | ALLWK+ALLCCDW 常代表真实外功 | ALLCCEN 大→加大接触罚刚度；ALLCCET 大→减小滑移容差；ETOTAL 仅近似恒定（ALLIE 用修正梯形积分） |

## 常见误区

- **轴对称模型直接画螺栓**：轴对称中螺栓必须用平面应力单元并按数量折算面积，孔区材料要折减模量；直接当连续环会严重错误。
- **用 ELBOW31B 评估柔性弯管坍塌**：忽略直管-弯管相互作用在本例偏保守，但"偏保守不能视为理所当然"；柔性大时 4–6 个 Fourier 模态都不够。
- **static 步里指望粘弹性**：`Static` 步不激活粘性（纯弹性），必须用 quasi-static（VISCO）、直接积分隐式动态或完全耦合热-应力步。
- **shrink fit 用于自接触或后续步**：自动 shrink fit 仅第一步可用且不支持自接触。
- **过度去特征后做子模型**：源模型中不存在的区域（如 standpipe）在子模型中无法获得可信应力；边界吻合是必要非充分条件。
- **质量缩放后不验证**：mass scaling 需与未缩放结果对比确认载荷-位移曲线不受影响后再批量使用。

## 要点速记

1. 螺栓/螺纹类轴对称问题：螺栓面积折算 + 孔区模量折减 + 小滑动接触，三件套缺一不可。
2. 密封性能评估用 pressure penetration，并输出 CPRESS/COPEN 判断泄漏路径。
3. 混凝土受弯构件的响应由 tension stiffening 主导，先标定该参数再谈网格收敛。
4. 循环载荷直接上 direct cyclic 分析，配合 .msg 文件里的位移/残差系数自动判断 ratcheting。
5. 子模型优先 surface-based（应力驱动），尤其当子模型与源模型差一个刚体平移或几何被大量去特征时。
6. 接触能量诊断看 ALLWK+ALLCCDW 的组合平衡，ALLCCEN/ALLCCET 异常时调罚刚度或滑移容差。
7. 一切例题先 `abaqus fetch` 拿官方 .inp 再改造。

## 关联

- **ch003**：本章续篇（梁在套筒中弯曲、O 形圈流体压力渗透）。
- **ch004**：屈曲/坍塌类问题（Riks、缺陷敏感圆柱壳）与本章混凝土板 Riks 用法互补。
- **ch006**：复合材料失效准则（本章损伤板例题）在断裂与损伤章有更系统的 debonding 例题。
- **ch027**：本章泡沫压入例题中的 DSA 在设计灵敏度章展开。
- **外部概念**：ASME Section VIII Div 2 多孔板等效模量、NAFEMS 基准、Chang-Lessard 层合板失效准则。
