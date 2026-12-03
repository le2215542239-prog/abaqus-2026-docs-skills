# Chapter 002: Defining Contact Interactions

> 来源：Abaqus Interactions Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Contact Interactions

## 核心要点
本章总览 Abaqus 全部接触定义途径（Standard 的 general contact / contact pairs / contact elements，Explicit 的 general contact / contact pairs），并给出"基于面定义接触模拟"的四要素与两个求解器间的选型规则。开始任何接触建模前先读本章确定用哪种途径。

## 关键概念
- **General contact**：以对默认全包面（all-inclusive automatically defined surface）的 self-contact 定义接触，覆盖面跨越多个 body 时同时隐含各 body 自接触与 body 间接触；定义高度自动化。
- **Contact pairs**：传统成对指定 main/secondary 面的接触定义；Standard 中与 general contact 共享大量底层算法，差别主要在用户界面、默认数值设置与可用选项。
- **Contact elements**：Standard 独有的接触单元库（gap、slide line、tube-to-tube、rigid surface 等），用于 general contact / contact pairs 无法表达的少数问题；能用面接触就不要用单元。
- **默认全包面**：general contact 下自动包含所有 element-based surface facets（Standard 与 Explicit）、enriched 单元的 crack 面（仅 Standard）、analytical rigid 面（仅 Explicit）、Eulerian 材料（仅 Explicit）。
- **四要素**：surface（面）→ contact interaction（配对/自接触）→ surface properties（厚度、offset、edge 包含）→ contact properties（法向/切向/热/电/孔隙流体属性），多数情况默认值即可。

## 命令与 API
本章无具体命令签名。关键规则：
- 每个 interaction 至少有一面为 **non-node-based** 面，且至少有一面为 **non-analytical-rigid** 面。
- 同类面可 combine 成新面，但组合面只能用于 **Abaqus/Explicit 的 general contact**。
- contact properties 除 Explicit contact pairs（history data）外均作为 model data 定义。
- CZone 分析的 crush stress 作为材料属性定义，用于限制特定情形下的接触应力。

## 选型规则

| 情形 | 推荐途径 |
|---|---|
| Standard，大多数问题 | general contact（定义自动化）或 contact pairs（成对定义通常更高效；CAE 的 contact detection 工具可简化建对） |
| Standard，热电/热-电-结构耦合接触 | 两者皆可，但两面都必须可变形 |
| Explicit，大装配、稳健性优先 | general contact（性能与稳健性更好，面类型限制更少） |
| Explicit，需要专门特性 | contact pairs（某些特性仅 contact pair 算法提供，具体清单在原文列表中、提取文本缺失） |
| Standard，面接触表达不了的问题 | contact elements（ch013–ch017） |

## 常见误区
- **跨求解器导入接触定义**：Standard 与 Explicit 的接触算法有根本差异，即使输入语法相似也不能互相 import；需在新求解器下重新定义（respecify），通常可成功。
- **误以为 Explicit 两种算法只是界面不同**：Explicit 的 general contact 与 contact pair 是完全独立的实现，数值算法设计差异很大；Standard 才是"共享底层算法"。
- **组合面用错场合**：combined surface 仅 Explicit general contact 可用。
- **同一 Explicit 分析混用两算法**：允许混用，general contact 自动避开已由 contact pair 处理的相互作用。

## 要点速记
1. 先定求解器，再按上表选 general contact / contact pairs / contact elements。
2. 默认全包面 self-contact 是最省事的大装配接触定义方式。
3. 检查每个 interaction 满足 non-node-based 与 non-analytical-rigid 两条面限制。
4. 接触属性模型（法向、摩擦、热、电、孔隙流体）像单元引用截面一样被 interaction 引用。
5. 数值控制（formulation、main/secondary 角色、sliding formulation）通常默认足够，特殊问题才调。

## 关联
- **ch003 / ch005**：Standard/Explicit general contact 细节。
- **ch004 / ch006**：Standard/Explicit contact pairs 细节。
- **ch007**：机械接触属性模型。
- **ch009 / ch010**：接触 formulation 与数值控制。
- **ch013–ch017**：Standard 接触单元。
- **外部概念**：CZone 分析（压溃应力）、enriched elements 裂纹面接触、Eulerian-Lagrangian 接触。
