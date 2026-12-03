# Chapter 016: Progressive Damage and Failure / Damage and Failure for Fiber-Reinforced Composites Using Multiscale Modeling

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Damage and Failure for Fiber-Reinforced Composites Using Multiscale Modeling；Damage Initiation for Fiber-Reinforced Composites Using Multiscale Modeling；Damage Evolution for Fiber-Reinforced Composites Using Multiscale Modeling

## 核心要点
本章介绍基于多尺度（Mean-Field Homogenization, MFH）的纤维增强复合材料损伤与失效模型：在组分（纤维/基体）层面定义损伤起始与演化，通过均匀化得到宏观复合材料响应。仅 Abaqus/Standard 支持。当需要在组分层面捕捉失效机理、或在材料制造前预测复合材料性能时查阅本章。

## 关键概念
- **多尺度方法（Multiscale Approach）**：基于 Mayes (2001) 与 Shultz (2013) 的多连续介质（multicontinuum）理论；相比宏观复合材料级模型，可考虑组分材料行为与微观结构，优势是：制造前即可按体积分数预测性能、在更基础的组分尺度捕捉损伤、组分本构与失效准则更简单、演化律更简单。
- **单向复合材料（Unidirectional composite）**：弹性-脆性行为，损伤起始前无显著塑性变形，通常忽略塑性；必须在用户自定义局部坐标系中定义材料，局部 1 方向沿纤维方向；组分须为各向同性或横观各向同性弹性（可选同类型热膨胀）。
- **编织复合材料（Woven composite）**：由正交织线（经/纬）与基体组成；织线视为椭圆截面连续圆柱夹杂的单向复合材料；须用多级（multilevel）多尺度模型；织线方向对齐局部 1、2 方向。
- **Hashin 二次失效准则**：组分级准则由 Hashin 一般形式去掉线性项（由多尺度建模计入）并忽略正应力交互项得到；基于横观各向同性应力不变量。
- **有效应力（effective stress）**：用于判定准则，σ̂ = σ/(1−d)，d 为该组分的损伤变量。
- **特征长度（characteristic length）L\***：引入以缓解软化网格依赖性，将本构表达为应力-位移关系；一阶单元取跨单元线典型长度，二阶单元取其一半；膜/壳取参考面面积平方根。

## 命令与 API

### 材料定义（input file）
```
*MATERIAL, NAME=MatMatrix          ! 基体材料
*MATERIAL, NAME=MatFiber           ! 纤维材料
*MATERIAL, NAME=COMPOSITE
*MEAN FIELD HOMOGENIZATION, FORMULATION=MT
*CONSTITUENT, TYPE=MATRIX, MATERIAL=MatMatrix, NAME=MATRIX_MAT1
*CONSTITUENT, TYPE=INCLUSION, MATERIAL=MatFiber, NAME=FIBER_MAT2,
             SHAPE=CYLINDER, DIRECTION=FIXED
, , 1.0, 0.0, 0.0                  ! 方向数据行：纤维方向
```
编织复合材料：先定义 `Yarn`（矩阵+纤维的 MT 均匀化材料），再在 COMPOSITE 中以 `SHAPE=ELLIPTIC CYLINDER` 两个 `*CONSTITUENT, TYPE=INCLUSION, MATERIAL=Yarn` 分别沿 (1,0,0) 与 (0,1,0) 方向。

### 损伤起始准则（组分级）
| 准则 | 适用组分 | 说明 |
|---|---|---|
| `HSNFIBER` | 纤维 | 纤维拉伸断裂/压缩屈曲（kinking）；设横向失效由基体主导，相应系数取零 |
| `HSNMATRIX` | 基体 | 基体拉伸/压缩开裂或压溃；设纵向失效由纤维主导 |
| `TSINVMATRIX` | 编织复合材料基体 | Shultz (2013) 主应力型准则，基于纤维法向平面内最大/最小主应力 |

