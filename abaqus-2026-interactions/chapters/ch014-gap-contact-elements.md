# Chapter 014: Contact Elements in Abaqus/Standard / Gap Contact Elements

> 来源：Abaqus Interactions Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Gap Contact Elements、Gap Element Library

## 核心要点
本章是 gap 接触单元（GAPUNI/GAPCYL/GAPSPHER/GAPUNIT/DGAP）的参考：两节点间机械/热接触的建模方法、间隙几何定义、方向约定与单元库。管道支座接触、只承拉缆索、节点级热间隙导通时查本章。

## 关键概念
- **GAPUNI**：接触方向 n 在空间中固定的两节点接触。当前间隙 h = d − (u₂−u₁)·n（u 为两节点总位移）；h<0 闭合。指定初始分离 d：正=初始开、0=初始闭、负=初始过盈（interference fit）。方向 n 可指定或由初始节点位置计算；两节点初始坐标相同则报错必须给 n；初始过盈时须正确指定 n。n 分析中不变。
- **GAPCYL**：接触方向位于与指定轴 a 正交的平面内——两种情形：d>0 为内管-外管（d=两管半径差，节点间距超 d 即闭合，h=d−|x₂−x₁ 在 ⊥a 平面投影|）；d<0 为两平行圆柱外接触（|d|=半径和，间距小于 |d| 闭合）。d=0 不允许（恒零距离非接触问题）。n 随节点运动更新，a 不更新。
- **GAPSPHER**：方向任意，由节点当前位置定义——d>0 内球-空心外球（d=半径差）；d<0 两球外接触（|d|=半径和）。d=0 不允许。n 随节点运动更新。
- **GAPUNIT**：GAPUNI + 温度自由度（DOF 11），用于耦合温度-位移分析的热相互作用。
- **DGAP**：纯传热分析两节点热相互作用；h=d 恒定（无位移），仅用于 clearance 相关热属性；负 d 算过盈但不解干涉；接触方向被忽略。
- **输出**：跨 gap 压力与正交方向剪应力（**必须给接触面积**才能算应力值）、当前间隙 h、正交相对运动（局部表面方向按标准约定）；热 gap 输出 HFL（仅 HFL1 非零，正值=沿 main 侧法向）。

## 命令与 API
- gap 行为须关联到 gap 单元集（`*GAP SECTION`/属性指派）。
- 默认机械模型=hard、无摩擦；可选非默认机械相互作用模型（softened 等，清单在提取文本中缺失）；大负初始过盈用 allowable interference 渐进解决（同 ch004 干涉配合）。
- 单元库：

| 单元 | 描述 | 自由度 | 附加求解变量 |
|---|---|---|---|
| GAPUNI | 两节点单向 gap | 1,2,3 | 3（接触/摩擦力相关） |
| GAPCYL | 两节点柱面 gap | 1,2,3 | 3 |
| GAPSPHER | 两节点球面 gap | 1,2,3 | 3 |
| GAPUNIT | 单向 gap+热 | 1,2,3,11 | 3 |
| DGAP | 两节点热相互作用 | 11 | 无 |

## 常见误区
- **忘给接触面积**：压力/剪应力/热流密度都需要用户提供的节点接触面积，否则无法正确计算（与 node-based 面同样的面积问题，见 ch007）。
- **GAPCYL/GAPSPHER 给 d=0**：直接不允许。
- **大初始过盈直接解**：单增量解大过盈易不收敛，用 allowable interference。
- **DGAP 指定期望方向相关行为**：纯热分析中 clearance 恒定、方向被忽略。

## 要点速记
1. 按接触运动学选单元：定方向→GAPUNI、管类→GAPCYL、球类→GAPSPHER、要热→GAPUNIT/DGAP。
2. 每个 gap 单元必须关联截面属性与接触面积。
3. 初始状态由 d 与节点初始间距关系决定，建模后核对开/闭/过盈状态。

## 关联
- **ch013**：接触单元选型总览。
- **ch007**：softened 压-过盈、阻尼、热属性模型（同样适用于 gap 元素）。
- **ch004**：interference fit 的 allowable interference。
- **ch015**：管-管连续接触（ITT，GAPCYL 的多点替代）。
