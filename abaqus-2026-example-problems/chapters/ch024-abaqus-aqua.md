# Chapter 24: Acoustic and Shock and Abaqus/Aqua Analyses / Abaqus/Aqua analyses

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Jack-up foundation analyses；Riser dynamics

## 核心要点

本章演示 Abaqus/Aqua 海洋工程分析：自升式平台（jack-up）浅基础承载分析与海洋立管（riser）在波流载荷下的静/动力响应。做海工结构基础、立管/管线波流载荷问题时查阅。

## 关键概念

- **Abaqus/Aqua**：Abaqus/Standard 的海工扩展，提供波（Airy/Stokes 等）、流、风载荷以及浮力、拖曳力等水动力载荷定义。
- **JOINT2D 基础单元**：jack-up 例题中 spud can 与土体相互作用用 `JOINT2D` + joint elasticity/joint plasticity 定义，宏观屈服砂土模型（macro-yield sand），每基础三自由度（竖向、水平、转动）。
- **波理论**：内置 Airy 波选项与用户子程序 `UWAVE` 自定义波理论结果一致——UWAVE 可实现任意波理论并复现内置解。
- **半增量残差（half-increment residual）**：动力分析初期含高频成分，残差大（178 MN）；流体拖曳逐步耗散噪声后降到 4.4 kN，是判断动力解平稳性的指标。
- **静力起步特征**：立管初始无应力、高度柔软，静力步第一增量迭代多；轴向拉力建立后系统稳定、收敛加快。
- **集中质量 + 刚体假定**：jack-up 船体视为刚性三角形（`RB2D2` 刚梁），质量集中于重心，水平自由度代表平台运动。

## 命令与 API

| 用途 | keyword / 单元 / 子程序 |
| --- | --- |
| 桩腿 | `B21` 梁单元 + general beam section（EI、AE、GA 直接给截面特性） |
| 船体刚化 | `RB2D2` 刚性梁单元 |
| 基础土相互作用 | `JOINT2D` + `*JOINT ELASTICITY` / `*JOINT PLASTICITY`（宏观屈服砂） |
| 波载荷 | 内置 Airy wave 选项；自定义波理论用 `UWAVE` 子程序 |
| 风载 | 水平力作用于重心上方指定高度（本例 7.1 m） |
| 分析步 | 初始 `*STATIC`（移立管到偏移位+静载，4 增量）→ 动力步 18 s |

## 代码示例

```text
*ELEMENT, TYPE=JOINT2D
...
*JOINT ELASTICITY
5.14E4, 3.87E3, 2.04E3    ! 基础弹性剪切模量(竖向/水平/转动)
*JOINT PLASTICITY
...                        ! 宏观屈服砂: 预压50600kN, 抗拉0
```
- **说明**：jack-up spud can 基础的 JOINT2D 定义骨架——三向弹性刚度 + 宏观屈服塑性，基础预压 50600 kN、抗拉承载力取 0；土参数：水下容重 10.0 kN/m³、摩擦角 33°、ν=0.2。

## 参考表

| 例题 | 问题类型 | 建模要点 | 结果要点 |
| --- | --- | --- | --- |
| Jack-up 基础 | 3 腿自升式平台浅基础 | 平面投影模型；腿 `B21`（上下段不同 EI/AE/GA）；spud can `JOINT2D`；风载水平力 | 评估地基承载与平台水平位移；腿长上段 49.4 m/下段 13.5 m，spud can 直径 10.9 m |
| 立管动力 | 波流载荷下立管响应 | 静力步 4 增量到偏移位；动力 18 s；Airy 波（内置 vs `UWAVE` 对比） | 顶部倾角 1.17° vs API BULLETIN 2J 的 1.20°；底部 2.48° vs 2.55°；位移/弯曲应力包络与 API 一致 |

## 常见误区

- **静力首增量迭代多并非异常**：立管类初始无应力结构首增量迭代多是正常的，轴向拉力建立后自然加快，不要盲目收紧收敛。
- **高频噪声误判发散**：动力初期半增量残差大是高频含量所致，流体拖曳会逐步耗散，应观察趋势而非中途干预。
- **spud can 抗拉能力**：砂土基础抗拉承载力通常取 0，误设正值会高估平台抗倾覆能力。
- **波理论验证缺失**：用 `UWAVE` 自定义波理论前先用内置 Airy 选项标定验证。

## 要点速记

1. 海工波流风载荷优先查 Abaqus/Aqua 内置定义，特殊波理论再上 `UWAVE`。
2. 立管分析先静力步建立偏移与预张力，再接动力步。
3. 基础相互作用用 JOINT 类单元 + 宏观屈服模型，比全三维土体模型经济得多。
4. 用半增量残差趋势监控动力解质量。
5. 简化平面模型适合多腿平台整体承载评估，细部再局部加密。

## 关联

- **ch008**：动力分析与流体拖曳耗散机制。
- **ch022**：管土相互作用（PSI）与基础 JOINT 单元同属土-结构界面建模。
- **外部概念**：Airy/Stokes 波理论、API BULLETIN 2J、spud can 穿刺与宏观屈服面。

## 提取异常说明

- "Riser dynamics" 页面提取区间仅含结果与讨论部分（几何/建模描述不在给定行号范围内），本章该例题的几何与单元细节未能提取。