准则系数可由单向复合材料实测强度反推：纯拉/压得纤维方向系数（由纤维拉、压破坏应力确定）；纯面内剪切得剪切系数（含剪切贡献系数 α，该符号在提取文本中部分缺失）；横向剪切、横向拉压对应基体系数。也可不直接给系数，改为在多尺度材料定义中给复合材料许用应力（allowable stress），Abaqus/Standard 由均匀化体积平均应力自动反算系数——此时忽略组分层面给定的失效系数。编织复合材料还须给出束内基体初始失效时的复合材料强度。

### 损伤演化
- 起始后组分刚度按损伤矩阵 Cd 退化；拉、压两种模式分别定义损伤变量。
- 每个失效模式必须给定失效耗散能 G（对应应力-位移曲线三角形面积）；等效位移/应力按模式定义（HSNFIBER 拉/压；HSNMATRIX 或 TSINVMATRIX 拉/压用纤维法向平面主应力/应变）。
- 部分损伤状态卸载沿等效应力-等效位移图原点方向的线性路径；再加载沿同一路径返回。
- 可直接给定损伤后残余刚度缩放因子，与损伤变量一一对应。
- 支持粘性正则化（viscous regularization）。

### 输出变量
| 标识 | 含义 |
|---|---|
| `DMICRT` | 全部损伤起始准则分量 |
| `HSNFTCRT` / `HSNFCCRT` | HSNFIBER 准则下纤维拉/压准则经历最大值 |
| `HSNMTCRT` / `HSNMCCRT` | HSNMATRIX 准则下基体拉/压准则最大值 |
| `TSINVMTCRT` / `TSINVMCCRT` | TSINVMATRIX 准则下基体拉/压准则最大值 |

取值 <1.0 未满足准则；≥1.0 已满足。定义了演化模型时最大值不超过 1.0；未定义时可超过 1.0（表示超出程度）。

## 参考表
| 项目 | 单向复合材料 | 编织复合材料 |
|---|---|---|
| 夹杂形状 | SHAPE=CYLINDER | SHAPE=ELLIPTIC CYLINDER（两级 MFH） |
| 组分弹性 | 各向同性或横观各向同性 | 同左 |
| 热膨胀 | 可（同类型） | 有渐进损伤时 Abaqus/Standard 不支持 |
| 单元 | 任何含位移自由度的单元 | 同左 |

## 常见误区
- **在编织复合材料渐进损伤中定义热膨胀**：Abaqus/Standard 不支持，会出错。
- **忽略坐标系对齐**：局部 1 方向必须沿纤维方向，否则准则方向性完全错误。
- **重复给定系数与许用应力**：复合材料级许用应力会覆盖组分级失效系数，二者只取其一。
- **只给起始准则不给演化律**：刚度不会退化，损伤变量可超过 1.0，模型不产生软化。

## 要点速记
1. 用 `*MEAN FIELD HOMOGENIZATION, FORMULATION=MT` 加 `*CONSTITUENT` 定义组分，纤维方向用 `DIRECTION=FIXED` 数据行给出。
2. 纤维用 HSNFIBER，基体用 HSNMATRIX；编织基体改用 TSINVMATRIX。
3. 准则系数优先由单向板拉/压/剪实测强度反算，或直接给复合材料许用应力让程序反算。
4. 每个失效模式必须给失效耗散能 G，借助特征长度 L\* 缓解网格依赖。
5. 用 HSNFTCRT 等输出变量监控准则逼近程度（≥1.0 即起始）。
6. 该模型仅限 Abaqus/Standard 且组分限各向同性/横观各向同性弹性。

## 关联
- **ch015**：宏观复合材料级损伤模型（Hashin 等），本章为其多尺度组分级对应版本。
- **ch020**：Mean-Field Homogenization 多尺度材料定义本身的完整语法。
- **ch017**：各向异性材料广义应力/应变损伤准则，可作替代框架。
