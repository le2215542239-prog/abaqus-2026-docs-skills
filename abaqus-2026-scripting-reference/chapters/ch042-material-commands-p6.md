# Chapter 042: Python commands / Material commands（6/6）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Viscous、VoidNucleation、VolumetricTestData、evaluateMaterial

## 核心要点
Material 命令第 6 块（收尾），覆盖粘性蠕变（双/多相材料中的粘性行为）、多孔金属塑性的孔洞形核、体积试验数据，以及材料评估工具函数 evaluateMaterial。写完材料定义后可用 evaluateMaterial 做单元级标准试验验证超弹性拟合。

## 关键概念
- **Viscous(table, law=, time=)**：粘性行为（*VISCOUS，蠕变型律用于如双相模型）；`law` 取值 STRAIN（默认）/TIME/USER/ANAND/DARVEAUX/DOUBLE_POWER/POWER_LAW/TIME_POWER_LAW；`time`=CREEP/TOTAL（默认 TOTAL）。表列随 law 变化（提取文本中列符号缺失）。
- **VoidNucleation(table)**：孔洞形核，路径 `mdb.models[name].materials[name].porousMetalPlasticity.VoidNucleation`；表列依次为形核应变正态分布均值、标准差、形核孔洞体积分数，可随温度/场变量变化。
- **VolumetricTestData(table, volinf=, smoothing=)**：体积试验数据，挂在 hyperelastic/hyperfoam/viscoelastic 下。hyperelastic/hyperfoam 表列为压力、体积比（当前体积/原始体积）；viscoelastic 时随 time 成员而变：RELAXATION_TEST_DATA 为归一化体积模量–时间，CREEP_TEST_DATA 为归一化体积柔量–时间；`volinf` 仅对粘弹性有效（长期归一化体积模量/柔量）。
- **evaluateMaterial(material, simulationName, ...)**：顶层函数（无 mdb 前缀路径），对超弹性材料执行标准单元试验评估。

## 命令与 API
`evaluateMaterial` 关键参数：
- `material`（Material 对象）、`simulationName`（String，必填）。
- `dataSource`=TEST_DATA/COEFFICIENTS——用试验数据或系数作为评估输入。
- `strainEnergyPotentials`：要评估的模型序列，取值 POLY_N1…POLY_N6、OGDEN_N1…OGDEN_N6、REDUCED_POLY_N1…N6、ARRUDA_BOYCE、VAN_DER_WAALS、YEOH、MOONEY_RIVLIN、NEO_HOOKE；POLY_N3–N6 仅在材料用系数定义时有效。
- `testDataTypes`：UNIAXIAL/BIAXIAL/PLANAR/VOLUMETRIC 组合。
- `marlowData` / `marlowDataType`：Marlow 模型的试验数据类型（TENSION/COMPRESSION/BOTH）。
- `uniaxialStrainRange`、`biaxialStrainRange`、`planarStrainRange`、`volumeRatioRange`、`simpleShearStrainRange`：各试验的名义应变（体积比）范围元组；**至少一个非零范围必须给定**。

## 代码示例
```python
mdb.models['Model-1'].materials['Steel'].PorousMetalPlasticity(
    relativeDensity=0.98)
mdb.models['Model-1'].materials['Steel'].porousMetalPlasticity.VoidNucleation(
    table=((0.3, 0.1, 0.04), ))

mdb.evaluateMaterial(material=mdb.models['Model-1'].materials['Rubber'],
                     simulationName='Eval-1',
                     strainEnergyPotentials=(OGDEN_N3, MOONEY_RIVLIN),
                     testDataTypes=(UNIAXIAL, ),
                     uniaxialStrainRange=(0.0, 0.5))
```
- **说明**：演示孔洞形核子 option 挂接，以及调用 evaluateMaterial 用 Ogden 三阶与 Mooney-Rivlin 模型评估橡胶材料的单轴响应。

## 常见误区
- **evaluateMaterial 没有应变范围**：uniaxial/biaxial/planar/volumeRatio/simpleShear 五个范围至少一个非零，否则无法执行。
- **POLY_N3–N6 与系数**：高阶多项式势只在以系数定义的材料上可评估，试验数据定义时不可用。
- **VoidNucleation 路径**：必须挂在 `porousMetalPlasticity` 成员下，先创建 PorousMetalPlasticity。

## 要点速记
1. Viscous 与 Creep 律名基本一致，但 Viscous 无双曲正弦律（无 HYPERBOLIC_SINE）。
2. VoidNucleation 表三列：形核应变均值、标准差、形核孔洞体积分数。
3. VolumetricTestData 对粘弹性时为归一化体积模量/柔量–时间，不是压力–体积比。
4. evaluateMaterial 是校验超弹性拟合质量的首选工具函数。

## 关联
- **ch039**：Hyperelastic/Hyperfoam（VolumetricTestData、evaluateMaterial 的父对象）。
- **ch040**：PorousMetalPlasticity（VoidNucleation 的父对象）。
- **外部概念**：*VOID NUCLEATION keyword；材料评估生成临时分析作业并回读响应曲线。
