# Chapter 004: Defining Contact Interactions / Defining Contact Pairs in Abaqus/Standard

> 来源：Abaqus Interactions Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Contact Pairs in Abaqus/Standard、Assigning Surface Properties for Contact Pairs in Abaqus/Standard、Assigning Contact Properties for Contact Pairs in Abaqus/Standard、Modeling Contact Interference Fits in Abaqus/Standard、Defining Tied Contact in Abaqus/Standard、Extending Main Surfaces and Slide Lines、Contact Modeling If Substructures Are Present、Contact Modeling If Asymmetric-Axisymmetric Elements Are Present

## 核心要点
本章是 Standard contact pairs 的完整参考：main/secondary 角色选择、自接触、对称 main-secondary、面朝向与连通性限制、surface interaction 指派、干涉配合（interference/shrink fit）、tied contact、接触对的移除/重激活，以及子结构与非对称轴对称情形的特殊规则。需要成对精确控制接触或用 tied contact 时查本章。

## 关键概念
- **Contact pair**：两个无公共节点的面（或单个面自接触）组成的接触定义；每对必须指定 formulation 并引用 surface interaction。两面网格不必匹配；不能 2D×3D 混用、不能含 enriched 单元裂纹面。
- **Main/secondary 选择规则**：大者为 main → 等大的取刚者 → 再等取网格粗者。默认 finite-sliding node-to-surface（CAE 默认 surface-to-surface）。
- **Symmetric main-secondary**：同两面建两对、互换角色，解决 main 节点穿透问题；代价是双倍搜索、softened 行为偏离（线性 p-h 关系刚度翻倍）、剪应力上限按半应力判断、结果需两面求和。
- **Self-contact**：仅机械相互作用、仅 finite-sliding、仅 element-based 面；不能与 small-sliding 同用；默认 node-to-surface。
- **Tied contact**：把接触对两面全程绑定；默认 direct Lagrange multiplier（可选 penalty/augmented）；机械模拟中仅约束平动自由度；不能用于 self-contact 与 symmetric main-secondary；初始不精确接触的 secondary 节点全程不受约束（必须用 ADJUST 类初始化处理）。
- **Surface interaction**：每个接触对必须引用一个（即使全默认）；多对可共享；还提供 2D 模型 out-of-plane 厚度与 node-based 面节点截面积。

## 命令与 API
- `*CONTACT PAIR, INTERACTION=<名称>[, SMALL SLIDING]`：定义接触对；`*SURFACE INTERACTION, NAME=...` 定义属性。
- 干涉配合：指定 allowable interference v（默认步内线性 ramp 到 0；指定后 COPEN 步内不反映真实过盈，步末才反映）；三种方式：统一 v、automatic shrink fit（仅第一步，每节点 v=各自初始穿透；STS 例外，取全对最大穿透）、v+shift vector（螺纹连接等）；可用非默认 amplitude，但 Riks 法忽略 amplitude。
- 移除/重激活：接触对必须分析开始时创建；可第一步移除后重激活；移除时闭合约束的力/通量在移除步内线性 ramp 到零；重激活过盈严重时可给 v>过盈并 ramp 到 0。用超大 allowable interference 也可"停用"但不省计算。
- Main surface 扩展（仅 small-sliding node-to-surface）：扩展区 e 为端段/边长分数，0.0–0.2，默认 0.1；surface-to-surface 无此功能。

## 代码示例
```
*SURFACE, NAME=SHELL_TOP_SURF
SHELL_ELS, SPOS
*SURFACE, NAME=SHELL_BOT_SURF
SHELL_ELS, SNEG
*CONTACT PAIR, INTERACTION=INTER_AL, SMALL SLIDING
SHELL_TOP_SURF, TOP_RIG_SURF
SHELL_BOT_SURF, BOT_RIG_SURF
*SURFACE INTERACTION, NAME=INTER_AL
*SURFACE BEHAVIOR, PENALTY
```
- **说明**：shell 被两刚面夹持的小滑移接触对；除 finite-sliding node-to-surface 外各 formulation 默认计 shell/membrane 厚度（node-based 面无厚度）；penalty 执行避免 secondary 节点过约束。

## 参考表：面连通性限制（Table 1）
| Formulation | 不连续/单节点连接面 | T-intersection |
|---|---|---|
| finite-sliding NTS | Main 禁 / Sec 允许 | Main 禁 / Sec 允许 |
| small-sliding NTS | 均允许 | Main 禁 / Sec 允许 |
| finite-sliding STS | 均允许 | 均允许 |
| small-sliding STS | 均允许 | 均允许 |

其他限制：3D beam/truss 不能做 main 面（法向不唯一）；3D shell 的 edge-based 面不能用于 Standard 接触；single-sided main 面相邻 face 法向必须一致，否则报错；两 single-sided 面法向同向（点积为正）时 STS 接触被忽略。

## 常见误区
- **secondary 面留得过大**：从不接触的节点/面显著增加内存与成本（penalty 执行除外）。
- **tied contact 未处理初始间隙/过盈**：非精确接触的 secondary 节点全程自由穿透/不换热，必须配合接触初始化并检查 .dat 中的约束表与警告。
- **瞬态步中直接移除高载接触对**：力/通量 ramp 会给模型加热或注入动能；应先在一个极短瞬态步中移除。
- **子结构接触**：子结构无表面几何，需用 surface 元素（推荐，不增刚度；但平面模型与 C3D27/C3D15V 类带中面节点单元不能用）、极小刚度的 structural 元素、node-based 面或接触单元。
- **非对称轴对称（CAXA/SAXA）**：不能用 surface-based 接触，必须用 ISL/IRS 接触单元并逐圆周面创建；圆周面转动超过几度后只有 θ=0/180° 面结果可信。

## 要点速记
1. 按"大、刚、粗"顺序选 main 面；main 面贯穿整个可能接触区即可，secondary 面不要贪大。
2. main 节点穿透 secondary 面时先细化 secondary 网格，不行再考虑 symmetric main-secondary。
3. 干涉配合单独成步求解，不要与其他载荷同步。
4. tied contact 优先改用 surface-based tie constraint（Mesh Tie Constraints）；必须用 tied contact 时务必做初始化并核对未约束节点。
5. 轴对称模型可用 CTRQ 输出绕 z 轴可传最大扭矩（隐含 μ=1），常用于螺纹连接。
6. small-sliding 接触面积按未变形构形在预处理中算定，不随分析变化；finite-sliding 按变形构形。

## 关联
- **ch002**：接触途径选型；**ch003**：general contact 替代方案。
- **ch008**：接触初始化（ADJUST、clearance/overclosure 选项）。
- **ch009**：formulation 与约束执行方法细节。
- **ch014–ch017**：ISL/IRS 等接触单元。
- **外部概念**：Riks 法、substructure retained nodes、Fourier modes（CAXA/SAXA）。
