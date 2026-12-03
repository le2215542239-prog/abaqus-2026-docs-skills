# Chapter 012: Nonlinear Explicit Dynamics（1/2）

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Types of problems suited for Abaqus/Explicit、Explicit time integration、Comparison of implicit and explicit、Advantages of explicit、Conditional stability、Definition of the stability limit、Automatic vs. fixed time incrementation、Mass scaling、Effect of material/mesh on stability limit、Numerical instability、Stress wave propagation analysis（杆爆炸载荷算例各页）、The status (.sta) file、Postprocessing、How the mesh affects stable time increment and CPU time

## 核心要点
本章讲 Abaqus/Explicit 的数值基础：中心差分显式积分、条件稳定与稳定时间增量的决定因素（单元尺寸、材料波速、阻尼、质量缩放），并用杆中应力波传播算例演示爆炸载荷建模与 path/history 后处理。做冲击、爆炸、跌落或准静态成形分析前必读。

## 关键概念
- **适用问题类型**：高速动态事件（爆炸、冲击，应力波跟踪需大量小时间步）；复杂接触（多体、快速变化接触）；复杂后屈曲（刚度剧变+接触）；高度非线性准静态问题（锻造、轧制、板料成形——大膜变形、起皱、摩擦接触）；材料退化与失效（混凝土开裂、金属延性失效到单元删除）。均可含热效应。
- **显式时间积分**：中心差分；增量开始时刻解动态平衡 Mü = P − I。质量阵为对角 lumped mass，求加速度无需解联立方程组；加速度→中点速度→增量末位移，全部基于增量开始时刻状态（故称 explicit）。每增量成本极低，主要开销在单元内力计算；但需要成千上万个小增量。
- **条件稳定**：时间增量超过 stability limit 会产生数值不稳定（无界、振荡解）；稳定性极限无法精确求得，用保守估计；Abaqus/Explicit 自动取尽量接近但不超限的增量。
- **稳定极限定义**：Δt ≤ 2/ωmax（无阻尼）；有阻尼时 Δt ≤ (2/ωmax)(√(1+ξ²)−ξ)，ξ 为最高频模态的临界阻尼比——**阻尼总是降低稳定极限**（Explicit 总是引入少量 bulk viscosity 阻尼控制高频振荡）。逐单元估计：Δt ≈ Le/cd，Le=特征单元长度（最短尺寸）、cd=膨胀波速（线弹性 ν=0 时 cd=√(E/ρ)）。材料越刚波速越高→极限越小；密度越大→极限越大。例：5 mm 单元 + 5000 m/s 波速 → Δt≈1×10⁻⁶ s。
- **材料影响**：线性材料波速恒定，极限只随最小单元尺寸变化；塑性屈服后刚度降→波速降→**极限反而增大**。钢 5.15×10³ m/s；铅波速约为钢 1/5→稳定增量约 5 倍。
- **网格影响**：极限 ∝ 最小单元尺寸；**单个过小/畸形单元就会拖垮全局增量**；网格应尽量均匀；.sta 文件列出稳定极限最小的 10 个单元供诊断。CPU 成本 ∝ 单元数 ×（1/最小尺寸）——加密减半尺寸并加倍单元数 → 成本 ×4。
- **Mass scaling**：加大少数控制单元质量以放大稳定增量；可直接给缩放因子或给目标 element-by-element 稳定时间增量。**会改变物理，需谨慎**。
- **全自动 vs. 固定增量**：全自动无需干预（element-by-element 估计起步，可切换 global 估计，后者允许更大增量）；固定增量用于需更精确高模态响应时，**固定模式不检查稳定性，须自查能量时程**。
- **数值不稳定识别**：结果无界、非物理、振幅递增振荡、总能量突变；spring/dashpot 单元定义不当可引起。dashpot 应与弹簧/桁架并联使用，避免显著降低稳定极限。
- **隐式对比**：Newton 法对光滑非线性二次收敛；接触/摩擦等不连续过程会失去二次收敛，极端时隐式增量小到接近显式稳定增量却仍带迭代高成本，甚至无法收敛。隐式求解器磁盘/内存需求随规模快速增长。

