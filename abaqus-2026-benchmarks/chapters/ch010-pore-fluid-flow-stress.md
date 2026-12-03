# Chapter 010: Analysis Tests / Coupled pore fluid flow and stress analysis

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Partially saturated flow in a porous medium、Demand wettability of a porous medium、Wicking in a partially saturated porous medium、Desaturation in a column of porous material

## 核心要点
本章覆盖孔隙流体流动-应力耦合（soils consolidation）在部分饱和条件下的 benchmark：吸湿/排湿/再润湿循环、凝胶膨胀、毛细上升（wicking）、砂柱排水（Liakopoulos 实验）。查"部分饱和分析的时间步准则、sorption 行为、geostatic 初始平衡"时用本章。

## 关键概念
- **Transient soils consolidation procedure**：耦合孔隙流体扩散-应力分析过程，自动时间增量由 pore pressure tolerance 控制；本章各例均故意把该容差设大（材料非线性自然会限制步长）。
- **Sorption（absorption/exsorption）**：饱和度-孔压关系，部分饱和渗透性随饱和度变化（permeability-saturation 关系）；湿润与排干路径不同（滞后）。
- **最小初始时间增量准则**：Δt > γw·n0·Δl²/(k·ks·ds/du) 量级（γw 湿液重度、n0 初始孔隙率、k 全饱和渗透率、ks 渗透-饱和关系、ds/du sorption 斜率、Δl 单元尺寸）；步长小于临界值会出现虚假振荡——减缩积分/线性/修正三角单元例外（Abaqus 对湿润液储存项用特殊积分格式）。
- **Geostatic 初始步**：可变形柱先建立与流体+干料重量精确平衡的初始状态，避免初始失衡导致不收敛。
- **Hourglass 控制警告**：孔压幅值接近骨架弹性模量时，默认基于骨架刚度的 hourglass 控制不足，须用户显式按单元孔压变化量级设置。

## 各算例要点（考核对象 → 模型设置 → 对比结论）

### Partially saturated flow in a porous medium（部分饱和流动）
- **考核对象**：demand wettability 循环：饱和（中心节点孔压 0，600 s）→ 排干（−10 kPa，对应饱和度 10%，600 s）→ 再润湿（孔压回 0，800 s）。
- **设置**：瞬态固结 + 自动增量；体积流量容差设为 1.0×10⁻⁸ m³/s（约为初始湿润流量的 1%——默认容差对本题过紧、徒增迭代）；单元边长 5.08 mm、γw=10⁴ N/m³、k=3.7×10⁻⁴ m/s；按饱和度 0.9 处 sorption 斜率估得最小步长约 0.1 s，取初始增量 1 s。
- **结论**：排干路径（瞬时降到 10% 饱和度）物理上不真实，仅演示模型行为；默认与放松容差结果相同；无条件稳定，步长上限仅受精度约束。

### Demand wettability of a porous medium: coupled analysis（凝胶柱耦合吸湿）
- **考核对象**：有效应力原理下的完全耦合：先加 500 Pa 应力平衡初始孔压/饱和度（使未变形构形有效应力为零），再在柱底给零孔压（全饱和）3000 s 模拟凝胶颗粒吸液膨胀。
- **设置**：几何非线性（大变形）；最小步长按初始饱和度 0.05 保守估计约 70 s，实际 50 s 即可避免振荡；孔压接近骨架模量，须显式 hourglass 控制。

### Wicking in a partially saturated porous medium（毛细上升）
- **考核对象**：柱底接触流体后液体克服重力上升，直至孔压梯度=流体重量达到平衡。
- **设置**：重力载荷 + geostatic 初始步（初始条件精确平衡，无变形无流动）；瞬态固结自动增量；solution controls 放松位移/孔压变化检查（默认容差迭代多而无精度收益）；单元边长 0.1 m，最小步长估计约 2700 s，实际 1000 s 足够；其余文件初始增量取 1 s；同样存在 hourglass 控制问题。

### Desaturation in a column of porous material（Liakopoulos 砂柱排水）
- **考核对象**：与 Liakopoulos(1965) 实验对比：1 m Del Monte 砂柱先通水至全柱零孔压，然后顶端封闭、底部自由排水，测量排水过程中孔压剖面。
- **设置**：力学假设取 Schrefler & Simoni(1988)：弹性 E=1.3 MPa、ν=0、干密度 1500 kg/m³、初始孔隙比 0.4235；水体积模量 2 GPa；全饱和渗透率 4.5×10⁻⁶ m/s，饱和度 0.85 以下线性降至 3.0×10⁻⁶ 后恒定；孔压-饱和度曲线取自实验。两工况：刚性柱（非耦合流动）与可变形柱（耦合）。可变形柱须按 Geostatic Stress State 程序给正确初始条件。
- **初始增量**：20 s。
- **对比结论**：耦合分析比非耦合更贴近实验；非耦合在瞬态早期高估孔压；接近稳态时两者都与实验吻合（稳态孔压梯度=流体比重，符合 Darcy 定律）；可变形柱排水量更多。

## 常见误区
- **初始时间增量小于临界值**：部分饱和瞬态出现虚假振荡（减缩积分/线性/修正三角单元除外）；步长要更小就必须加密网格。
- **默认收敛容差盲目使用**：本章多个算例默认容差过紧，迭代翻倍而精度无收益；按典型流量/力量级显式设容差。
- **geostatic 初始条件算错**：系统初始严重失衡，分析起步即不收敛。
- **减缩积分单元默认 hourglass 控制**：大孔压场下失效，须按孔压变化量级显式定义。

## 要点速记
1. 部分饱和问题先做 geostatic 平衡步，再进瞬态固结。
2. 初始增量按 γw n0 Δl²/(k ks ds/du) 准则估算，再试算下调。
3. sorption（吸/排湿）曲线是部分饱和行为核心输入。
4. 孔压容差故意放宽，把步长控制权交给材料非线性。
5. 耦合（可变形骨架）结果比刚性柱假设更接近实验。

## 关联
- **ch016**：soils 固结 benchmark（Terzaghi、三轴固结、热固结）。
- **ch026**：岩土塑性材料测试。
- **外部概念**：Darcy 定律、有效应力原理、sorption 滞后、Liakopoulos 实验。
