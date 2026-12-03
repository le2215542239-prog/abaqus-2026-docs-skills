# Chapter 011: Structural Elements / Shell Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Shell Elements、Choosing a Shell Element、Defining the Initial Geometry of Conventional Shell Elements、Shell Section Behavior、Using a Shell Section Integrated during the Analysis、Using a General Shell Section、Three-Dimensional Conventional Shell Element Library、Continuum Shell Element Library、Axisymmetric Shell Element Library、Axisymmetric Shell Elements with Nonlinear, Asymmetric Deformation

## 核心要点
壳单元模拟厚度远小于其它尺寸的结构。**常规壳**离散参考面（厚度在截面属性中定义，有位移+转动 DOF）；**连续体壳**（`SC6R`/`SC8R`）离散整个三维体（厚度由节点几何定，仅位移 DOF，运动学/本构行为类似常规壳）。选型：通用壳（`S4R` 为主）→ 厚/薄专用壳 → 连续体壳 → 实体壳 `CSS8`。

## 关键概念
- **通用壳（general-purpose）**：允许横向剪切变形；厚度增大用厚壳理论、减薄趋近 discrete Kirchhoff 薄壳。`S3/S3R`、`S3RS`、`S3RT`、`S4`、`S4R`、`S4RS`、`S4RSW`、`S4RT`、`SAX1`、`SAX2`、`SAX2T`、`SC6R`、`SC8R`。
- **厚壳**（Standard）：横向剪切柔度重要且要二阶插值时用；均质壳厚度 > 特征长度 1/15 时算厚壳。`S8R`、`S8RT`（仅厚壳）。
- **薄壳**（Standard）：剪切柔度可忽略、须精确满足 Kirchhoff 约束；均质壳厚度 < 1/15（但可大于单元长度 1/15）。解析薄壳：`STRI3`（平板面元，忽略初始曲率，6 DOF）；数值薄壳：`S4R5`、`STRI65`、`S8R5`、`S9R5`、`SAXA1n`、`SAXA2n`（厚壳问题不要用，结果不准）。
- **有限应变 vs 小应变**：小应变壳（Standard：`STRI3`、`S4R5`、`STRI65`、`S8R`、`S8RT`、`S8R5`、`S9R5`；Explicit：`S3RS`、`S4RS`、`S4RSW`）允许任意大转动但仅小膜应变、忽略厚度变化。Explicit 小应变壳适合大规模屈曲但膜拉伸小的冲击问题，计算更省。
- **5 DOF vs 6 DOF**（Standard）：`S4R5`/`STRI65`/`S8R5`/`S9R5` 多数节点用 5 DOF（3 位移+2 面内转动），更经济但仅薄壳、非有限应变；面内转动与 NFORC 对应力矩不可输出。节点有转动边界/连梁或 6 DOF 壳/折线/受力矩时自动切 6 DOF。
- **厚度变化**：仅几何非线性中考虑。常规壳厚度方向应力为零（Poisson 应变）；连续体壳厚度应力可非零（"effective thickness strain"），由常数"thickness modulus"惩罚有效厚度应变（单层弹/弹塑材料=2×面内弹性剪切模量；复合层为厚度加权调和平均）。Standard 仅 section Poisson's ratio 法；Explicit 还可按材料点平面应力积分。
- **减缩积分与 hourglass**：一阶减缩壳需 hourglass 控制（查 hourglassing、必要时加密或分散集中载荷）；Standard 二阶减缩壳光滑问题推荐；大应变/高应变梯度用一阶。
- **drill 刚度**：全 6 DOF 壳在连续弯曲处法向转动无刚度，Abaqus 加小 drill 刚度防奇异（人工能量可忽略，可调缩放因子）。Explicit 中 `S3RS`/`S4RS` 可关闭 drill 约束。

