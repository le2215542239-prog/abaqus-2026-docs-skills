# Chapter 024: Creating and analyzing a model using the Abaqus/CAE modules（12/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：truss / gasket / cohesive / acoustic infinite / acoustic interface 截面、rebar layers、梁 profile（box/pipe/circular/rectangular/hexagonal/trapezoidal/I/L/T/arbitrary/generalized/channel/hat）、composite layup 的 ply table 与 conventional shell layup

## 核心要点
本章继续 Property 模块的截面创建（Section→Create，Other/Beam 类），并进入梁截面 profile 定义（Profile→Create）与复合材料铺层编辑器（Composite→Create）。查本章的场景：定义桁架/垫片/黏聚/声学截面、配筋层、梁截面形状、常规壳 composite layup。

## 关键概念
- **Truss section**：Category=Beam、Type=Truss；只需材料 + Cross-sectional area。
- **Gasket section**：Category=Other、Type=Gasket；Stabilization stiffness（默认 10⁻⁹×初始压缩刚度）；Initial thickness 选 Use nodal coordinates 或 Specify；另填 Initial gap（产生压力所需闭合量）、Initial void；按单元类型给 Cross-sectional area / width / out-of-plane thickness（三维面单元不需要）。
- **Cohesive section**：Category=Other、Type=Cohesive；**Response** 三选一：**Traction Separation**（近似零厚度胶层脱粘）、**Continuum**（有限厚度胶层，1 法向+2 横向剪切应变）、**Gasket**（单轴应力，无默认初始厚度）。
- **Acoustic infinite section**：Order 字段控制无限方向声场的九阶多项式个数（默认 10，Standard 恒用 10；减阶仅 Explicit）。
- **Rebar layers**：shell/membrane/surface 编辑器 Options 区点击进入 Rebar Layers 对话框；几何类型 **Constant / Angular / Lift equation–based**（轮胎）；每行：层名、材料、单根截面积、间距、方向角（可给 orientation 名→须 ORIENT 子程序）、厚度方向位置。
- **Profile**：shape-based（给几何尺寸，Abaqus 算工程常数）或 **generalized profile**（直接给 Area、I11、I12、I22、J，开口截面加 Gamma O、Gamma W）。
- **Composite layup ply table**：每行一层——激活状态、Ply Name、Region、Material、Thickness、Coordinate system、Rotation Angle、Integration Points；第一行是最底层。

## 命令与 API（界面操作路径）

- **建 profile**：主菜单 **Profile→Create**，选形状后在 **Edit Profile** 对话框填尺寸：
  - box：Width (a)、Height (b)，厚度 **Uniform** 或 **Individual**（t1–t4）。
  - pipe：空心圆几何 + 选薄壁/厚壁积分方案；circular：半径 r。
  - rectangular / hexagonal / trapezoidal / I / L / T / channel / hat：按对话框图示标注填 l、h、b1、b2、t1、t2、t3 等分段尺寸。
  - arbitrary：输入一系列点连成直线段，模拟简单薄壁开口/闭口截面。
- **建 composite layup**：主菜单 **Composite→Create** → 输名称、初始层数 → 选 Element Type（本章为 **Conventional Shell**）→ Continue 进入 composite layup editor：
  - **Plies tab**：勾 **Make calculated sections symmetric** 只输底到中心层（生成层加 Sym_ 前缀）；右键单元格可 Edit Material / Edit Thickness（Specify Value 或 Distribution 离散/解析场）/ **Edit CSYS / Edit Orientation**（选基准坐标系与法向轴）；Rotation Angle 可选 0/45/90/−45、Uniform 或离散场；可从文件读入/写出铺层表。
  - **Offset**：参考面相对中面的偏移分数，0=中面（默认），0.5=顶面，−0.5=底面；可用离散场做连续变化偏移。
  - **Shell Parameters tab**：壳厚（Use section thickness / Element distribution / Nodal distribution）、Section Poisson's ratio、温度、密度等（与 homogeneous shell 高级属性一致）。
- **Region 选择**：可从 viewport 选面/单元（选单元须显示 native mesh 并在 Selection toolbar 启用 2D Elements），或选 face set / element set。

## 参考表

| Profile 类型 | 必填字段 |
| --- | --- |
| generalized | Area、I11、I12、I22、J；开口加 Γ0(Gamma O)、Γw(Gamma W) |
| box | a、b + Uniform/Individual 厚度 |
| channel / hat | l、h、b1、b2、t1、t2、t3 |
| circular / pipe | r / 空心圆 + 积分方案 |

## 常见误区
- **ply 命名不唯一**：ply 名必须在整个模型中唯一，否则 ply-based 结果显示错乱。
- **对称铺层 + 离散场**：厚度或转角用离散场定义时不能勾 symmetric 选项。
- **cohesive 选 Gasket response 还用默认厚度**：Gasket response 无默认值，必须显式指定初始厚度。
- **gasket 单元漏填几何量**：link 单元给截面积、三维线单元给宽度、二维单元给 out-of-plane thickness，漏一项就无法定义几何。
- **二维区域漏填 Plane stress/strain thickness**：声学/cohesive 等截面二维时必须给厚度。

## 要点速记
1. 截面几何量随单元类型而变，建 gasket 截面先确认所用 gasket 单元类型。
2. 检查 profile 指派与方向：用 part display options 显示梁 profile 的理想化形状。
3. 铺层表右键菜单是核心操作入口：编辑材料/厚度/坐标系/角度、增删、pattern、invert、读写文件。
4. CAD 导入模型壳面不在中面时，用 offset 0.5/−0.5 对齐顶/底面。
5. rebar 给 orientation 名字就必须提供 ORIENT 子程序。
6. acoustic infinite 的 Order 只在 Explicit 中可调小，Standard 固定 10。

## 关联
- **ch023**：homogeneous/composite 壳截面定义（layup 与 composite shell section 二选一）。
- **ch025**：continuum shell / solid layup、截面指派与材料方向。
- **外部概念**：ORIENT 用户子程序、discrete field / analytical field、native mesh 显示。
