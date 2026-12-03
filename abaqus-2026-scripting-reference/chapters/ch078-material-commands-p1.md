# Chapter 078: C++ commands / Material commands（1/5）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Material object、AcousticMedium、AnnealTemperature、BiaxialTestData、BrittleCracking、BrittleFailure、BrittleShear、CapCreepCohesion、CapCreepConsolidation、CapHardening、CapPlasticity、CastIronCompressionHardening、CastIronPlasticity、CastIronTensionHardening、ClayHardening、ClayPlasticity、CombinedTestData、Concrete、ConcreteCompressionDamage、ConcreteCompressionHardening、ConcreteDamagedPlasticity、ConcreteTensionDamage、ConcreteTensionStiffening、Conductivity、ContactArea

## 核心要点
材料命令第 1/5 部分：Material 基对象及字母 A–C 开头的材料行为选项（声学介质、脆性开裂、帽盖塑性、铸铁塑性、黏土塑性、混凝土各选项、热传导等）。用 C++ 接口读取 ODB 中材料定义时查阅。

## 关键概念
- **Material**：`materialApi.Material(name, description='', materialIdentifier='')` 创建材料对象；异常 `InvalidNameError`。
- **行为选项挂载路径**：直接挂在 `materialApi.materials()[name].<Option>`，或挂在父行为下（如 `plastic().AnnealTemperature`、`brittleCracking().BrittleFailure`、`concreteDamagedPlasticity().ConcreteCompressionHardening`）。
- **通用表格惯例**：`table`（odb_SequenceSequenceDouble）每行 = 本构数据列 → 温度（若 temperatureDependency=true）→ 场变量 1…N（dependencies 指定个数）。
- **通用可选参数**：`temperatureDependency`（默认 false）、`dependencies`（场变量数，默认 0）；多数返回对应 `odb_*` 对象，异常多为 `RangeError`。

## 命令与 API

| 对象 | 挂载路径（materials()[name] 下） | 表格/参数要点 |
| --- | --- | --- |
| AcousticMedium | 顶层 | bulkTable：体积模量；volumetricTable：体积拖曳+频率；acousticVolumetricDrag 控制后者是否启用 |
| AnnealTemperature | plastic() 下 | 退火温度 θ |
| BiaxialTestData | hyperelastic()/hyperfoam()/mullinsEffect() 下 | 名义应力-名义应变对；smoothing="NONE" 或 Int |
| BrittleCracking | 顶层 | type=STRAIN/DISPLACEMENT/GFI；开裂后残余应力 vs 开裂应变/位移/断裂能 |
| BrittleFailure | brittleCracking() 下 | failureCriteria=UNIDIRECTIONAL/BI/TRIDIRECTIONAL；失效应变或位移 |
| BrittleShear | brittleCracking() 下 | type=RETENTION_FACTOR/POWER_LAW；剪切保持因子 vs 张开应变 |
| CapCreepCohesion | capPlasticity() 下 | law=STRAIN/TIME/SINGHM/USER；蠕变系数列（提取文本中符号缺失） |
| CapCreepConsolidation | capPlasticity() 下 | 同上，固结蠕变 |
| CapHardening | capPlasticity() 下 | 静水压力屈服应力 vs 体积非弹性应变绝对值 |
| CapPlasticity | 顶层 | 内聚力 d、摩擦角 β（度）、帽盖偏心率 R（>0，常 0–1）、初始帽盖位置、过渡面半径（默认 0=无）、三轴拉压流应力比（0.778–1.0，默认 0.0→1.0） |
| CastIronPlasticity | 顶层 | 塑性泊松比 |
| CastIronCompressionHardening / CastIronTensionHardening | castIronPlasticity() 下 | 压缩/拉伸屈服应力 vs 塑性应变（首行塑性应变必须为 0） |
| ClayPlasticity | 顶层 | hardening=EXPONENTIAL/TABULAR；对数塑性体积模量 κ、临界状态应力比 M、初始屈服面尺寸等；intercept 仅 EXPONENTIAL 有效 |
| ClayHardening | clayPlasticity() 下 | 静水压力屈服应力 vs 体积塑性应变绝对值 |
| CombinedTestData | viscoelastic() 下 | 归一化剪切/体积模量(或柔量) vs 时间；volinf/shrinf 语义随 time=RELAXATION_TEST_DATA/CREEP_TEST_DATA 而变 |
| Concrete | 顶层 | 压应力绝对值 vs 塑性应变绝对值 |
| ConcreteDamagedPlasticity | 顶层 | 膨胀角 ψ（度）、流动势偏心率（默认 0.1）、等双轴/单轴抗压屈服比（默认 1.16）、Kc（默认 2/3）、黏性参数 μ（默认 0.0，仅 Abaqus/Standard） |
| ConcreteCompressionHardening | concreteDamagedPlasticity() 下 | 压缩屈服应力 vs 非弹性（压碎）应变（+率） |
| ConcreteCompressionDamage | 同上 | 压缩损伤变量 vs 非弹性应变；tensionRecovery=0.0 |
| ConcreteTensionDamage | 同上 | type=STRAIN/DISPLACEMENT；拉伸损伤变量 vs 开裂应变/位移；compressionRecovery=1.0 |
| ConcreteTensionStiffening | 同上 | type=STRAIN/DISPLACEMENT/GFI；加 rate 开关 |
| Conductivity | 顶层 | type=ISOTROPIC（k）/ORTHOTROPIC（k11,k22,k33）/ANISOTROPIC（6 分量） |
| ContactArea | gasketThicknessBehavior() 下 | 接触面积/宽度（正）+ 闭合量（正） |

