# Chapter 009: Analysis Techniques（2/7）

> 来源：Abaqus Analysis Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：XFEM 裂纹面流体/浆体流动、Reduced Basis Generation、Inertia Relief、Element/Contact Removal-Reactivation、Progressive Element Activation、Geometric Imperfection、Fracture Mechanics 概览、Contour Integral、Crack Propagation、Surface-Based Fluid Cavities（定义/交换/Inflator）、Mass Scaling、Selective Subcycling、Steady-State Detection、CZone、AM 概览与 Toolpath-Mesh Intersection

## 核心要点
本章覆盖断裂力学工具（轮廓积分、裂纹扩展）、流体腔（气囊）、显式效率技术（质量缩放、子循环、稳态检测）、单元生死与激活、惯性释放、CZone 压溃及增材制造 toolpath-mesh 交切模块。

## 关键概念
- **Contour integral**：J-integral、C*-integral（蠕变）、应力强度因子、T-stress、裂纹扩展方向；纯输出量，只在 general step 请求；常规 FEM 需贴合网格，XFEM 免贴合。
- **Crack propagation**：预定义路径的准静态脱粘（VCCT、enhanced VCCT、PRX-VCCT、Paris law 疲劳）；需两个初始粘接接触面（main/secondary + node set 标识粘接区）。
- **Fluid cavity**：表面围成的流体腔 + cavity reference node（不连任何单元）；Standard 单一流体，Explicit 可理想气体混合物；可配 fluid exchange 与 inflator（气囊）。
- **Mass scaling**：放大质量以增大显式稳定时间增量；rate-independent 准静态首选；element mass scaling（整模型/单元集、按 step）与 contact mass scaling（防接触刚度压增量）。
- **Progressive element activation**：按增量给单元赋 volume fraction 激活；full（0/1）或 partial（不宜过小防奇异）；新材料应力自由。

## 命令与 API
**XFEM 裂纹面流体**：
- Tangential flow：Newtonian `qd = −k_t ∇p`（k_t 为切向渗透率）或 power-law 模型；默认无切向流，需定义 gap flow property。
- 支持跨裂纹面的 caking/fouling 法向流、热传导/辐射/对流；裂纹面流体压力贡献力学行为 → 水力压裂（hydraulically driven fracture）。
- **Slurry flow**：携带支撑剂（proppant）的 Newtonian/非 Newtonian 浆体输运、重力与壁面阻力沉降、滤饼（filter cake）漏失层、支撑裂缝。

**Inertia relief**：以恒定刚体加速度派生惯性载荷平衡外力，用于自由/半约束体的 static/dynamic/buckling 分析；需密度/质量；几何非线性且惯性矩大时用非对称求解器；动态 step 中惯性释放载荷按静态预载计算并保持恒定。

**Element removal/reactivation**：移除步开始时存储边界力并在步内 ramp 到零；瞬态步中长步长时间 + 高通量会导致虚假加热/动能，应短步移除。Reactivation 以无应变状态恢复。

**Imperfection**：三种定义——屈曲模态线性叠加、静态分析位移、直接给节点值；只改平动自由度；后屈曲分析的标准两跑流程（特征值屈曲 → Riks/显式后屈曲）。

**Reduced basis generation**：` *REDUCED BASIS GENERATE` 读取前序非线性过程的变形场/矩阵（可选频率模态），计算基向量并投影算子，写 SIM 文件，可输出 Simpack 非线性柔性体输入文件（.fbi）。

**Steady-state detection（Explicit）**：检测单向准静态过程（轧制、拉拔、挤压）达到稳态并终止；exit plane 通常对齐最后成形面刚体参考点。

**Selective subcycling（Explicit）**：定义不变 subcycling zone，子区以整数除数的小增量积分，自动启用域级并行。

**CZone for Abaqus（Explicit）**：复合材料层合结构压溃：材料定义中给 crush stress、薄件用壳单元、general contact、按底层材料限制接触应力、压溃触发单元删除。

**Toolpath-mesh intersection（AM）**：支持 4–20 节点 solid 与 3–8 节点等厚壳（壳中面须为参考面）；toolpath 类型：infinite line、box、point、scan pattern；与用户子程序（progressive activation、moving heat flux 系列）配合定义激活状态/热流；special-purpose 技术内部已用本模块。

## 代码示例
```text
*CONTOUR INTEGRAL, CRACK NAME=HplateCrack, CONTOURS=5, TYPE=K FACTORS
*FLUID CAVITY, NAME=airbag, REF NODE=1000
*FLUID EXCHANGE, NAME=vent
*INFLATOR, NAME=inf1, PROPERTY=tankdata
*MASS SCALE, FACTOR=10.
```
- **说明**：断裂输出（5 圈轮廓、输出 K 因子）、气囊三件套（cavity + exchange + inflator）与质量缩放关键词的常见形态示意；具体数据行格式以 Keyword Reference 为准。

## 参考表
**断裂方法选型**：

| 需求 | 方法 |
|---|---|
| 静止裂纹起裂评估 | Contour integral（J/K/T-stress） |
| 预定义界面脱粘 | VCCT / enhanced / PRX-VCCT |
| 疲劳裂纹扩展 | Paris law（VCCT 或 PRX-VCCT 计算能量释放率） |
| 任意路径体裂纹 | XFEM（ch008） |
| 局部表面裂纹简化 | Line spring 单元 |

## 常见误区
- **瞬态长步中移除单元**：边界力 ramp-down 会给剩余模型注入虚假热量/动能。
- **fluid cavity reference node 连到单元**：参考节点必须独立于网格。
- **过度质量缩放**：质量不能任意放大；需确认动能/内能比仍小、结果不被惯性污染。
- **部分激活体积分数过小**：导致数值奇异。
- **partial activation 误解**：新增材料应力自由，但与既有材料共同变形；非"无应变插入整块"。

## 要点速记
1. 起裂评估用轮廓积分；扩展用 VCCT 家族；界面分层优先 surface-based cohesive。
2. 气囊建模 = fluid cavity（+ minimum volume 防显式奇异）+ exchange/inflator。
3. 准静态显式先考虑质量缩放，再考虑缩短周期；率相关材料必须用质量缩放。
4. 单向成形过程用 steady-state detection 自动终止省成本。
5. 复合材料压溃用 CZone，不要套金属失效模型。
6. AM 仿真先查 special-purpose 技术，不满足再自建 toolpath-mesh 流程。

## 关联
- **ch008**：XFEM 富集与子模型；裂纹面接触交互。
- **ch010/ch011**：AM special-purpose 技术（ABQ_AM_* 表类型）。
- **ch012**：疲劳裂纹扩展的自适应重网格。
- **外部概念**：Paris law、filter cake 漏失、ISO/ASTM 52900 AM 分类。
