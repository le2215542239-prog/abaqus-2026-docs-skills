# Chapter 002: Spatial Modeling / Node Definition

> 来源：Abaqus Introduction & Spatial Modeling Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Node Definition、Parametric Shape Variation、Nodal Thicknesses、Normal Definitions at Nodes、Transformed Coordinate Systems、Adjusting Nodal Coordinates

## 核心要点
手工 inp 中的节点体系：节点编号、局部坐标系、`*NSET`、节点生成（NGEN/NCOPY/NFILL/映射）、参数化形状变化、节点厚度、节点法向、`*TRANSFORM` 与节点位置调整。手写或改写网格输入时查本章。

## 关键概念
- **节点编号**：正整数，上限 999999999，可不连续；重复定义以最后为准；多余节点分析前自动清除。assembly 模型中节点号在 part/instance/assembly 内唯一，不同 part 间可重复。
- **nodal coordinate system**（`*SYSTEM`）：只影响节点坐标输入（输入后立即变换到全局），不影响应力/应变/截面力输出（那些用 `*ORIENTATION`）；part 内定义只在该 part 内生效；空定义恢复全局输入。
- **sorted vs unsorted node set**：默认排序去重；unsorted 保持给定顺序与重复，用于成对匹配特性（MPC 两集合逐节点配对、node copy/fill、线性约束方程、子结构保留自由度）。只有直接定义或拷贝 unsorted 集才能得到 unsorted 集。
- **`*TRANSFORM`**：把节点处的集中力/力矩与位移/转动边界条件的输入方向换到局部系（rectangular/cylindrical/spherical）；方向在空间中固定，大位移分析也不随节点转动。
- **节点法向**：`*NODE` 数据行第 5–7 位可为所有连到该节点的单元定义一个法向；user-specified normal（`*NORMAL`）按单元定义、优先级更高；gasket 厚度方向、contact 主面平滑、contour integral 都依赖它。
- **参数化形状变化**：坐标 = 基本形状 + Σ（shape variation × shape parameter 值），在全局直角系计算；可由辅助分析（static 的位移、eigenvalue 的模态）结果文件读取。

## 命令与 API
```text
*NODE [, NSET=名] [, SYSTEM=R|C|S]          # 节点定义；可附局部坐标系输入
*NSET, NSET=名 [, UNSORTED]                 # 直接列节点/嵌套集合
*NSET, NSET=名, GENERATE                    # 首节点,末节点,增量i（(n2-n1)/i 须整除）
*NSET, NSET=名, ELSET=单元集 | SURFACE=面   # 从单元集/表面生成（仅 sorted）
*NGEN [, NSET=名]                           # 两已知端点间直线/圆弧/抛物线插点
*NCOPY, CHANGE NUMBER=n [, OLD SET=, NEW SET=, SHIFT/REFLECT/POLE]
*NFILL [, NSET=名] [BIAS=b | ,QUARTER]      # 两集合间填充；b<1 偏向首集合
*NMAP                                        # 坐标系映射（scale/shift/rotate/cylindrical/
                                             #  spherical/toroidal/blended quadratic）
*TRANSFORM, NSET=名, TYPE=R|C|S             # 两点（R：方向+平面点；C/S：轴两点）
*NORMAL, TYPE=ELEMENT                        # 按单元指定节点法向（全局分量）
*NODAL THICKNESS [, GENERATE]                # 节点厚度；GENERATE 两界间线性插值
*PARAMETER SHAPE VARIATION, PARAMETER=名     # 形状变化（可多次定义同一参数）
（节点坐标调整 adjust 的 keyword 行在提取文本中缺失；支持 normal（默认，沿法向）
 与 directed（沿 orientation 局部 Z 向）两种投影；找不到投影时坐标不变）
```