注：多个页面的公式符号（希腊字母、下标）在提取文本中缺失，上表以语义描述代替，精确符号请核对原页面。

## 代码示例
```cpp
// 创建材料并附加混凝土损伤塑性
odb_Material& m = materialApi.Material("C30");
odb_ConcreteDamagedPlasticity& cdp =
    m.ConcreteDamagedPlasticity({{38.0, 0.1, 1.16, 0.6667, 0.0}});
odb_ConcreteCompressionHardening& ch =
    m.concreteDamagedPlasticity().ConcreteCompressionHardening(
        {{13.0, 0.0}, {20.0, 0.0005}}, false, false, 0);
```
- **说明**：演示材料对象创建、顶层行为选项与嵌套（父行为().子选项）两级挂接路径。

## 常见误区
- **硬化表首行塑性应变非零**：CastIron*Hardening 明确要求首个塑性应变值为 0。
- **温度/场变量列数与开关不符**：temperatureDependency/dependencies 打开后，每行必须追加对应列数，否则 RangeError。
- **CapPlasticity 流应力比越界**：仅允许 0.778–1.0，默认 0.0 会被当作 1.0（Abaqus/Standard）。
- **CombinedTestData 的 volinf/shrinf 张冠李戴**：其物理含义（模量还是柔量）由 Viscoelastic 的 time 成员决定。

## 要点速记
1. 先建 Material，再按顶层/父行为两级路径挂行为选项。
2. 表格行尾列序固定：温度 → 场变量 1…N。
3. 嵌套选项必须先有父行为（如 BrittleFailure 依赖 brittleCracking()）。
4. 混凝土损伤塑性参数记住四个默认：0.1、1.16、2/3、0.0。
5. 提取文本缺失的公式符号要回查原页面，勿臆造。

## 关联
- **ch079–ch082（Material commands 2/5–5/5）**：其余材料行为选项（Elastic、Plastic、Hyperelastic、Viscoelastic 等）。
- **ch087（Infrastructure commands）**：odb_SequenceSequenceDouble 等基础类型。
- **外部概念**：Abaqus *MATERIAL、*CONCRETE DAMAGED PLASTICITY、*CAP PLASTICITY、*CLAY PLASTICITY 关键字。
