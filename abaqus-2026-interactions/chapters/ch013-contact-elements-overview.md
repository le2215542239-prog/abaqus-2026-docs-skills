# Chapter 013: Contact Elements in Abaqus/Standard

> 来源：Abaqus Interactions Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Contact Modeling with Elements

## 核心要点
本章是 Standard 接触单元的导览：四类接触单元各自适用的问题类别。仅在 general contact / contact pairs 无法表达的问题中使用接触单元；能用面接触优先面接触（见 ch002）。

## 关键概念
- **Gap contact elements**：两节点间的机械与热接触（GAP/DGAP 等，见 ch014）。典型用途：管道系统与支座间接触；只承拉的不可伸长缆索。
- **Tube-to-tube contact elements（ITT）**：两管/管件间接触，配合 slide line 使用（见 ch015）。典型用途：油井下管（drill rod、J-tube 分析）、导管插入血管。
- **Slide line contact elements（ISL）**：可发生非对称变形的轴对称结构间的 finite-sliding 接触，配合用户定义 slide line（见 ch016）。典型用途：螺纹连接器。
- **Rigid surface contact elements（IRS）**：analytical rigid 面与可非对称变形的轴对称变形体间接触（见 ch017）。典型用途：橡胶密封件与远刚于它的结构间接触。

## 选型规则
- 二维/轴对称特殊运动学（非对称轴对称 CAXA/SAXA 问题必须用 ISL/IRS，见 ch004）→ 接触单元。
- 一般三维面接触 → general contact 或 contact pairs（ch003/ch004）。
- gap 元素还共享 ch007 的 softened 压力-过盈、阻尼与热属性模型。

## 常见误区
- **能用面接触却用接触单元**：文档明确推荐优先 general contact / contact pairs；接触单元用于特定类别问题。
- **tube-to-tube 不用 slide line**：ITT 元素必须与 slide line 配合定义。

## 要点速记
1. 先确认问题属于哪一类（节点间、管-管、轴对称滑动、刚面-轴对称体），再选对应单元章。
2. 非对称轴对称变形问题没有面接触替代——只能 ISL/IRS。

## 关联
- **ch014**：Gap 元素细节与库；**ch015**：ITT 元素与库；**ch016**：ISL 元素与库；**ch017**：IRS 元素与库（含 cavity radiation）。
- **ch002**：接触途径总览（"能用面接触就不用单元"原则）。
