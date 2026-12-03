# Chapter 029: Special-Purpose Material Modeling Techniques / Property Table Type Reference

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：ABQ_Cure_ReactionKinetics_MaxConversion；ABQ_Cure_ReactionKinetics_Tabular；ABQ_Cure_ShrinkageCoeff_Aniso；ABQ_Cure_ShrinkageCoeff_Iso；ABQ_Cure_ShrinkageCoeff_Ortho；ABQ_Cure_ShrinkageCoeff_Vol；ABQ_PHASE_TRANS_Diffusional_JMA_Coefficients；ABQ_PHASE_TRANS_Diffusional_ParentEquiFrac；ABQ_PHASE_TRANS_Diffusional_TTT_Diagram；ABQ_PHASE_TRANS_GrainSize_Coefficients；ABQ_PHASE_TRANS_Martensitic_KM_Coefficients；ABQ_PHASE_TRANS_Martensitic_ParentRetainedFrac；ABQ_PHASE_TRANS_Martensitic_TTT_Diagram；ABQ_PHASE_TRANS_SolidificationMap_Diagram

## 核心要点
本章是固化与冶金相变特殊用途模型的全部 **`*PROPERTY TABLE TYPE`** 速查：属性表承载随自变量（温度、转化率、LogR 等）变化的数据行。与 ch028 的参数表配套使用；仅 Abaqus/Standard。

## 关键概念
- **属性表（property table）**：`PROPERTIES=n` 个属性列 + 可选 `INDEPENDENT VARIABLES` 自变量列；每行一组数据。
- **相变表命名约定**：与具体相变绑定的属性表标签为 `ABQ_PHASE_TRANS_Trans_<NameOfTransformation>_<Suffix>`（NameOfTransformation 在 `ABQ_PHASE_TRANS_Transformations` 中定义）。

## 命令与 API

### Cure 模型属性表
```
*PROPERTY TABLE TYPE, NAME="ABQ_Cure_ReactionKinetics_MaxConversion", PROPERTIES=1
  "Maximum Conversion"                     ! 最大固化度（可为温度函数）

*PROPERTY TABLE TYPE, NAME="ABQ_Cure_ReactionKinetics_Tabular", PROPERTIES=1,
                      INDEPENDENT VARIABLES=1
  "Conversion Rate"                        ! 属性：转化率 α̇
  "Conversion"                             ! 自变量：固化度 α

*PROPERTY TABLE TYPE, NAME="ABQ_Cure_ShrinkageCoeff_Vol",    PROPERTIES=1  ! 体积收缩系数
*PROPERTY TABLE TYPE, NAME="ABQ_Cure_ShrinkageCoeff_Iso",    PROPERTIES=1  ! 各向同性收缩系数
*PROPERTY TABLE TYPE, NAME="ABQ_Cure_ShrinkageCoeff_Ortho",  PROPERTIES=3  ! 正交（主方向 3 个）
*PROPERTY TABLE TYPE, NAME="ABQ_Cure_ShrinkageCoeff_Aniso",  PROPERTIES=6  ! 各向异性（6 分量）
```
收缩系数四选一，与固化收缩应变率形式对应；ortho/aniso 须局部取向。

### 相变框架属性表
| 表类型 | PROPERTIES / 自变量 | 用途与约束 |
|---|---|---|
| `ABQ_PHASE_TRANS_Diffusional_TTT_Diagram` | "Start Time"、"End Time" | 扩散型 TTT 图起始/完成曲线；Input Option=TTT 时必须；标签 `..._Trans_<名>_TTT_Diagram` |
| `ABQ_PHASE_TRANS_Martensitic_TTT_Diagram` | "Start Temperature"、"End Temperature" | 马氏体 TTT 图（水平线，温度为坐标）；同上命名；注意：提取文本中该页的表类型定义行误写为 Diffusional_TTT_Diagram 名称，实为 Martensitic 页，引用时以页面标题为准 |
| `ABQ_PHASE_TRANS_Diffusional_JMA_Coefficients` | JMA Coefficient k、JMA Coefficient n | Input Option=JMA 时给 JMA 速率常数与 Avrami 指数；标签 `..._JMA_Coefficients` |
| `ABQ_PHASE_TRANS_Diffusional_ParentEquiFrac` | "Parent Equilibrium Proportion" | 扩散型母相平衡比例；标签 `..._ParentEquiFrac` |
| `ABQ_PHASE_TRANS_Martensitic_KM_Coefficients` | KM Coefficient α | Input Option=KM 时给 Koistinen-Marburger 系数；标签 `..._KM_Coefficients` |
| `ABQ_PHASE_TRANS_Martensitic_ParentRetainedFrac` | 属性 "Retained Proportion"；自变量 "Starting Proportion" | 马氏体母相保留比例（随转变起始体积分数变化）；标签 `..._ParentRetainedFrac` |
| `ABQ_PHASE_TRANS_GrainSize_Coefficients` | 三个 Grain-Growth Coefficient | 抛物线晶粒生长律系数 |
| `ABQ_PHASE_TRANS_SolidificationMap_Diagram` | 属性 "LogG"；自变量 "LogR" | 凝固图边界线；必须给两张表，标签分别为 `ABQ_PHASE_TRANS_SolidificationMap_Diagram_Equiaxied` 与 `..._Columnar` |

## 常见误区
- **TTT 图扩散/马氏体混淆**：扩散型曲线的属性列是 Start/End **Time**（时间-温度图），马氏体是 Start/End **Temperature**（温度水平线）。
- **凝固图只给一张表**：等轴与柱状两条边界线必须各一张、用规定标签。
- **动力学输入不匹配**：Transformations 表中 Input Option 选 TTT/JMA/KM 后，对应系数/图表缺失即输入不完整。
- **固化收缩表多给**：四种收缩形式按材料方向性选一，正交/各向异性忘记定义局部取向会出错。

## 要点速记
1. 标量常数查 ch028 参数表，曲线/表数据查本章属性表。
2. 每个相变的动力学细节表标签必须含相变名。
3. 最大转化率用 `ABQ_Cure_ReactionKinetics_MaxConversion`（默认 1 时可以不定义）。
4. 表格动力学用 `ABQ_Cure_ReactionKinetics_Tabular`：α̇ 对 α 一行一行给。
5. 凝固图 + `SolidificationMap_Constants`（ch028）共同决定晶粒形貌。

## 关联
- **ch028**：参数表类型（配对查阅）。
- **ch027**：两套框架的概念、SDV 与启用方式。
- **ch022**：推荐的新版固化建模路径（不依赖这些表类型）。
