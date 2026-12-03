# Chapter 034: Special-Purpose Elements / Gasket Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Gasket Elements、Choosing a Gasket Element、Including Gasket Elements in a Model、Defining the Gasket Element's Initial Geometry、Defining the Gasket Behavior Using a Material Model、Defining the Gasket Behavior Directly Using a Gasket Behavior Model、Defining a Thermal Interaction for a Gasket Element、Two-Dimensional/Three-Dimensional/Axisymmetric Gasket Element Library

## 核心要点
Gasket 单元（Abaqus/Standard）专为垫片/密封件厚度方向压力-闭合（pressure-closure）行为设计，解决薄垫片难以用实体单元模拟的问题。做密封分析选型、连接与行为定义时查本章。

## 关键概念
- **两大类单元**：① 全位移自由度单元（膜、横向剪切、厚度行为均激活，可传摩擦）；② 仅厚度方向行为单元（名后缀 **N**，节点只有厚度方向 1 个位移自由度，不传摩擦、不计面内热膨胀，用于降成本）。
- **命名约定**：GK + 类型（PS 平面应力/PE 平面应变/AX 轴对称/3D）+ 节点数 + 可选 N；如 GKPE4 = 4 节点平面应变垫片单元。
- **行为解耦**：厚度、横向剪切、膜行为互不耦合，各自独立定义；厚度行为必须定义，其余可选。
- **closure（闭合量）**：厚度变形以底/顶面闭合量度量 = 弹性 + 塑性 + 蠕变 + 热闭合 + 初始间隙；行为曲线可按 pressure、force 或 force per unit length vs closure 定义（后两者仅 link/line 单元）。
- **两种行为定义途径**：gasket behavior model（专用曲线模型）或 material model（内置小应变材料或 UMAT；此时 initial gap/void 被忽略，11 分量=厚度方向）。

## 厚度方向本构
- **非线性弹性+损伤模型**：加载曲线 + 任意多条卸载曲线（均回零压点）；未指定的卸载在归一化曲线间插值，或选直接曲线插值避免归一化误差；负闭合零压力，超出末点按最后斜率外插。
- **非线性弹塑性模型**：斜率下降超 10%（默认值，可改）判为屈服起点；卸载完全弹性；末点 M 之后为压溃垫片（完全弹性分段线性）；屈服点可改为指定斜率降幅或闭合值；硬化骤降区需加密卸载曲线防止插值卸载路径穿越加载曲线；可叠加蠕变（仅弹塑性模型，可用 CREEP）。
- **数值稳定化**：零压时自动加小刚度（默认初始受压刚度 ×10⁻³，可改），保证完全卸载回零应力厚度；拉开时会有小拉力。
- **横向剪切**：以应力/单位位移（或力、力/长度）给弹性刚度；未定义时用厚度加载曲线初始斜率推算。
- **膜行为**：给 Young's modulus 与 Poisson's ratio；不定义则无膜刚度，需自行约束面内刚体模态。
- **热/率相关**：各向同性或正交各向异性热膨胀（UEXPAN 可自定义）；频域粘弹性仅弹性-损伤模型（NVH 稳态动力学）。

## 单元库速查
| 库 | 单元 |
|---|---|
| 2D link | GK2D2, GK2D2N |
| 2D 通用 | GKPS4/GKPE4, GKPS6/GKPE6（+N 版本） |
| 3D link | GK3D2, GK3D2N（提取文本中列表行部分缺失，名称按命名规则确认） |
| 3D line | GK3D4L, GK3D6L（+N 版本） |
| 3D area | GK3D6, GK3D8, GK3D12M, GK3D18（+N 版本） |
| 3D 热-位移耦合 | GK3D6T, GK3D8T（+TN 版本） |
| 轴对称 link | GKAX2, GKAX2N（提取文本列表行部分缺失） |
| 轴对称通用 | GKAX4, GKAX6（+N 版本） |

自由度：仅厚度行为单元为 1（热耦合 1, 11）；其余 2D/轴对称为 1, 2，3D 为 1, 2, 3（热耦合加 11）。截面：Property module → Other → Gasket。无 element-based loading；无质量矩阵（不能指定密度）。

## 建模与连接要点
- **几何**：单元由底/顶两面组成；可给全部节点坐标，或只给底面节点 + 正偏移生成顶面（重合时必须指定厚度）；link 单元需给截面积，line/轴对称 link 需给宽度，2D 通用单元需出平面厚度（缺省 1.0）。
- **厚度方向**：默认按单元类型自动计算并在共享节点平均（保证曲面光滑）；相邻节点方向变化 ≤20°、厚度方向对应节点 ≤5°，否则要求重划分；可显式覆盖。
- **连接到其他部件**：共享节点（网格匹配、无摩擦滑移）；tied contact pair/tie 一侧 + 常规接触另一侧（膜行为未定义时必选）；或不分离接触一侧 + 常规接触另一侧（定义了膜行为时推荐，双侧传摩擦）。垫片面应为 secondary surface；绑定接触给正的调整区深度 a。
- **仅厚度行为单元**：只能无摩擦小滑移接触或 MPC PIN/TIE 连到全自由度重合节点；不可用 surface-based tie；不能与普通单元共享节点。
- **特殊单元**：GK3D12M 配 C3D10M 修改四面体（角/边中点节点力一致）；GK3D18 配 21–27 节点砖单元，节点 17/18 可留空自动生成；3D line 单元用于弹性嵌条等窄厚特征，注意局部 3 方向约束。

## 热相互作用
- 顶/底面间导热 q = k(θA − θB)；k 可直接定义为 closure、压力、温度、场变量的表格函数，或用用户子程序 `GAPCON`。
- closure 表格从零闭合开始、至少两点，末点后 k 骤降为 0；压力表格从零压开始，区间外取常值；两者同时定义时优先压力曲线。

## 常见误区
- **大转动装配体**：gasket 单元是小应变/小位移单元，局部分向不随解更新，显著转动下结果错误。
- **用超弹性等材料模型**：材料模型途径仅限小应变；hyperelastic/hyperfoam 不可用；line 单元仅小应变弹性。
- **忽视零压稳定化拉力**：共享节点连接被拉开时会出现小拉应力；要避免请改用接触对途径。
- **热-位移耦合误配**：温度自由度只在 T/TN 系列单元上。

## 要点速记
1. 只关心密封压力-闭合曲线时优先 N 类仅厚度单元，最省成本。
2. 需要摩擦滑移传递时必须用全自由度单元 + 接触对连接。
3. 厚度行为永远以 closure 定义；link 用 force、轴对称 link/3D line 用 force per unit length。
4. 实测压缩曲线直接做加载曲线；卸载曲线至少覆盖硬化突变区。
5. 多层垫片各层分别测试则分层离散，层间用 tie/绑定接触连接。

## 关联
- **ch025 Cohesive Elements**：另一类界面单元（牵引-分离本构，面向分层/开裂）。
- **外部概念**：*GASKET SECTION、GAPCON/UEXPAN/CREEP/UMAT 子程序、C3D10M 修改四面体、NVH 频域粘弹性。
