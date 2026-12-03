# Chapter 012: Analysis Techniques（5/7）

> 来源：Abaqus Analysis Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：ABQ_AM 事件序列收尾、About Adaptivity Techniques、ALE（Explicit/Standard 域、remeshing、Eulerian 域、输出诊断）、Adaptive Remeshing（误差指示器、sizing）、Mesh-to-Mesh Solution Mapping、Fatigue Crack Growth with Adaptive Remeshing、Structural Optimization（概览、design responses、objectives/constraints）、Eulerian Analysis（含边界/网格运动/自适应加密）、Discrete Element Method

## 核心要点
本章覆盖四种自适应技术（ALE、adaptive remeshing、mesh-to-mesh 映射、疲劳裂纹重网格）、结构优化、纯 Eulerian（CEL）与 DEM 离散元。大变形网格畸变、网格收敛自动化、优化设计或流固耦合/颗粒问题时查阅。

## 关键概念
- **四种自适应技术对比**：ALE 在 step 内平滑单一网格（控畸变）；adaptive remeshing 在分析步之外生成多个不同网格（提精度）；mesh-to-mesh mapping 在步间换网格续算；fatigue crack growth 用四面体重网格随裂纹更新。
- **ALE adaptive mesh domain**：Lagrangian 域（边界法向随材料）或 Eulerian 域（材料可穿越边界，需 mesh constraints 固定网格）；仅一阶减缩积分实体单元（Q4/T3/H8/W6/T4）；仅几何非线性 step 激活；域内不能有空单元。
- **Adaptive remeshing（CAE）**：remeshing rule（step、error indicator 目标、sizing 方法、尺寸约束）+ adaptivity process（一串 jobs）迭代收敛误差指标。
- **Eulerian（volume-of-fluid）**：节点固定、材料穿流；元素可部分/全空；EVF 跟踪材料；出界材料丢失；经 general contact 与 Lagrangian 耦合 = CEL。
- **DEM**：单节点刚性球形粒子 `PD3D`（含转动自由度）；粒子不变形（区别于 SPH 的连续体粒子集合）；可与 FE/刚体通过 general contact 交互；支持 particle cluster 表示任意颗粒形状（ch001）。

## 命令与 API
**Abaqus/Standard ALE**：static、steady-state transport、coupled pore fluid、coupled temperature-displacement 中可用；仅声学单元与部分实体单元；模拟 ablation/wear 边界材料侵蚀。
**Abaqus/Explicit ALE**：大变形问题保网格质量；含 remapping（变量从旧网格映射到新网格位置）与 Eulerian 域建模技术；输出诊断含 ALE 相关变量。
**Adaptive remeshing error indicators**：能量范数类误差指标（如 Mises 应力误差指标等）驱动 sizing method；sizing 在节点上输出目标单元尺寸标量场。
**Mesh-to-mesh solution mapping**：严重畸变时换网格，旧解映射到新网格；仅 continuum 单元；映射在解中引入不连续，需谨慎选时机（监控应变幅值）。
**Fatigue crack growth with adaptive remeshing**：半自动流程——预制 seam crack、划分 adaptive（含裂纹）/nonadaptive 子域、系列 Standard 分析逐次加长裂纹、每增量后自动生成贴合新裂纹前缘的四面体网格、外推技术跳过逐循环模拟；仅线弹性；需用输入文件定义（CAE 只建初始模型）。

**结构优化**（CAE Optimization module）：
- 类型：topology（改单元材料属性）、shape（动表面节点）、sizing（改钣金厚度）、bead（壳加筋）。
- **Objective function**：由 design responses 构成的标量（加权求和，默认权重 1.0；topology 默认参考值 0，shape/sizing 由模块计算）；可 min/max。
- **Design responses**：bead height（仅 condition-based bead 约束）、center of gravity（按相对密度加权）、应变能、应力、特征值、位移等。
- **约束**：冻结区域（geometric restrictions）、bead 尺寸、对称约束。

**Eulerian**：典型矩形网格外延覆盖材料运动空间；Eulerian boundary 定义流入/流出；Eulerian mesh motion 可让网格跟随材料平均运动；Eulerian 域支持 adaptive mesh refinement。

## 代码示例
```text
EVENT SERIES TYPE, NAME="ABQ_AM_MovingHeatSource_5AxisStrategy_VariableCrossSection", FIELDS=6
EVENT SERIES TYPE, NAME="ABQ_AM_PowerMagnitude", FIELDS=1
 "Power Magnitude (unit of JT^-1)"
```
- **说明**：五轴变截面热源轨迹事件序列（6 字段）与激光功率轨迹事件序列（1 字段）——AM 章节的收尾表类型。ALE/优化多以 CAE 或 `*ADAPTIVE MESH` 等关键词配置，参考 Keyword Reference。

## 参考表
**自适应技术选型**：

| 目标 | 技术 |
|---|---|
| step 内持续控制畸变（大变形） | ALE adaptive meshing |
| 自动达到误差指标目标 | Adaptive remeshing（CAE） |
| 网格已严重畸变需换网格 | Mesh-to-mesh solution mapping |
| 疲劳裂纹路径跟踪 | Fatigue crack growth with adaptive remeshing |
| 极端变形/流体/多材料 | Pure Eulerian（CEL） |

## 常见误区
- **在 ALE 域用二阶或全积分单元**：仅支持一阶减缩积分实体单元。
- **忘记 Eulerian 域的 mesh constraints**：默认网格随材料移动，需在流入/流出边界固定网格才成 Eulerian 描述。
- **Eulerian 网格过小**：材料出界即丢失，网格须外延覆盖运动空间。
- **把 DEM 当连续体**：DEM 粒子刚性不变形，连续体用 SPH 或 FE。
- **优化目标含糊**："减小应力"不可执行，必须指定具体 design response 组合（如两工况下最大节点应力最小）。

## 要点速记
1. 大变形保网格质量先用 ALE；畸变已致命再 mesh-to-mesh 换网格。
2. 网格收敛性不确定时用 adaptive remeshing 自动逼近误差目标。
3. 疲劳裂纹 + 四面体重网格流程只适用线弹性 Paris law 场景。
4. 流固耦合/极端变形用 CEL；颗粒流用 DEM（必要用 cluster 表示非球形）。
5. 优化先明确 design responses，再组合 objective 与约束。

## 关联
- **ch002**：几何非线性 step 是 ALE 的前提；稳态动力学可用 frequency-based 技术。
- **ch009**：疲劳裂纹扩展的 Paris law 与 VCCT 基础。
- **ch013**：SPH、粒子生成器与参数化研究（优化外的 DOE 手段）。
- **外部概念**：volume-of-fluid、operator split remap、SIMP 拓扑优化。
