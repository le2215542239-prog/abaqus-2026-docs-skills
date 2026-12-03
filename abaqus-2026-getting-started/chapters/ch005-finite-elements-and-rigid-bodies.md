# Chapter 005: Finite Elements and Rigid Bodies

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Characterizing elements、Continuum elements、Shell elements、Beam elements、Truss elements、Determining when to use a rigid body、Components of a rigid body、Rigid elements、Summary

## 核心要点
本章系统讲解 Abaqus 单元命名规则与五大刻画维度（family、自由度、节点数/插值阶次、formulation、integration），并逐一介绍 continuum、shell、beam、truss、rigid 单元族的库、自由度、属性与输出变量。选单元或解读单元名（如 C3D8I、S4R、B31）时查阅本章。

## 关键概念
- **单元命名规则**：首字母标识族——C=continuum、S=shell（SAX=轴对称壳、SAXA=非对称变形轴对称壳）、B=beam、T=truss、R=rigid；中间字符表维度（3D/AX/PE/PS 等）；数字表节点数（beam/轴对称壳例外，表插值阶次）；尾字母表 formulation 与积分——**I**=incompatible mode、**H**=hybrid（同时减积分则为 RH）、**R**=reduced integration、**T** 结尾=热-力耦合（如 C3D8T）。
- **自由度编号**：1–3=平移，4–6=转动，7=开口截面梁翘曲，8=声压/孔压，9=电势，11=温度，12+=梁/壳厚度方向其他点温度。轴对称单元：1=r 向、2=z 向、6=r–z 面内转动。
- **插值阶次**：仅角节点=linear（一阶）；带 midside nodes=quadratic（二阶）；带边中点的修正三角/四面体=modified second-order。Abaqus/Explicit 只提供线性单元（例外：二次梁、二次四面体、modified 四面体/三角形）。
- **Formulation**：应力/位移单元基于 Lagrangian（材料）描述；alternative formulation 以名字尾字符标识（H=hybrid：把压力/轴力作为附加未知量，用于不可压材料或极刚连接）。
- **Integration**：多数单元用 Gaussian quadrature 在 integration point 求材料响应；可选 full / reduced integration，对精度影响显著。

## 各单元族速查

### Continuum（C 开头）
- 维度标识：3D=三维、AX=轴对称、PE=plane strain、PS=plane stress。
- 三维形状：hexahedra (bricks)、wedges、pyramids、tetrahedra。**尽量用六面体或二阶四面体；一阶四面体 C3D4 是常应变单元，需要极细网格。**
- 平面应变（out-of-plane 应变=0，厚结构）、平面应力（out-of-plane 应力=0，薄结构）、轴对称（360° 环）。Standard 另有 generalized plane strain、带扭转/非对称变形轴对称单元。
- 二维实体单元须在 1–2 平面内、节点逆时针排列、法向指向全局 3 轴正向，否则报 "negative area" 错误。
- 属性：solid section；plane stress/strain 可给厚度（默认 1）。输出变量默认相对全局坐标系，可定义随单元转动的局部材料系。

### Shell（S 开头）
- 适用：厚度远小于其他维度且厚度方向应力可忽略的结构。
- conventional shell（离散参考面，本书只讲这类）vs. continuum shell（SC6R/SC8R，离散三维体但行为似壳）。
- Standard 三类 formulation（Table 1）：general-purpose（S4, S4R, S3/S3R, SAX1, SAX2, SAX2T，有限膜应变+大转动，厚度可随变形改变）；thin-only（STRI3, STRI65, S4R5, S8R5, S9R5, SAXA）；thick-only（S8R, S8RT）。
- Explicit 全部 general-purpose：finite-strain（S4, S4R, S3/S3R, SAX1）与 small-strain（S4RS, S4RSW, S3RS；小膜应变+大转动时更高效；S4RS/S3RS 不考虑翘曲，S4RSW 考虑）。
- 自由度：名字尾 "5" 的三维壳（S4R5、STRI65）每节点 5 dof（无绕壳法向转动，需要时自动激活第 6 个）；其余三维壳 6 dof。
- 除 S4 与部分三角形壳外均用 reduced integration。
- 截面刚度可在分析中按厚度方向 section points（可指定任意奇数个点）数值积分（支持非线性材料），或分析开始前用工程截面量一次算好（线性弹性推荐，更省）。

