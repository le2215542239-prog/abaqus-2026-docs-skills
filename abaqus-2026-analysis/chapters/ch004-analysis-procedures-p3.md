# Chapter 004: Analysis Procedures（3/5）

> 来源：Abaqus Analysis Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：ABQ_EChemPET_*（电极/粒子/层/SEI/电解液系列 parameter table types）与 ABQ_EChemSET_*（固态电池系列）

## 核心要点
本章是电池电化学仿真的 parameter table type 参考，覆盖多孔电极（PET）与固态电池（SET）两大系列。写 `*PARAMETER TABLE TYPE` / `*PROPERTY TABLE TYPE` 定义时逐字查名称与参数个数。

## 关键概念
- **Parameter table type**：`PARAMETER TABLE TYPE, NAME="...", PARAMETERS=n`，逐行给 FLOAT/Integer/STRING 参数（类型、默认值、标签、可选枚举值）。
- **Region/层命名机制**：`Electrode_Definition` 的 Region Name 与 `Layers` 的 Layer Name 必须唯一，用于后续属性定义的标签前缀。
- **用户子程序激活表**：`*User` 系列 1 个整数参数激活对应用户子程序（`UECHEMECDBV` 等）。
- **触发型老化表**：包含 `ElectrodeDissolution` / `LPL` / `SEI` 表即触发对应老化机制计算。

## 命令与 API
**PET 电极/区域定义**：
- `ABQ_EChemPET_Electrode_Definition`（PARAMETERS=12）：Region Name（STRING）、Region Type（STRING，枚举 `Anode|Cathode|Separator`）、Utilization Fraction、Bruggeman 指数等 10 个 FLOAT。
- `ABQ_EChemPET_Electrode_FluidVF_BrugExp`（3）：液相有效离子扩散率/电导率的 Bruggeman 指数；定义后覆盖 `Electrode_Definition` 中的液相指数。
- `ABQ_EChemPET_Electrode_SolidVF_BrugExp`（3）：固相有效电导率 Bruggeman 指数，同样覆盖机制。
- `ABQ_EChemPET_Electrode_Swelling`（3）：粒子肿胀在 X/Y/Z 方向的各向异性缩放因子。
- `ABQ_EChemPET_Electrode_PowerLoss`（3，必须）：宏观 Joule 热分数（固相、液相、离子扩散）。

**PET 粒子/层**：
- `ABQ_EChemPET_Electrode_Particles`（5）：Particle Name、3 个 FLOAT、Formulation Type（STRING，如 `Formulation_Concentration`）。
- `ABQ_EChemPET_Electrode_Particle_ButlerVolmer`（必须）：BV 电流系数——电解液锂离子参考浓度、`RSEI`（SEI 层电阻）、`Stresscoef`（静水应力偏摩尔体积系数）、`as`（0 则用 Abaqus 计算的润湿面积，非零用指定值）。
- `ABQ_EChemPET_Electrode_Particle_Layers`（2，必须）：Layer Name + Weight Fraction。
- `ABQ_EChemPET_Electrode_Particle_Layer_Diffusion`（3）；`..._Layer_Discretization`（2，必须）：INTEGER 网格数 + Mesh Type（`Uniform|Quadratic|EquiVolumetric`）。
- `ABQ_EChemPET_Electrode_Particle_PowerLoss`（2，必须）：微观粒子-电解液界面 Joule 热分数与熵产热分数。

**PET 用户子程序触发表（均为 1 个 Integer "Activate Usersubroutine usage"）**：

| Table 类型 | 子程序 | 用途 |
|---|---|---|
| `..._IBVUser` | `UECHEMECDBV` | 自定义 Butler-Volmer 电流 |
| `..._IDissUser` | `UECHEMECDDISS` | 自定义电极溶解电流 |
| `..._ILPLUser` | `UECHEMECDLPL` | 自定义析锂电流 |
| `..._ISEIReformUser` | `UECHEMECDSEIREFORM` | 自定义 SEI 重整电流 |
| `..._ISEIUser` | `UECHEMECDSEI` | 自定义 SEI 电流 |
| `..._Layer_OCPUser` | `UEREF` | 自定义层材料 OCP（用于 BV 电流计算） |