## 单元选型决策
| 场景 | 推荐 |
| --- | --- |
| 绝大多数三维问题 | `S4R`（一阶减缩，有限膜应变）；精度关键/面内弯曲/防 hourglass 用 `S4`（全积分、假定应变膜响应、无 hourglass，但 Standard 中不支持 hyperelastic/hyperfoam） |
| 三角形单元 | `S3`/`S3R`（同一 3 节点三角壳，`S4R` 退化版，完全兼容；常弯曲/膜应变近似，纯弯曲或高应变梯度需细网格）；Explicit 用 `S3RS` |
| 厚壳+二阶 | `S8R`、`S8RT`（不能退化为三角） |
| 薄曲壳弯曲（Standard） | `STRI65`、`S8R5`、`S9R5`（曲壳元）；`STRI3` 平面元需密网格 |
| 双曲壳屈曲 | 用 `S9R5` 不用 `S8R5`（内部中心节点可能不在真实壳面上） |
| 断裂力学 | `S8R5`/`S9R5` 可用 quarter-point 技术（退化三角精度大降，仅限特殊应用） |
| 夹芯壳（soft core/非各向同性层） | 通用壳或堆叠连续体壳 |
| 三维本构+薄结构 | `CSS8` 实体壳 |
| 接触（双侧+厚度变化） | `SC6R`/`SC8R` 连续体壳 |
| Explicit 冲击、小膜应变大转动 | `S3RS`、`S4RS`、`S4RSW`（高效替代） |
| 需温度 DOF 的壳 | 耦合温度-位移壳 `S3T/S3RT/S4T/S4RT/S8RT`；纯传热壳 `DS*`（仅 Standard）；轴对称 `SAX2T`、`DSAX1` |

## 单元命名与库
- 三维壳命名示例：`S4R` = 4 节点四边形减缩积分大应变壳；`SC8R` = 8 节点一阶减缩连续体壳。轴对称命名示例：`DSAX1` = 轴对称传热壳一阶。
- 三维常规壳 DOF：全 6（`S4`/`S4R`/`S8R`/`STRI3` 等）或 5 为主（`S4R5`/`STRI65`/`S8R5`/`S9R5`，`S8R5` 内部 midbody 节点有 3 位移+2 转动附加变量）。
- 耦合温度壳温度 DOF：`S3T/S3RT/S4T/S4RT` 全节点 11,12,...；`S8RT` 仅角节点。穿厚温度分段二次，最多 20 个温度 DOF（11–30）。
- 轴对称壳：`SAX1`、`SAX2`、`SAX2T`（不支持 orientation）；DOF 1=u_r、2=u_z、6=r–z 面内转动；坐标 1=r≥0、2=z（θ=0 面 r→X、z→Y）；对称轴节点手动约束；点载按整环总值；子午向=r–z 面内切向，环向=r–z 面法向。
- 非对称变形轴对称壳（Standard）：`SAXA1N`（子午 2 节点线性）、`SAXA2N`（3 节点二次），N=1–4 Fourier 模态；各向异性材料定义须关于 θ=0 的 r–z 面对称。
- 连续体壳库：`SC6R`（三棱柱，SC8R 退化版）、`SC8R`（六面体）及耦合温度版本；不能配 hyperfoam 材料，也不能配直接给截面刚度的 general shell section。

## 法向规则（接触 SPOS/SNEG、压力方向、穿厚输出）
- 三维常规壳：节点顺序右手定则；轴对称常规壳（含 SAXA）：节点 1→2 方向逆时针 90°；正压力沿正法向。
- 连续体壳：底面（SC8R 角节点 1-2-3-4 / SC6R 1-2-3）→顶面方向=堆叠方向=厚度方向；面标识 S1–S6，压力 P1–P6 正向朝内；可用等参方向或 orientation 重定义厚度方向。
- 节点法向可给方向余弦（节点第 4–6 坐标）或 user-specified normal；与中面法向差 >20° 警告、>160° 反向不警告；未指定时 ≤30 单元按 20° 分组平均。粗网格可能引入假折线——光滑壳加密网格，真实折线定义 user-specified normal。法向用于温度输入与节点应力输出。
- `SAX1`/`SAX2`/`SAX2T` 不支持 orientation；其它壳可用 distribution 定义空间变化局部坐标。大变形中局部方向随平均材料转动旋转；Standard 小应变壳（`STRI3`/`STRI65`/`S4R5`/`S8R`/`S8RT`/`S8R5`/`S9R5`）方向按参考构型输出。

