# Chapter 039: Interactions / Interference fit and specified clearance

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Contact with time-dependent prescribed interference values；Contact with initial overclosure of curved surfaces；Small-sliding contact with specified clearance or overclosure values

## 核心要点
本章验证接触初始过盈/间隙的处理：time-dependent prescribed interference（含 automatic shrink fit）、曲面初始过闭合（hard vs softened contact）、small-sliding 接触对指定 clearance/overclosure 值。做过盈配合、螺栓螺纹连接或需要精确控制初始间隙时查阅。

## 关键概念
- **contact interference 三种用法**（Standard）：① 直接指定 allowable interference 量；② 沿规定方向指定 allowable interference；③ automatic shrink fit——Abaqus 以分析开始时算得的穿透量初始化每个接触点的 allowable interference。典型模型：两单元接触面初始干涉 0.2 单位，（通常）5 个增量步内消解。ITT（tube-within-tube）算例：两梁横向间距可变，初始管间隙 0.5 产生最大 0.5 过盈，用 0.5 的 interference 定义消解。
- **曲面初始过闭合**：两同心环小过盈（2D 16 单元环、3D 32 单元环，内外环单元完全对齐）。Standard 在 static 步消解过盈，Explicit 在动力学第一步消解。hard contact 下过盈完全消解；softened contact 下过盈降到平衡为止，残余过盈可通过增大 pressure-overclosure 关系刚度进一步减小。同时考核 contact damping。
- **small-sliding 指定 clearance/overclosure**：Standard 模型两接触面初始过闭合，把初始 clearance 指定为 0 可在整个分析中保持该过盈（contact interference 工况除外——那种情况过盈在加载前先消解）。Explicit 模型三个可变形体对刚面，两种定义 clearance 的方法：直接给值，或在数据行/输入文件中按 secondary 节点逐个给初始 clearance。
- **螺栓接触方向（CLEARANCE + BOLT）**：通过指定螺纹几何数据与螺栓/螺栓孔轴上两点重定义接触方向；含右旋螺栓 uniform axial component normal adjustment，压缩/拉伸载荷，螺栓面作 main、螺母面作 secondary 等变体（`contact_s4r_clear_bolt.inp`、`clearance_bolt_compression.inp`、`clearance_bolt_tension.inp` 等）。

## 命令与 API
- `*CONTACT INTERFERENCE`（含 allowable interference、方向指定、automatic shrink fit）
- `*CLEARANCE`（small-sliding 接触对指定 clearance/overclosure；secondary 节点数据行）
- `*SURFACE BEHAVIOR`（softened pressure-overclosure 刚度调整）
- 接触阻尼（contact damping，曲面过闭合算例）
- 单元覆盖：CPE4/CPE4R、C3D8/C3D8R、CPS4/CPS4R、CAX4R、S4R、R2D2/R3D4、ITT 管中管单元

## 参考表

| 验证算例 | 考核功能 | 模型设置 | 验证结论 |
|---|---|---|---|
| time-dependent interference | 三种过盈指定方式 + shrink fit | CPE4/C3D8 双单元，干涉 0.2；ITT 间隙 0.5 | 过盈在 5 个增量内消解 |
| 曲面初始过闭合 | hard/softened contact、contact damping | 同心环，E=206800，ν=0.32，密度 8.01×10⁻⁶，摩擦 0 | hard：过盈消解；softened：达平衡，残余可靠增刚度减小 |
| small-sliding clearance | 初始 clearance/overclosure 指定 | E=30×10⁶，ν=0，μ=0；Standard 保持过盈 / Explicit 两种定义法 | 全部分析结果正确 |
| 螺栓连接 | 接触方向重定义（螺纹几何+轴线两点） | S4R/C3D8R，压缩与拉伸载荷 | 主从面角色与法向调整正确 |

## 常见误区
- **混淆"保持过盈"与"消解过盈"**：clearance=0 保持初始过盈贯穿分析；contact interference 则在加载前逐步消解——两者目的相反。
- **期望 softened contact 完全消除过盈**：softened 只消解到力平衡，残余过盈是列式特性，须调大 pressure-overclosure 刚度。
- **忽视 automatic shrink fit 的初始化时机**：allowable interference 取自分析开始的穿透计算值，初始几何必须先过盈。
- **ITT 模型忘了用 contact interference 定义**：管中管间隙产生的过盈要靠 interference 定义按幅值消解。

## 要点速记
1. 过盈三选一：定量、定向、automatic shrink fit。
2. 曲面初始过闭合：Standard 用 static 步、Explicit 用动力学第一步消解。
3. softened 接触残余过盈 → 提高 pressure-overclosure 刚度。
4. 螺栓螺纹连接用 CLEARANCE+BOLT 数据重定义接触方向，注意主从面分配。
5. Explicit 初始 clearance 可按节点逐个在数据行或外部文件中给定。

## 关联
- **ch038**：Contact properties（pressure-overclosure 关系本身）
- **ch040**：Contact formulations（small-sliding / finite-sliding 公式）
- **ch046**：Miscellaneous modeling options（pre-tension section 螺栓预紧）
- **外部概念**：shrink fit、interference fit mechanics
