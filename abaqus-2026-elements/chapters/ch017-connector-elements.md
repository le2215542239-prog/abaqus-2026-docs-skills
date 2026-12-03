# Chapter 017: Connector Elements / Connector Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Connectors、Connector Elements、Connector Actuation、Connector Element Library

## 核心要点
连接单元以节点到节点的离散几何模拟点焊、铰链、万向节、限位/锁定/失效机构等复杂连接；通过连接类型定义运动学约束，通过连接行为定义弹性/阻尼/摩擦/塑性等力-位移关系。查本章选型 CONN2D2/CONN3D2 并理解驱动（actuation）机制。

## 关键概念
- **CONN2D2**：二维与轴对称连接单元，最多 2 节点；激活自由度 1, 2, 6。
- **CONN3D2**：三维连接单元，最多 2 节点；激活自由度 1–6。节点 b 的位置和运动相对节点 a 度量。
- **相对运动分量（components of relative motion）**：单元局部的相对位移/转角。3D 用 12 个节点自由度定义 6 个分量；2D 用 6 个自由度定义 3 个分量。
- **受约束分量**：被连接类型运动学固定的分量。Standard 用 Lagrange 乘子（产生附加求解变量，最多 3 个（2D）/ 6 个（3D））；Explicit 用增广 Lagrangian，无附加变量。
- **可用分量（available）**：未被运动学约束的分量，可定义材料行为、施加载荷/运动、摩擦接触等。
- **连接类型三类**：基本（basic，平移或转动，各最多选一个）、组合（assembled，不可再与其他类型组合）、复杂（complex，不可组合）。
- **局地方向**：多数连接类型需要两组 orientation；允许 orientation 时会自动激活节点转动自由度（LINK、AXIAL 例外，忽略 orientation；JOIN 不激活转动自由度）。

## 命令与 API
```text
*ELEMENT, TYPE=CONN3D2, ELSET=shock
101, 11, 12
*CONNECTOR SECTION, ELSET=shock
slot, revolute
ori60,
*ORIENTATION, NAME=ori60
0.5, 0.866025, 0.0, -0.866025, 0.5, 0.0
```
- **说明**：定义 60° 方向的减振器连接，SLOT + REVOLUTE 组合（也可用组合类型 CYLINDRICAL 替代），orientation 同时给出 slot 的 1-方向与 revolute 的转轴。
- 驱动：指定位移/速度/加速度（类似边界条件）或力/力矩（类似集中载荷，且为随动载荷 follower loads）到可用分量上。
- 接地：第二节点可为 ground；接地节点位移固定。输出库中带 "G" 后缀表示接地。

## 参考表

| 单元 | 维度 | 激活自由度 | 附加求解变量（Standard） |
| --- | --- | --- | --- |
| CONN2D2 | 2D/轴对称 | 1, 2, 6 | 最多 3 个约束力/矩 |
| CONN3D2 | 3D | 1–6 | 最多 6 个约束力/矩 |

驱动在线性摄动中的限制：非零连接运动仅允许用于特征值屈曲、direct-solution 稳态动力与线性静力摄动步；特征频率提取中非零幅值被忽略（分量固定）；modal 类步不可用；不能在 subspace 动力分析中指定连接运动；Standard 中 SLIPRING 不可指定运动/载荷。

## 常见误区
- **对带 stop/lock 的分量再指定运动**：会过约束，Abaqus 仅发警告，结果可能错误。
- **并联多个连接器时重复约束同一分量**：必须保证一个连接器的约束分量不被另一个连接器再约束。
- **Standard 中连接两个刚体的非参考节点**：MPC 不可用（自由度消去），应改用连接单元；Explicit 无此限制。
- **几何线性分析中使用非线性运动学连接**：约束被线性化，大转动下结果有偏差。

## 要点速记
1. 三维选 CONN3D2，二维/轴对称选 CONN2D2，均最多 2 节点。
2. 连接类型决定约束分量；连接行为只作用于可用分量。
3. 单连接器优先，并联连接器仅用于复杂机构或独立输出坐标系。
4. Explicit 中节点质量相差超 3 个数量级会自动补小质量防病态；强动态问题注意其影响。
5. 无约束/无行为的连接器可作局部坐标系运动输出监视器（Euler/Cardan 角等）。
6. Explicit 中求精确约束力矩建议双精度。

## 关联
- **ch018**：连接类型的分类与选用方法。
- **ch019–ch020**：连接类型库逐条说明。
- **ch021**：连接器弹性/阻尼/摩擦/塑性/损伤/止动/失效行为定义。
- **外部概念**：Orientation 定义、多体动力学机构建模。