### Beam（B 开头）
- 命名：B + 维度（2/3）+ 插值（1 线性/2 二次/3 三次）。Explicit 无三次梁。
- 自由度：三维梁 6 dof；开口截面梁（B31OS、B32OS，仅 Standard）多第 7 个翘曲自由度；二维梁 3 dof（1、2、6）。
- 截面定义两法：几何尺寸（数值积分截面行为，支持线性/非线性材料）或工程截面特性（面积、惯性矩、扭转常数，更省，响应以力/弯矩 resultant 给出，应力应变仅请求时算）。Standard 支持线性渐变（tapered）截面。
- formulation：B21/B31、B22/B32 剪切可变形、计及有限轴向应变，细长与短粗梁都适用；B23/B33（仅 Standard）不计剪切柔度、小轴向应变，仅适合细长梁。另有 hybrid 梁（极细长构件/极刚连接）。
- 输出：三维剪切梁给轴向应力与扭转剪应力、横向剪力估值；三次/开口截面梁仅轴向变量。

### Truss（T 开头）
- T2D2/T3D2 等：只承受轴向拉压，只有平移自由度（三维 1–3，二维 1–2）。二次桁架 Explicit 不可用。Standard 有 hybrid truss（极刚连接）。须引用 truss section（材料 + 横截面积）。输出仅轴向应力/应变。

### Rigid bodies 与 rigid elements（R 开头）
- **何时用**：很刚的部件（固定或大刚体运动）、成形模具（punch/die/blank holder 等）、模型验证阶段把远端区域刚化提速。Explicit 中用刚体代替刚性区可显著增大全局稳定时间增量。
- **组成**：每个刚体有唯一 **rigid body reference node**（平移+转动 dof，三维 6 个，平面/轴对称 1、2、6）；其余为 secondary nodes——**pin nodes** 仅平移 dof 受约束，**tie nodes** 平移+转动都受约束。刚体节点不能加 BC/MPC/约束方程，这些只能加在 reference node 上（施加转动或关心某轴反力矩时，reference node 须放在该轴上）。
- 形状定义：analytical rigid surface（二维轮廓旋转/拉伸，更光滑、略便宜）或 discrete rigid body（网格划分，形状不限但接触更"吵"）。
- 单元库：R3D4/R3D3（三维面）、RB3D2（Standard 刚性梁，海洋结构拖曳/浮力载荷）、二维两节点刚元。无积分点、无单元输出变量，输出仅节点运动 + reference node 反力/反力矩。

## 常见误区
- **二维实体单元节点顺序错误**：必须逆时针、法向朝 +3 方向，否则 negative area 报错。
- **用 C3D4 一阶四面体求精度**：常应变单元需极细网格，优先六面体或二阶四面体。
- **给刚体内部节点加约束/边界**：只能加在 reference node 上。
- **忘记所有单元都要引用 section property**：section 提供补充几何数据并关联材料。

## 要点速记
1. 单元名即规格书：族 + 维度 + 节点数 + formulation（I/H）+ 积分（R）。
2. Explicit 单元是 Standard 子集；选型先确认目标求解器支持。
3. 细长梁用 B31/B32 剪切梁；只有标准、细长、小应变才考虑三次梁。
4. 壳截面刚度：线性弹性用"开始一次计算"，非线性用厚度方向 section points 积分。
5. 刚性区域用刚体建模——不做单元级计算，Explicit 中还能放大稳定时间增量。

## 关联
- **ch006 / ch007**：continuum 单元的 formulation 与积分详解及算例。
- **ch008**：shell 单元的厚薄 formulation 与材料方向。
- **ch009**：beam 截面方向、剪切变形与翘曲。
- **外部概念**：Lagrangian/Eulerian 描述、Gaussian quadrature、hourglass 控制（见 continuum 章）。
