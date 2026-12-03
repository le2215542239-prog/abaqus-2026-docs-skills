# Chapter 028: Special-Purpose Material Modeling Techniques / Parameter Table Type Reference

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：ABQ_Cure_HeatGeneration；ABQ_Cure_ReactionKinetics_Kamal；ABQ_PHASE_TRANS_Diffusional_TTT_Constants；ABQ_PHASE_TRANS_FieldVariables；ABQ_PHASE_TRANS_GrainSize_Definitions；ABQ_PHASE_TRANS_Martensitic_TTT_Constants；ABQ_PHASE_TRANS_MeltingTemperature；ABQ_PHASE_TRANS_SolidPhases；ABQ_PHASE_TRANS_SolidificationMap_Constants；ABQ_PHASE_TRANS_Transformations

## 核心要点
本章是特殊用途建模（固化 cure 与冶金相变 phase transformation）的全部 **`*PARAMETER TABLE TYPE`** 速查：逐个列出表类型名、参数个数、参数顺序与取值约束。编写或核对 `ABQ_Cure_*` / `ABQ_PHASE_TRANS_*` 输入时查阅；配对的属性表见 ch029。

## 关键概念
- **参数表（parameter table）**：固定数量、固定顺序的标量参数集合；与属性表（随自变量变化的数据行）相对。
- **唯一标签约定**：与具体相变绑定的表必须使用标签 `ABQ_PHASE_TRANS_Trans_<NameOfTransformation>_<Suffix>`，NameOfTransformation 须在 `ABQ_PHASE_TRANS_Transformations` 中定义。
- 所有表仅用于 Abaqus/Standard 特殊用途材料。

## 命令与 API

### Cure 模型参数表
```
*PARAMETER TABLE TYPE, NAME="ABQ_Cure_HeatGeneration", PARAMETERS=2
  FLOAT "Specific Heat of Reaction Q"      ! 反应比热 H_R
  FLOAT "Density"                          ! 密度 ρ

*PARAMETER TABLE TYPE, NAME="ABQ_Cure_ReactionKinetics_Kamal", PARAMETERS=5
  FLOAT "Rate Constant"        ! A（Arrhenius 速率常数）
  FLOAT "Activation Energy"    ! E
  FLOAT "Reaction Constant"    ! m
  FLOAT "Reaction Constant"    ! n
  FLOAT "Kamal Constant"       ! 允许非零初始转化率的常数
```

### 相变框架参数表
| 表类型 | 参数（顺序） | 说明/约束 |
|---|---|---|
| `ABQ_PHASE_TRANS_MeltingTemperature` | Solidus Temperature；Liquidus Temperature | RLS 状态转变的熔化温区；仅一组数据 |
| `ABQ_PHASE_TRANS_SolidPhases` | Solid Phase Name（STRING）；Initial Fraction upon Solidification | 定义固相及凝固初体积分数；可多组（每相一组） |
| `ABQ_PHASE_TRANS_Transformations` | 见下表 | 每组定义一个固相相变；可多组 |
| `ABQ_PHASE_TRANS_Diffusional_TTT_Constants` | Starting Proportion；Ending Proportion | 扩散型 TTT 图常数；仅一组；标签 `..._Trans_<名>_TTT_Constants` |
| `ABQ_PHASE_TRANS_Martensitic_TTT_Constants` | Starting Proportion；Ending Proportion | 马氏体型 TTT 图常数；同上命名 |
| `ABQ_PHASE_TRANS_FieldVariables` | Field Variable Index（INTEGER）；Data Option（STRING：`RLS`\|`RFPHASEi`\|`GRAINSIZE`\|`FGRAINCOLUMNAR`） | 把场变量号绑定到冶金状态量；可多组 |
| `ABQ_PHASE_TRANS_GrainSize_Definitions` | Initial Grain Size；Grain-Growth Temperature Condition（`INTERVAL`\|`MIN`\|`MAX`\|`NONE`）；Lower Bound（默认 −1E36）；Upper Bound（默认 1E36） | 晶粒生长定义与温度条件 |
| `ABQ_PHASE_TRANS_SolidificationMap_Constants` | Critical Solidification Rate；Constant Grain Size LogR-LogG Slope | 凝固图常数；仅一组 |

### `ABQ_PHASE_TRANS_Transformations` 每数据组参数（顺序）
1. 相变名称（用户自定义）
2. Temperature Rate Condition：`INTERVAL`（θ̇₁≤θ̇≤θ̇₂）/ `MIN`（θ̇≥θ̇₁）/ `MAX`（θ̇≤θ̇₂）/ `NONE`
3. Lower Bound（温度速率下限 θ̇₁；MAX/NONE 时留空）
4. Upper Bound（θ̇₂；MIN/NONE 时留空）
5. Temperature Condition：`INTERVAL` / `MIN` / `MAX` / `NONE`（语义同上，对温度 θ）
6. Lower Bound（θ₁；MAX/NONE 留空）
7. Upper Bound（θ₂；MIN/NONE 留空）
8. Transformation Type：`DIFFUSIONAL` / `MARTENSITIC`
9. Input Option：`TTT`（TTT 图）/ `JMA`（扩散型 JMA 系数）/ `KM`（马氏体 KM 系数）
10. Reversible Transformation：`YES`/`NO`，仅扩散型；马氏体留空
11. Parent Phases 数 np（1–3）
12. Child Phases 数 nc（1–3）
13–15. Parent Solid Phase 1–3 Name（须在 SolidPhases 表中定义；不足 3 个留空）
16–18. Child Solid Phase 1–3 Name（同上）

## 常见误区
- **标签不符命名约定**：相变相关表不用 `ABQ_PHASE_TRANS_Trans_<名>_<后缀>` 标签会无法关联。
- **条件留空规则**：MIN/MAX/NONE 与 INTERVAL 的上下界留空规则相反，填错即报输入错误。
- **父/子相名未先在 SolidPhases 定义**：引用未定义相名属非法输入。
- **Reversible 填在马氏体转变上**：该参数只对扩散型有效。

## 要点速记
1. 先 fetch 类型定义：`abaqus fetch job=ABQ_phase_trans_types.inp`（固化用 `ABQ_Cure_types.inp`）。
2. 相变主表是 `ABQ_PHASE_TRANS_Transformations`；动力学细节表按 Input Option 选 TTT/JMA/KM 配套。
3. 温度速率与温度条件同时给时是 AND 关系。
4. 物性随冶金状态变化靠 `ABQ_PHASE_TRANS_FieldVariables` 把场变量号映射到 RLS/相比例/晶粒量。
5. Kamal 表 5 参数顺序固定：A、E、m、n、Kamal 常数。

## 关联
- **ch027**：两套框架的概念与 SDV 约定。
- **ch029**：配套 `*PROPERTY TABLE TYPE`（TTT 图曲线、JMA/KM 系数、收缩系数等）。
- **ch026**：`*PARAMETER TABLE` / `*PROPERTY TABLE` 的一般语法。
