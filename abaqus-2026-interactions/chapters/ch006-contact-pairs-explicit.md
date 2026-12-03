# Chapter 006: Defining Contact Interactions / Defining Contact Pairs in Abaqus/Explicit

> 来源：Abaqus Interactions Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Contact Pairs in Abaqus/Explicit、Assigning Surface Properties for Contact Pairs in Abaqus/Explicit、Assigning Contact Properties for Contact Pairs in Abaqus/Explicit

## 核心要点
本章是 Explicit contact pairs 的参考：与 Standard 不同，接触对是 history data 可跨步增删；面朝向与连续性规则、自接触限制、shell 厚度/offset（bull-nose 效应）控制、属性指派与输出变量。需要 kinematic 执行、小滑移外的专门特性或分步工具接触时查本章。

## 关键概念
- **History data**：接触对在步内定义，可跨步添加/移除（Standard 中为 model data）；用于多工步成形模拟。
- **面限制**：两面网格不必匹配；不能 2D×3D；接触对面必须连续（3D 跨公共边、2D 跨节点；不能仅单点连接；一条边最多被两个 facet 共享）；kinematic 对：刚面必须为 main、secondary 必须可变形、node-based 面只能作 secondary；penalty 对：analytical rigid 必须为 main。
- **自接触限制**：恒用 balanced main-secondary（不可改权重）；shell/membrane 面必须有非零接触厚度（零厚度报错）；仅专用 finite-sliding 跟踪（small-sliding 报错）；与面标识（SPOS/SNEG）无关识别两侧；由一阶与二阶单元混合组成的面不能自接触。
- **法向朝向**：single-sided main 面法向必须指向对面；指反会被判为初始穿透，Explicit 尝试用 strain-free 位移解决，过盈过大时立即报"严重畸变单元"终止。可用 data check 分析快速发现朝向错误。
- **Surface 厚度/offset**：默认继承父壳/膜/刚体元素（节点厚度=相邻单元厚度最小值）；solid 面为零。bull-nose 效应：接触面在面内越过单元边界半个厚度（半圆形延伸），general contact 默认避免。
- **厚度控制**：比例因子 f 缩放全部 facet 厚度，或只调厚度/最小边长比超过 r 的 facet；可强制零厚度/零 offset（仅用于参数研究；自接触面不可强制零厚度；双面接触对中至少一面须非零厚度）。

## 命令与 API
- `*CONTACT PAIR, INTERACTION=<名称>`（步内）：默认添加到激活列表；`OP=DELETE` 移除。多对共享同一 surface interaction。
- 第一步之后引入的接触对必须避免初始穿透（否则大加速度与单元畸变）；同步删除+添加重建接触对会重置 secondary 节点接触状态，可能导致穿过双面 main。
- 输出：CSTRESS→CPRESS/CSHEAR1/CSHEAR2；CFORCE→CNORMF/CSHEARF；FSLIPR→滑移率（FSLIPEQ 积分得总滑程）；history：CFN/CFS/CFT、CMN/CMS/CMT、XN/XS/XT、CAREA、CTRQ（轴对称绕 z 最大扭矩，隐含 μ=1）。
- CPRESS 符号约定：正值=面正侧受压；双面背面接触会出现负 CPRESS（与 general contact 的无符号约定不同）。

## 代码示例
```
*STEP
Step1
*DYNAMIC, EXPLICIT
...
*CONTACT PAIR, INTERACTION=GRATING
ASURF, BSURF
*SURFACE INTERACTION, NAME=GRATING
*FRICTION
0.4
```
- **说明**：balanced main-secondary 接触对在步内定义并引用摩擦系数 0.4 的 surface interaction（contact property 为 history data）。

## 参考表
| 情形 | 规则 |
|---|---|
| 2D 限制 | 平面面与轴对称面不能配对；两个平面变形面 out-of-plane depth 不同→警告，摩擦应力按加权平均深度算 |
| 3D beam/truss | 不能建 element-based 面，只能 node-based 面且只能作 secondary → 两个 3D beam/truss 结构无法互相接触 |
| 厚度比检查 | 自接触面厚度/单元尺寸比初始 >1.0 → 报错建议调厚度 |
| offset 检查 | offset > 任一父壳单元边长一半 → 警告；锐角处更小 offset 也可能产生坏面（无警告） |
| CAREA | 略大于真实接触面积，勿用于反算应力 |

## 常见误区
- **自接触忘给厚度**：零厚度直接报错；用比例因子把双面/自接触面厚度压得过小也不允许（须与 facet 尺寸可比）。
- **第二步后才引入带初始穿透的接触对**：引发大节点加速度与单元畸变。
- **同一面被多个接触对从两侧接触**：CPRESS 按接触对分别报告，勿误读。
- **滑移累积方向**：contact pairs 的 FSLIP1/2 不像 general contact 那样随局部系旋转重解旧分量，解读时注意。

## 要点速记
1. Explicit 中优先 general contact；仅在需要其专有特性时用 contact pairs（见 ch002 清单）。
2. 建对后先跑 data check 分析检查面朝向与初始穿透。
3. 多工步成形用跨步添加/移除接触对节省接触搜索成本。
4. 自接触检查：balanced、非零厚度、finite-sliding 三条件缺一不可。
5. 大 offset 模型在角部先核实接触面几何，不要只依赖警告信息。

## 关联
- **ch005**：Explicit general contact（bull-nose 避免、侵蚀支持）。
- **ch002**：两算法特性清单与选型。
- **ch008**：Explicit 接触初始化（strain-free 调整）。
- **ch010**：Explicit contact formulation（kinematic vs penalty）与 controls。
- **ch012**：Explicit 接触诊断与常见问题。
- **外部概念**：Nodal Thicknesses、surface-based tie constraint。
