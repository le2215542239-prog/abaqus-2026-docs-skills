# Chapter 037: Python commands / Material commands（1/6）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Material、AcousticMedium、AnnealTemperature、BiaxialTestData、BrittleCracking、BrittleFailure、BrittleShear、CapCreepCohesion、CapCreepConsolidation、CapHardening、CapPlasticity、CastIronCompressionHardening、CastIronPlasticity、CastIronTensionHardening、ClayHardening、ClayPlasticity、CombinedTestData、Concrete、ConcreteCompressionDamage、ConcreteCompressionHardening、ConcreteDamagedPlasticity、ConcreteTensionDamage、ConcreteTensionStiffening、Conductivity、ContactArea

## 核心要点
本章是 Material 命令系列第 1 块，覆盖 Material 对象本身及字母 A–C 开头的材料行为选项（声学介质、退火温度、脆性开裂/失效/剪切、盖帽蠕变与塑性、铸铁塑性、黏土塑性、混凝土损伤塑性、传导率、接触面积）。需要按名称查阅某个材料 option 的创建方法、表数据列含义和温度/场变量依赖参数时使用本章。

## 关键概念
- **Material**：材料对象，挂在 `mdb.models[name].materials[name]`；一个 Material 通过成员（如 `acousticMedium`、`plastic`）组合多个材料 option，同一类 option 只能有一个实例。
- **materialsFromOdb(fileName)**：`mdb.models[name].materialsFromOdb` 方法，从 .odb 输出数据库读取并创建 Material 对象，返回 Material 列表。
- **table**：几乎所有 option 的必填参数，Float 序列的序列；列顺序固定，先行为物理量，随后可选温度列与场变量列。
- **temperatureDependency / dependencies**：通用可选参数；前者开启温度列（Boolean，默认 OFF），后者声明场变量依赖个数（Int，默认 0）。
- **CapPlasticity**：盖帽塑性，表列依次为内聚力、摩擦角（度）、盖帽偏心率 R（>0）、初始盖帽屈服面位置、过渡面半径参数（默认 0.0 即无过渡面）、三轴拉/压流应力比（仅 Abaqus/Standard，0.778–1.0，默认 0.0 视为 1.0）。
- **BrittleCracking**：脆性开裂，`type` 可选 STRAIN（默认）/DISPLACEMENT/GFI，决定开裂后行为的表列解释。
- **ConcreteDamagedPlasticity**：混凝土损伤塑性，配合 `ConcreteCompressionHardening`、`ConcreteTensionStiffening`、`ConcreteCompressionDamage`、`ConcreteTensionDamage` 子 option 使用。

## 命令与 API
统一路径形式：`mdb.models[name].materials[name].<Option>` 或 `session.odbs[name].materials[name].<Option>`；子 option 挂在父 option 之后（如 `...plastic.AnnealTemperature`、`...hyperelastic.BiaxialTestData`）。

| Option 方法 | 关键参数 | 说明 |
|---|---|---|
| `Material(name, description=, materialIdentifier=)` | description、materialIdentifier 默认空串 | 创建材料；异常 InvalidNameError |
| `AcousticMedium()` | bulkTable、volumetricTable、acousticVolumetricDrag、temperatureDependencyB/V、dependenciesB/V | 声学介质：体积模量表与体积拖曳表 |
| `AnnealTemperature(table)` | dependencies | 挂在 plastic 下；退火温度表 |
| `BiaxialTestData(table)` | smoothing（None=不平滑）、lateralNominalStrain、temperatureDependency、dependencies | 双轴试验数据（名义应力/名义应变），用于 hyperelastic/hyperfoam/mullinsEffect |
| `BrittleCracking(table)` | type=STRAIN/DISPLACEMENT/GFI | 脆性开裂 |
| `BrittleFailure(table)` | — | 脆性失效准则 |
| `BrittleShear(table)` | — | 开裂后剪切保持 |
| `CapCreepCohesion(table)` | — | 盖帽蠕变（凝聚机制） |
| `CapCreepConsolidation(table)` | — | 盖帽蠕变（固结机制） |
| `CapHardening(table)` | — | 盖帽硬化：静水屈服应力–塑性体积应变 |
| `CapPlasticity(table)` | 见关键概念 | 盖帽塑性 |
| `CastIronPlasticity()` | — | 铸铁塑性，配 CastIronCompressionHardening / CastIronTensionHardening |
| `ClayHardening(table)` | — | 黏土硬化 |
| `ClayPlasticity()` | — | 黏土塑性（修正剑桥） |
| `CombinedTestData(table)` | — | 组合试验数据（hyperelastic） |
| `Concrete(table)` | — | 混凝土弥散开裂模型 |
| `ConcreteDamagedPlasticity(table)` | — | 混凝土损伤塑性主 option |
| `Conductivity(table)` | type=ISOTROPIC/ORTHOTROPIC/ANISOTROPIC | 热传导率 |
| `ContactArea(...)` | — | 接触面积（用于某些相互作用属性） |

## 代码示例
```python
mdb.models['Model-1'].Material(name='Concrete')
mdb.models['Model-1'].materials['Concrete'].ConcreteDamagedPlasticity(
    table=((30.0, 0.1, 1.16, 0.6667, 0.0005), ))
mdb.models['Model-1'].materials['Concrete'].concreteDamagedPlasticity.ConcreteCompressionHardening(
    table=((13.0e6, 0.0), (24.0e6, 0.001)))
mdb.models['Model-1'].materials['Concrete'].Conductivity(table=((1.8, ), ))
```
- **说明**：演示先建 Material，再在其上挂 ConcreteDamagedPlasticity 主 option 与 ConcreteCompressionHardening 子 option、以及独立 Conductivity；注意子 option 路径中小写成员名 `concreteDamagedPlasticity`。

## 常见误区
- **table 列序写错**：列含义固定（物理量在前，温度、场变量依次在后）；设了 temperatureDependency=ON 却漏温度列会触发 RangeError。
- **重复挂同类 option**：一个 Material 只能有一个同类 option 实例，重复创建同名对象会覆盖而非并存。
- **CapPlasticity 过渡面参数**：默认 0.0 表示无过渡面；三轴拉压比参数在 Abaqus/Explicit 中不使用。

## 要点速记
1. 所有材料 option 都通过 `Material.<OptionName>(table=...)` 创建，首参数几乎都是 table。
2. 需要温度列时显式 `temperatureDependency=ON`，需要场变量时设 `dependencies=n`。
3. 子 option 先建父 option，再经父 option 的小写成员访问（如 `.plastic.AnnealTemperature`）。
4. 从已有 ODB 重建材料用 `materialsFromOdb('file.odb')`。
5. 异常多为 RangeError（表数据越界）或 InvalidNameError（命名非法）。

## 关联
- **ch038–ch042**：Material commands 其余分块（Creep–Viscous、evaluateMaterial）。
- **外部概念**：Abaqus/Standard 与 Abaqus/Explicit 对部分参数（如盖帽塑性三轴拉压比）支持不同；field variable 依赖对应 *DEPVAR 概念。
