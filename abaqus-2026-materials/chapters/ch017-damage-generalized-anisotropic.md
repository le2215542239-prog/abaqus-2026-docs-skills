# Chapter 017: Progressive Damage and Failure / Generalized Damage and Failure for Anisotropic Materials

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Generalized Stress- and Strain-Based Damage and Failure for Anisotropic Materials；Generalized Damage Initiation Criteria for Anisotropic Materials

## 核心要点
本章介绍 Abaqus/Standard 与 Abaqus/Explicit 通用的广义应力/应变型损伤起始准则：Maximum Stress、Maximum Strain 以及应力/应变两种 Tsai-Wu 理论。这些准则只是失效指示器（后处理输出），不引起材料退化。当需要快速评估各向异性材料接近失效的程度而无需软化模拟时查阅本章。

## 关键概念
- **广义损伤起始准则**：基于最大应力理论、最大应变理论或 Tsai-Wu 理论（Tsai & Wu, 1971）的失效指示器；同一材料可指定多个准则，求解器独立处理。
- **仅输出、无演化**：这些准则不支持损伤演化律，不影响材料响应，只用于输出失效指标。
- **失效指标（failure index）f**：无量纲缩放因子——把所有应力（或应变）分量同时乘以 f 后状态恰好落在失效面上。f<1 表示在失效面内（安全），f≥1 表示失效。
- **局部坐标系**：所有应力/应变均在材料局部坐标系中度量。
- **应变率依赖（仅 Abaqus/Explicit）**：每个准则的限值可依赖等效应变率 ε̇ 或应变率分量 ε̇ᵢ；定义采用 Macaulay 括号 ⟨⟩ 与绝对值，保证率效应只在单调加载时计入。

## 命令与 API

### 四个准则及其输入数据
| 准则 | 理论 | 输入数据（均为正值限值） |
|---|---|---|
| Maximum Strain | 最大应变理论 | 局部 X/Y/Z 向拉伸与压缩应变限；X–Y、X–Z、Y–Z 面内最大剪应变 |
| Maximum Stress | 最大应力理论 | 局部 X/Y/Z 向拉伸与压缩应力限；X–Y、X–Z、Y–Z 面内剪切强度 |
| Tsai-Wu（应变型） | Tsai-Wu (1971) | 与最大应变限相关的材料系数 Fᵢ、Fᵢⱼ（应变空间二次型） |
| Tsai-Wu（应力型） | Tsai-Wu (1971) | 与材料强度相关的系数（应力空间二次型） |

正应变/应力与相应限值比较（拉对拉限、压对压限），三维状态下任一组合满足准则条件即判为起始。具体判别式与各系数符号在提取文本中以公式图片形式缺失，回查原页面 simamat-c-damageinitgeneral.htm 核对。

### 使用要点
- 准则按后处理输出请求激活，可用于任何含位移自由度的单元。
- Abaqus/Explicit 中限值可做成率相关表格（等效应变率或分量应变率）。

## 参考表
| 输出 | 含义 |
|---|---|
| 失效指标 f | <1 安全；≥1 失效；衡量与失效面的接近程度 |

## 常见误区
- **期望这些准则引起刚度退化**：不会。它们只产生输出，材料响应完全不变；要软化行为须改用 ch014–ch018 的渐进损伤框架。
- **忘记准则定义在局部坐标系**：各向异性材料未正确定义取向时，限值方向性无意义。
- **输入负限值**：所有应力/应变限必须为正值，拉/压分开给定。
- **在循环加载下误用率相关**：率依赖定义只对单调加载生效（Macaulay 括号保证）。

## 要点速记
1. 需要"失效有多近"的指标而不需要软化时，用本章准则。
2. 四个可选准则：Maximum Stress、Maximum Strain、应力型 Tsai-Wu、应变型 Tsai-Wu。
3. 失效指标 f≥1 即失效；多个准则独立评估、独立输出。
4. 限值在局部坐标系给定且全为正值。
5. 仅 Abaqus/Explicit 支持限值的应变率依赖。

## 关联
- **ch015**：纤维复合材料专用 Hashin 类准则，含损伤演化，功能更强。
- **ch014**：韧性金属损伤起始准则，同样支持演化。
- **外部概念**：Tsai-Wu 张量多项式失效理论（Tsai & Wu, J. Composite Materials, 1971）。
