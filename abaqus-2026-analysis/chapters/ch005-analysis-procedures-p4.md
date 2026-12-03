# Chapter 005: Analysis Procedures（4/5）

> 来源：Abaqus Analysis Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：ABQ_EChemSET/PET tabular 属性表系列（交换电流密度、OCP、dU/dT、扩散、电导率、SEI 属性、转移反应等）

## 核心要点
本章是电池电化学仿真的 property/parameter table 参考续篇：以 `*_Tabular` 属性表（PROPERTIES=1 + INDEPENDENT VARIABLES=1 或 2）为主。编写材料定义中的扩散率、电导率、OCP、交换电流密度表格时查阅。

## 关键概念
- **Property table type**：`PROPERTY TABLE TYPE, NAME="...", PROPERTIES=1, INDEPENDENT VARIABLES=n`——单属性随 1–2 个自变量（如浓度、温度）变化的表格。
- **Tabular vs 常数**：`*_Tabular` 表把扩散率/电导率/OCP 等量定义为自变量函数，替代常数值。
- **老化专属表**：`CurrXchgDens_SEI/LPL/ElecDiss/CrackSEI_Tabular` 分别服务于 SEI、析锂、电极溶解、裂纹 SEI 重整四类老化机制的交换电流密度。

## 命令与 API
**SET（固态电池）**：
- `ABQ_EChemSET_Electrolyte_Solid_TransferReaction`（parameter，3，必须）：固态电解质转移反应参数。
- `ABQ_EChemSET_Electrode_DiffTabular`（1×1）：电极中物种扩散率。
- `ABQ_EChemSET_Electrolyte_DiffTabular`（1×1）：电解质中离子扩散率。
- `ABQ_EChemSET_Electrolyte_ElecCond_Tabular`（1×1）：电解质电导率。

**PET 电极/粒子层**：
- `ABQ_EChemPET_Electrode_ElecCond_Tabular`（1×1）：电极固相电导率。
- `ABQ_EChemPET_Electrode_Particle_Layer_DsTabular`（1×1）：微观粒子扩散系数。
- `ABQ_EChemPET_Electrode_Particle_Layer_OCPTabular`（1×1）：粒子 OCP。
- `ABQ_EChemPET_Electrode_Particle_Layer_SwellingTabular`（1×1）：嵌/脱锂过程中粒子体积变化。
- `ABQ_EChemPET_Electrode_Particle_dUdTEntropy_Tabular`（1×1）：OCP 随温度变化 dU/dT。

**PET 老化机制交换电流密度（均 1×1，放入 table definition）**：

| 表类型 | 机制 |
|---|---|
| `CurrXchgDens_Tabular` | 常规 BV 交换电流密度（材料定义） |
| `CurrXchgDens_SEI_Tabular` | SEI 电流密度 |
| `CurrXchgDens_CrackSEI_Tabular` | SEI 重整电流密度 |
| `CurrXchgDens_LPL_Tabular` | 析锂电流密度 |
| `CurrXchgDens_ElecDiss_Tabular` | 电极溶解电流密度 |
| `SEI_CrackFunction_Tabular` | SEI 重整电流密度中的裂纹函数 |

**PET SEI 属性（1×1，材料定义）**：
- `Layer_SEI_DiffTabular`：SEI 扩散率；`Layer_SEI_ElecCondTabular`：SEI 电子电导率；`Layer_SEI_IonCondTabular`：SEI 离子电导率；`Layer_SEI_OCPTabular`：SEI 的 OCP。
- 电极溶解 OCP：`ABQ_EChemPET_Electrode_Particle_ElecDiss_OCPTabular`（提取文本中该页 Parameter Table Type Definition 行显示为 `Layer_ElecDiss_OCPTabular`，页标题为 `ElecDiss_OCPTabular`，两名称并存，使用前以 Keyword Reference 为准）。

**PET 电解液（本章部分）**：
- `ABQ_EChemPET_Electrolyte_DiffTabular`（1×2）：离子扩散率（2 个自变量）。
- `ABQ_EChemPET_Electrolyte_ElecCond_Tabular`（1×2）：离子电导率。

## 代码示例
```text
PROPERTY TABLE TYPE, NAME="ABQ_EChemPET_Electrolyte_DiffTabular",
 PROPERTIES=1, INDEPENDENT VARIABLES=2
...
*PROPERTY TABLE, NAME=...
diff_val, conc, temp   ! 属性值, 自变量1, 自变量2
```
- **说明**：电解液离子扩散率随两个自变量变化的属性表写法。`PROPERTIES=1` 表示每行一个属性值，后跟对应自变量取值。

## 参考表
**命名速查（前缀 → 域）**：

| 前缀 | 域 |
|---|---|
| `ABQ_EChemPET_Electrode_` | 多孔电极宏观（固相） |
| `ABQ_EChemPET_Electrode_Particle_` | 微观粒子/界面 |
| `ABQ_EChemPET_Electrode_Particle_Layer_` | 粒子材料层/SEI 层 |
| `ABQ_EChemPET_Electrolyte_` | 液态电解液 |
| `ABQ_EChemSET_Electrode_/Electrolyte_` | 固态电池电极/固态电解质 |

## 常见误区
- **混淆 PET 与 SET 表名**：`EChemSET_Electrode_DiffTabular` 的描述文本误写为 "Electrolyte_DiffTabular"（文档原文如此）；以 NAME= 为准。
- **自变量个数不匹配**：PET 电解液扩散/电导表是 2 个自变量，其余多为 1 个；行数据列数必须对应。
- **把老化 CurrXchgDens 表放进材料定义**：老化机制的交换电流密度表放入 table definition（table collection），常规 `CurrXchgDens_Tabular` 放材料定义。
- **以为 SEI 属性属于电极宏观**：SEI 的扩散/电导/OCP 表都在 `Particle_Layer_` 命名空间下。

## 要点速记
1. `*_Tabular` = 1 个属性 + 1 或 2 个自变量的查表定义，先核对 INDEPENDENT VARIABLES。
2. 电池热-电化学仿真最少需要：电极电导、粒子扩散、OCP、电解液扩散与电导五张表。
3. 老化机制建模时按机制配对应 `CurrXchgDens_*_Tabular`。
4. dU/dT 熵热表配合 PowerLoss 表才有完整熵产热。
5. 文档中存在个别页内名称不一致（如 ElecDiss OCP 表），以 Keyword Reference 的正式名为准。

## 关联
- **ch004**：对应的 parameter table 定义（BV 系数、层定义、PowerLoss）。
- **ch006**：剩余电解液属性表（活度系数、迁移数、LogScale）与孔隙流/岩土分析过程。
- **外部概念**：OCP-SOC 曲线、Nernst 方程温度修正。
