# Chapter 038: Interactions / Contact properties

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Anisotropic friction for Abaqus/Explicit；Thermal surface interaction；Coupled thermal-electrical surface interaction；Friction models in Abaqus/Standard；Friction models in Abaqus/Explicit；Cohesive surface interaction；Modified contact pressure-overclosure relationship

## 核心要点
本章验证接触面属性：各向异性摩擦、Standard/Explicit 摩擦模型族、gap conductance/radiation、热-电耦合表面相互作用、surface-based cohesive 行为、modified（softened）pressure-overclosure 关系。查接触属性的语义与基准数值时用本章。

## 关键概念
- **anisotropic friction（Explicit general contact）**：摩擦方向偏好用 scaling ellipse（张量）描述，方向偏好因子 0.5、名义摩擦系数 0.2；两表面 scaling 张量按 balanced weighting 平均得接触 scaling 椭圆；主方向极限剪力 = 椭圆系数 × 平均摩擦系数 × 法向力（张量公式在提取文本中缺失）。六步加载：加压 25 N → X 向滑移 → 释放 → Y 向滑移 → 释放 → 45° 滑移；第二模型中途将壳旋转 90° 使两椭圆正交（等效椭圆变圆）。反力与解析解对比。
- **Explicit 摩擦模型族**（与解析解对比）：
  1. 经典 Coulomb：临界剪应力 τ_crit = μ·p；
  2. Coulomb + softened tangential behavior：stick 状态允许"弹性滑移"，滑移量由剪应力-弹性滑移曲线斜率决定；
  3. exponential decay：静摩擦系数按指数衰减到动摩擦系数（含用户定义衰减参数与滑移率，公式符号缺失）；
  4. Coulomb with dependencies：μ 表格式依赖滑移率与法向压力（数据经合成以逼近指数衰减模型）；
  5. rough friction + softened：全部切向运动都是弹性滑移，剪应力不再受 τ_crit 限制，不发生摩擦滑移。
- **Standard 摩擦与修改**：B21/B31 杆对固定刚面，main-secondary 接触对 + node-based secondary 面（面积为单位 1，故法向力=接触压力）；分析中途修改摩擦属性再恢复原值，验证 stick 条件与 slip velocity 依赖。
- **gap conductance / gap radiation**：固体近恒温热源，跨间隙传热分传导与辐射两个工况；Standard 辐射工况因强非线性反应通量与解析解差 0.1%；Explicit 用长时间瞬态逼近稳态；热源可用可变形单元、等温离散刚体或等温 analytical rigid surface 三种方式建模。
- **coupled thermal-electrical surface interaction**：gap thermal conductance + gap electrical conductance + gap heat generation（电导能量的一半以热的形式均分给两表面，本模型 Joule heat fraction = 0，体内无内热源）；稳态温度与电位对照一维解析解。
- **surface-based cohesive behavior**：四种用法——默认属性（自动刚度 + max stress 起始 + 线性位移软化演化）、仅限初始接触节点（含初始间隙节点不粘聚、非默认 uncoupled 刚度、无损伤）、允许重复接触（postfailure 后再次接触时粘聚约束重新生效）、coupled traction-separation（耦合刚度 + 损伤）。加载：纯法向拉开→压合→再拉开（Case 4 为混合模式）。
- **modified pressure-overclosure（softened contact）**：轴对称大位移有限滑移，模具压 Mooney-Rivlin 橡胶圆柱（CAX4H/CAX4R 不可压）；Standard 测 tabular 关系、Explicit 测 linear 关系；模具侵入量按指定压力-过盈关系发生。

## 命令与 API
- `*FRICTION`（含 anisotropic、exponential decay、rough、tabular dependencies）；`*CHANGE FRICTION`（Standard 中途改摩擦）
- `*GAP CONDUCTANCE`、`*GAP RADIATION`、`*GAP ELECTRICAL CONDUCTANCE`、`*GAP HEAT GENERATION`
- `*COHESIVE BEHAVIOR`（surface-based）；`*SURFACE INTERACTION`
- `*SURFACE BEHAVIOR`（modified pressure-overclosure，tabular/linear）
- 输入文件：`gcont_cohesive_options.inp`、`gcont_cohesive_options_std_2d.inp`/`_std_3d.inp`

## 参考表

**Exponential decay 摩擦模型速度对比**（解析 vs 模型，in/s；时间单位 10⁻⁴ s）：

| 时间 | 解析 | 模型 |
|---|---|---|
| 1.0301 | 181.7 | 181.8 |
| 3.0001 | 144.1 | 143.5 |
| 5.0000 | 100.6 | 100.5 |
| 7.0022 | 46.87 | 47.98 |
| 8.2289 | 4.054 | 2.931 |

Coulomb with dependencies（表格数据逼近指数衰减）末端 4.454 vs 解析 4.054——逼近精度略差于直接指数模型。

**热相互作用参数**：单元尺寸 1；轴对称内半径 10；固体导热率 1.0；gap conductance 10.0；辐射常数 5×10⁻¹⁰；绝对零度 −460；热-电工况 gap 电导 10.0、gap heat generation 0.5、Joule heat fraction 0.0。

## 常见误区
- **忘记 Explicit 热分析要补 dummy 机械/比热属性**：材料定义需补全才能跑。
- **把初始间隙节点也算进 cohesive**：Case 2 表明只有初始接触的节点才建立粘聚（除非用默认 Case 1 行为覆盖后续接触节点）。
- **以为粘聚破坏后还能自动恢复**：默认 postfailure 不定义则破坏后无粘聚约束；需要重复接触粘聚须显式启用。
- **期待 Standard 辐射 gap 与解析解完全一致**：强非线性下默认收敛容差导致约 0.1% 偏差，属正常。

## 要点速记
1. 各向异性摩擦验证核心是 scaling ellipse 张量平均与反力-解析对比；表面相对转动改变等效椭圆。
2. 摩擦模型验证范式：简单块-面滑动 + 解析解逐时刻对比。
3. 热-电 gap 验证判据是近热源面的稳态温度与电位对照一维解析解。
4. softened/rough 摩擦区分"弹性滑移"与真正滑移；rough 模型无摩擦滑移。
5. softened pressure-overclosure 按 Standard=tabular、Explicit=linear 分工验证。

## 关联
- **ch040**：Contact formulations（接触算法本身）
- **ch039**：Interference fit and specified clearance（过盈/间隙给定）
- **ch041**：Interactions / Miscellaneous（接触控制、面扩展）
- **ch013**：Thermal properties（gap conductance 的材料侧）
- **外部概念**：Coulomb friction、traction-separation law、Mooney-Rivlin