## 截面行为
- **横向剪切刚度**：按单轴弯曲抛物线剪应力匹配计算（假设截面方向为主弯曲方向；非对称正交层复合壳中近似性下降）；分析开始算一次（初始弹性+初始温度/场变量依赖），材料刚度后续变化被忽略。UMAT/UHYPER/VUMAT/UGENS 等无法预估时须用户给剪切模量或截面剪切刚度。一阶剪切变形理论：`SAX1/SAX2`、`S3/S3R`、`S4`、`S4R`、`S8R`、`S8RT`、`SC6R`、`SC8R`；`S4R5/S8R5/S9R5/STRI65/SAXAmn` 用剪切刚度数值强制 Kirchhoff。更高剪切分辨率靠堆叠连续体壳。
- **分析中积分截面（During analysis）**：材料可非线性；默认积分：均质 Simpson 5 点、复合每层 Simpson 3 点；也可 Gauss；复合壳逐层给厚度/积分点数/材料/方向角（层序沿正法向）；Standard 层厚可用 distribution；Explicit 壳厚度随变形可用 section Poisson's ratio 或材料点平面应力法。层多时用 Abaqus/CAE composite layup。
- **General shell section**：预处理算截面响应，分析中不更新；仅线弹性材料+热膨胀（Explicit 必须给密度；不能含塑性等非线性）；可用 `UGENS`(Standard)/`VUGENS`(Explicit) 定义力/力矩形式的非线性截面；可直接给截面刚度矩阵（6×6 对称，21 值）+热胀力/力矩；直接给等效截面特性时，体力/离心载荷须按单位面积给。

## 建模规则
- 连续体壳可直接连一阶实体单元（无运动学过渡）；连常规壳需 shell-to-solid coupling 或其它运动学约束传递弯矩/转动；力矩以顶底面节点力偶施加。
- Explicit 中薄连续体壳厚度方向应变模态会使稳定时间增量很小，可适当降低厚度方向刚度。
- `S8R5` 接触次级面时自动转 `S9R5`；`S9R5` 中心节点不要施加力矩。
- `S4`/`S4R`/`S4R5`/`S4RS`/`S8R5`/`S9R5` 可退化三角，但 `S4`（膜过硬）、`S4R`、`S4RS` 建议用 `S3R`/`S3RS` 代替；`S8R`/`S8RT` 不能退化；`DS4`/`DS8` 可退化但建议 `DS3`/`DS6`。
- 顺序耦合热-应力：传热壳与应力壳的网格、穿厚温度点数必须一致，多层壳每层积分点数也要一致。
- Section controls：Standard 可指定非默认 hourglass 参数；Explicit 可指定二阶精度、`S4R/S4RS/S4RSW` hourglass 参数、关 `S3RS/S4RS` drill 约束。

## 常见误区
- **用数值薄壳（`S8R5` 等）或 `STRI3` 解厚壳问题**：Kirchhoff 假设失效，结果不准（STRI3 永远给薄壳解）。
- **连续体壳用于厚度变化 >10% 或弯曲不占主导的响应**：layer-wise 平面应力假设失效，改用三维实体。
- **常规壳直连连续体壳不加耦合**：弯矩/转动传不过去。
- **5 DOF 壳节点直接施力矩或连折线**：会自动切 6 DOF——属正常但要知道；勿对 `S9R5` 中心节点加力矩。
- **UGENS/UMAT 类截面忘给横向剪切刚度**：默认值算不出来，必须用户定义。
- **粗网格壳依赖自动法向平均**：可能引入假折线或错误光滑化。

## 要点速记
1. 默认三维壳用 `S4R`；面内弯曲/精度/防 hourglass 换 `S4`。
2. 厚壳（t>L/15）用 `S8R`；薄壳曲壳用 `STRI65/S8R5/S9R5`；双曲屈曲用 `S9R5`。
3. 连续体壳 `SC8R` 适合双侧接触与堆叠细化横向剪切；超薄时留意 Explicit 稳定时间增量。
4. 复合壳：分析中积分截面逐层定义，横向剪切刚度默认足够，UGENS/UMAT 时须手工给。
5. 法向决定 SPOS/SNEG、压力正方向与穿厚输出；折线用 user-specified normal。
6. 顺序热-应力：两模型网格与穿厚积分点完全一致。
7. 三维本构薄结构考虑 `CSS8`；`SC6R/SC8R` 不能配 hyperfoam 或直接刚度 general section。

## 关联
- **ch003**：`CSS8` 实体壳与三维实体单元、复合实体对照。
- **ch006**：膜单元（无弯曲刚度的极限）。
- **ch002**：Section Controls（hourglass/drill/二阶精度）。
- **ch012**：shear panel 单元。
- **外部概念**：Composite layups、Shell-to-solid coupling、*SHELL SECTION、*SHELL GENERAL SECTION、Transverse shear stiffness in composite shells。