**PET 老化/电解液**：
- `ABQ_EChemPET_Electrode_Particle_SEI`（10）：SEI 机制参数。
- `ABQ_EChemPET_Electrode_Particle_LPL`（4）：析锂参数，含表即触发析锂老化。
- `ABQ_EChemPET_Electrode_Particle_ElectrodeDissolution`（1）：正极总长度，含表即触发电极溶解老化。
- `ABQ_EChemPET_Electrolyte`（3，必须）：Electrolyte Name + 电荷数 + unused。

**SET（固态电池）系列**：
- `ABQ_EChemSET_Electrode_Definition`（3，必须）：Region Name + Region Type（`Anode|Cathode|Separator`）+ Unused。
- `ABQ_EChemSET_Electrolyte`（3，必须）：Electrolyte Name + 电荷数 + unused。
- `ABQ_EChemSET_ButlerVolmerInterf`（10）：界面 BV 参数。
- `ABQ_EChemSET_BVArrhenius`（2）：BV 的 Arrhenius 温差系数。
- `ABQ_EChemSET_Electrode_PowerLoss`（2，必须）：电极与隔膜区域内 Joule 热分数。
- `ABQ_EChemSET_Interface_PowerLoss`（2，必须）：固电极-固电解质界面 Joule 热与熵产热分数。

## 代码示例
```text
PARAMETER TABLE TYPE, NAME="ABQ_EChemSET_Electrode_Definition", PARAMETERS=3
 STRING, "  ", "Region Name", , ,
 STRING, "  ", "Region Type", , "Anode|Cathode|Separator",
 FLOAT, 0.0, "Unused", , ,
```
- **说明**：固态电池电极区域定义表（必须包含）。Region Name 唯一，后续电极属性定义以此为标签前缀；Region Type 限定为 Anode/Cathode/Separator。PET 版本的 `Electrode_Definition` 有 12 个参数。

## 参考表
**必须（must include）vs 可选**：

| 类别 | 必须 | 可选 |
|---|---|---|
| PET 电极 | `Electrode_Definition`、`Electrode_PowerLoss`、`Electrolyte` | `FluidVF/SolidVF_BrugExp`、`Swelling` |
| PET 粒子 | `Particle_ButlerVolmer`、`Layers`、`Layer_Discretization`、`Particle_PowerLoss` | `SEI`、`LPL`、`ElectrodeDissolution`、各 `*User` |
| SET | `Electrode_Definition`、`Electrolyte`、`Electrode_PowerLoss`、`Interface_PowerLoss` | `BVArrhenius`、`ButlerVolmerInterf` |

## 常见误区
- **重复定义 Region/Layer 名**：名称必须唯一；重名会使后续属性标签错乱。
- **BrugExp 表与 Electrode_Definition 指数同时生效**：定义 BrugExp 表后，`Electrode_Definition` 中对应相的 Bruggeman 指数被覆盖不再使用。
- **以为用户子程序自动启用**：必须加对应 `*User` 表（整数参数）才激活子程序调用。
- **`ElectrodeDissolution`/`LPL` 表只当数据用**：它们同时是机制开关，包含即触发老化计算。

## 要点速记
1. 复制表名逐字使用（大小写与下划线敏感），先核对 PARAMETERS 个数。
2. PET = 多孔电极液态电池；SET = 固态电解质/固态电池，两套表不混用。
3. 热耦合分析必配两级 PowerLoss 表（宏观 + 微观/界面）。
4. 自定义界面电流优先用 `*User` 表 + 对应 `UECHEMECD*` 子程序。
5. 表大多"只允许一组数据"，不要重复给。

## 关联
- **ch003**：电池分析过程（thermal-electrochemical 等）的理论框架。
- **ch005/ch006**：其余 PET/SET tabular 属性表（CurrXchgDens、OCP、扩散、电导率等）。
- **外部概念**：Bruggeman 关系 ε^β、SEI 膜阻。