## 代码示例
```text
** 节点与法向：数据行 5-7 位定义法向，再用 *NORMAL 对单元 2 的节点 7 覆盖
*NODE
1, 0., 0., 0.
7, 1., 0., 0., 0., 0., 1.
*NORMAL, TYPE=ELEMENT
2, 7, 0., 1., 0.
** unsorted 集用于 MPC 逐节点配对
*NSET, NSET=slave, UNSORTED
101, 205, 133, 189
** 柱坐标下输入节点，再映射回全局
*NGEN, NSET=rim, SYSTEM=C
1101, 1105, 1
** 填充并向一侧偏置（BIAS 须为正；b>1 偏向第二集合）
*NFILL, BIAS=1.5
INSIDE, OUTSIDE, 5, 100
** 断裂力学 1/4 点间距（Standard，二阶等参元，√r 应变奇异性）
*NFILL, QUARTER
TIP, OUTER, 4, 10
```
- **说明**：覆盖法向定义、unsorted 集、NGEN 局部系输入、NFILL 偏置与 QUARTER 典型用法；圆弧 NGEN 需额外给圆心（节点号优先于坐标），180°–360° 弧还须给盘面法向。

## 参考表
节点生成方法对比：

| 方法 | 输入 | 说明 |
| --- | --- | --- |
| NGEN 直线 | 两端节点号 + 增量 | 直线均布 |
| NGEN 圆弧 | + 圆心（节点号/坐标） | 端点径向修正；>180° 需法向 |
| NGEN 抛物线 | + 弧中点 | 同上 |
| NCOPY SHIFT | 平移向量 + 旋转轴 ab + 角度 | 平移先执行一次；旋转可重复 m 次 |
| NCOPY REFLECT | 线/面/点 | 镜像 |
| NCOPY POLE | 极点节点 | 极射投影，用于无限元远场 |
| NFILL | 两边界集 + 线数 + 编号增量 | 直线连接对应节点；多余节点忽略；未赋坐标节点视为原点 |
| NFILL BIAS | 比率 b | 间距按等比：L, bL, b²L…（Standard 可每两间隔偏置以配二阶单元） |
| NMAP | 各映射类型的定位点 | 不能用于 part-instance assembly 模型；可连续多次映射；角度用度 |

## 常见误区
- **用 *SYSTEM 期待影响结果输出**：它只管节点坐标输入；输出方向用 `*ORIENTATION` 或 `*TRANSFORM`（后者只管集中载荷与边界条件输入）。
- **依赖集合更新联动**：由其他节点集构造的节点集，之后源集更新不会反映；节点加入集合后不能移除。
- **在 SPRING1/SPRING2 节点上定义 transform**：这些单元每节点只有一个活动自由度，变换与其自由度不一致，不应定义。
- **圆柱/球变换轴上节点**：位于 a–b 轴线上的节点不能定义圆柱或球变换。
- **同一节点多重 transform**：part 级与 assembly 级各一个也不允许。
- **用 *ADJUST 修接触初始过盈**：调整不考虑壳厚/偏置，也不尊重刚体等约束关系，官方明确不建议；它面向 fastener 参考节点投影。
- **shape variation 名字靠大小写区分**：关联形状参数名在忽略大小写时也须唯一；同一节点多处定义以最后为准；未定义的节点被忽略；DSA 时若把基本形状作为设计对象，所有形状参数须置零。
- **blended quadratic 用裂尖 1/4 点单元控制**：映射会畸变，控制块应"形状良好"（midedge 接近中点）；且仅三维、仅 Standard、不检查节点是否在块内。

## 要点速记
1. 网格加密优先用 NGEN/NCOPY/NFILL 系列而不是手列坐标。
2. 成对匹配（MPC、copy、fill）前想清楚要不要 UNSORTED。
3. 厚度间断处在界面上用重复节点+MPC，而非试图给单节点两个厚度；连续变厚度时每个相关节点都必须有 nodal thickness（composite 壳层厚按相对比例缩放）。
4. 壳/膜/刚体连续变厚度：Explicit 刚体需在 *RIGID BODY 声明；Standard 刚体不支持。
5. contour integral 模型（尤其四面体）显式给表面法向以提高精度。
6. 局部方向边界/载荷用 `*TRANSFORM`；材料方向用 `*ORIENTATION`。
7. 形状优化用 shape variation + 辅助分析模态，配合 `_computeShapeVariations()` 脚本接口。

## 关联
- **ch001**：输入语法、参数化输入、label 规则。
- **ch003**：单元定义（节点连接）、`*ORIENTATION`。
- **ch004**：表面定义（NSET from SURFACE、adjust 的目标面）。
- **外部概念**：Abaqus/Design DSA、无限元远场、fracture mechanics quarter-point 技术。