## 应力波传播算例（steel bar blast）
- 问题：1.0 m 钢杆（0.2×0.2 m 截面），四侧面滚支（模拟一维应变），自由端爆炸压强 1.0×10⁵ Pa、持续 3.88×10⁻⁵ s 后突卸。波速 5.15×10³ m/s，传至固定端约 1.94×10⁻⁴ s。
- 建模：part `Bar`（三维拉伸，approx size 0.5，拉伸深度 1.0 m）；Steel：ρ=7800、E=207E9、ν=0.3；几何 set TOP/BOT/FRONT/BACK/FIX/OUT 与表面 LOAD；**Dynamic, Explicit 步 `BlastLoad`**，time period `2.0E-4` s，Other 页把 **Quadratic bulk viscosity 置 0**（保持应力波前沿陡峭）；amplitude `Blast` 定义载荷时程（瞬加—保持—突卸）；压强载荷 1.0E5 Pa 施加于 LOAD 面。
- 网格：波在载荷作用期走 0.2 m，取 10 个单元覆盖 → 0.02 m 全局种子，50×10×10 C3D8R（Explicit 库）。Learning Edition 超限需减密度。
- **.sta 状态文件**（Job Monitor 的 Status File 标签）：列转动惯量、10 个最低稳定极限单元（本例均 2.237E-06 s）、每增量的 total/CPU time、stable time increment、critical element、动能与总能量；Job Diagnostics 也可画增量历史。
- 后处理：
  - **路径 X–Y 图**：Results Tree→Paths 建 Point list 路径 `Center`（0,0,1→0,0,0）；XY Data 源选 Path，勾 Include intersections，X 值 True distance，Y 选 S33，Step/Frame 选 frame 1/2/3 存为 S33_T1/T2/T3 后一起 Plot。三个时刻（约 5×10⁻⁵/1×10⁻⁴/1.5×10⁻⁴ s）应力波影响长度均约 0.2 m = 波速×载荷时长，与理论一致；波后应力有 ringing 振荡，linear bulk viscosity 会阻尼掉。
  - **应力时程**：display group 显示 set OUT 单元，Tools→Query→Element 查 0.25/0.50/0.75 m 处单元号，再从 History Output 画三单元 S33 时程——波通过后应力绕零振荡。
  - 定制：Axis Options 改刻度/标题；Curve Options 改线型与图例。

## 常见误区
- **网格不均匀**：一个畸形小单元决定全局增量；看 .sta 的 critical element 列表，必要时局部重划或 mass scaling。
- **滥用 mass scaling**：显著改变质量会改变物理本质；只对少数控制单元、准静态问题使用并验证能量。
- **fixed 增量不查稳定性**：用固定增量必须自己监控能量与响应。
- **刚度比例阻尼过大**：β 应与无阻尼初始稳定增量同量级或更小，否则稳定增量骤降；质量比例阻尼（α）影响较小。
- **认为阻尼提高稳定性**：阻尼总是降低 Explicit 稳定极限。

## 要点速记
1. Δt ≈ Le/cd：最小单元尺寸与材料波速决定一切成本。
2. 网格均匀化是最便宜的提速手段；查 .sta 的 10 个 critical elements。
3. 塑性屈服后波速下降、稳定增量增大——Explicit 反而更快。
4. 爆炸/冲击用 Explicit 小步长跟踪应力波；准静态成形也可用但要查能量。
5. 保应力波前沿清晰可把 quadratic bulk viscosity 置 0。

## 关联
- **ch013**：bulk viscosity、能量平衡等后续主题。
- **ch004**：implicit/explicit 选型总表。
- **ch011**：非线性与增量迭代的对照。
- **ch019**：准静态分析的加载速率与能量检查。
- **外部概念**：中心差分法、CFL 条件、膨胀波速、质量缩放。
