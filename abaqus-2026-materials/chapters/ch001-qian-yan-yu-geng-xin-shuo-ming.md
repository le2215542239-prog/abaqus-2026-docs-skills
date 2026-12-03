# Chapter 001: 前言与更新说明

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus Materials Guide（总览）、What's New

## 核心要点
本指南描述 Abaqus 全部材料建模选项及高级材料模型的标定方法；What's New 页汇总 2024 GA–2026 GA 各版本的材料功能增强。查新版本材料能力或确认某模型从哪个版本起可用时查阅本章。

## 关键概念
- **材料定义方式**：通过选取材料行为（material behaviors）并组合互补行为（如 elasticity + plasticity）定义材料。
- **局部坐标系**：材料计算可使用局部坐标系；任何各向异性属性必须在该局部系中给出。
- **互斥与依赖**：某些力学行为互斥，不能出现在同一材料定义中；某些行为依赖其他行为（如 plasticity 依赖 linear elasticity）。
- **材料库覆盖面**：同时覆盖线性/非线性、各向同性/各向异性行为；借助单元数值积分（含壳、梁截面数值积分）可分析复杂复合材料结构。
- **特殊用途材料 user type**：2025 FD02 起可用 material user type 调用特殊用途建模技术，不再强制要求材料名以 `ABQ_` 前缀开头。

## 命令与 API
- `*MATERIAL`：材料定义主 keyword；特殊用途技术通过指定 user type 调用（可任意命名）。
- `*EXPANSION, DEFINITION=TANGENT, DEPENDENCIES=n`：2024 FD03 起支持切线（differential）热膨胀系数，可随温度/场变量（如固化度 DOC）变化。
- `*USER DEFINED FIELD, TYPE=SPECIFIED`：配合切线热膨胀指定场变量含义（如 DOC、TGTDIFF=Tg−T）。

## 代码示例
```text
*EXPANSION, DEFINITION=TANGENT, DEPENDENCIES=2
αl, , 0.50, 0.0
αr, , 0.51, 0.0
αl, , 0.50, 0.1
αg, , 0.51, 0.1
*USER DEFINED FIELD, TYPE=SPECIFIED
1, DOC
2, TGTDIFF
```
- **说明**：树脂固化示例——以切线热膨胀系数随固化度（DOC）与 TGTDIFF=(Tg−T) 两个场变量列表定义液相/橡胶态/玻璃态（αl、αr、αg）的膨胀行为；切线形式无法转换为割线形式时必须如此定义。

## 参考表

| 版本 | 重要材料增强 |
| --- | --- |
| 2026 GA | PRF 中支持 Anand 蠕变模型（焊点蠕变，Standard/Explicit） |
| 2025 FD03 | 超弹性+各向同性塑性可算延性损伤起始；Kamal 固化系数可随温度/场变量变化；新增 YAMADA-SUN 平面应力正交失效准则 |
| 2025 FD02 | 频率相关 structural damping；alpha/beta/band-limited/structural damping 支持场变量依赖；Mullins 效应新增 exponential 与 slow decay 两种损伤演化形式；特殊用途材料改用 user type |
| 2025 FD01 | PRX-Fatigue 分层扩展准则（仅 Standard）；Hencky 超弹性进入 Explicit；新增 Paperboard 材料模型 |
| 2024 FD03 | 压阻效应（piezoresistive）；直接定义 electrical resistivity；PRF 支持 modified Darveaux 蠕变；superelastic 非关联流动自动启用非对称求解；切线热膨胀；low-density foam 支持 Eulerian/ALE |
| 2024 FD02 | EOS 材料支持非线性黏弹剪切（Maxwell 型）；PRF 支持 Darveaux 蠕变；Hencky 超弹性进入 Standard |
| 2024 FD01 | 广义各向异性失效准则（Tsai-Wu / 最大应力应变，无演化律）；多尺度纤维复合材料组分级损伤（支持 3D 单元）；多孔介质孔隙流体 field expansion；band-limited damping |

## 常见误区
- **沿用旧版假设**：如"结构阻尼不能随频率变化""各向异性失效准则仅限平面应力单元"等旧限制已解除，建模前先核对 What's New。
- **割线/切线热膨胀混用**：系数仅随温度变化时应优先用割线（secant）形式以避免热应变对时间增量敏感；仅当场变量依赖使转换不可能时才用切线形式。
- **Darveaux 原始模型用于含空闲加载段的分析**：原始律显式依赖总时间，加载不在 t=0 时结果异常；应改用 modified Darveaux。

## 要点速记
1. 各向异性属性必须在局部坐标系中定义。
2. 组合材料行为前先确认互斥与依赖关系（见 Combining Material Behaviors）。
3. 查某模型可用性先看其引入版本（2024 FD01 起各版均有重要材料增强）。
4. PDF 版指南自 2025 FD01 起随每个 HTML 版本更新，可从各指南总览页下载。
5. 特殊用途材料技术用 user type 指定，材料名不再要求 `ABQ_` 前缀。

## 关联
- **ch008**：Anand/Darveaux 蠕变所在的 Parallel Rheological Framework。
- **ch006**：Mullins 效应新损伤演化形式（exponential / slow decay）。
- **ch004**：Yamada-Sun 平面应力正交失效准则。
- **ch017**：广义各向异性失效准则（Tsai-Wu）。
- **外部概念**：PRX-VCCT 分层扩展、Payne/Fletcher-Gent 效应。
