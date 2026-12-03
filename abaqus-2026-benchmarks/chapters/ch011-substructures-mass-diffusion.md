# Chapter 011: Analysis Tests / Substructures and mass diffusion analysis

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Analysis of a frame using substructures、Thermomechanical diffusion of hydrogen in a bending beam

## 核心要点
本章覆盖两类 benchmark：① 子结构（substructure/superelement）的静力与频率精度、多级嵌套、旋转/镜像复用；② 顺序耦合质量扩散（氢扩散受温度与等效压力应力梯度驱动）。查"子结构动态精度怎么补、mass diffusion 顺序耦合流程"时用本章。

## 关键概念
- **Substructure（superelement）**：把结构线性部分凝聚为保留自由度（retained degrees of freedom）上的刚度/质量矩阵；生成后可像普通单元一样使用；生成与分析不能在同一 input 文件，每个 input 只能生成一个子结构。
- **Substructure load case**：生成时定义的载荷工况，使用阶段可缩放施加。
- **Component Mode Synthesis（CMS）**：子结构动态响应 = 静态凝聚模态 + 保留自由度全约束下提取的若干内部固有模态；比 Guyan reduction 可靠但需对子结构做频率提取。
- **Guyan reduction**：仅靠额外保留自由度改善动态精度；自由度选择依赖经验。
- **子结构旋转/镜像**：刚度/质量矩阵只随平动直接复用；旋转或镜像须在 substructure property 中定义变换。
- **Sequentially coupled mass diffusion**：coupled temperature-displacement 分析先算，温度（节点值）与等效压力应力（节点平均）写 results file，mass diffusion 分析读取作为驱动机制。

## 各算例要点（考核对象 → 模型设置 → 对比结论/误差）

### Analysis of a frame using substructures（框架子结构）
- **考核对象**：单层/多层子结构、动态模态补偿、旋转与镜像。框架=两柱一梁，各 10×B21，梁上分布载荷。
- **模型设置**：两柱几何相同——柱子结构生成一次使用两次；第一步静力（子结构静力凝聚无近似，结果与非子结构模型完全相同）；第二步频率提取；每子结构加 2 个额外动态模态（频率步中约束全部保留自由度提取，使用数 n ≤ 已提取数）；多级演示把每柱/梁再分半，共 9 个子结构两级嵌套（Abaqus 不限级数）；三维框架演示子结构旋转 90°、镜像及旋转+镜像组合。
- **误差水平**：
  - 平面模型前三阶频率：无子结构 7.0176/7.2431/20.309；3 个子结构无动态模态误差 3.5%/61%/64%；加 2 个动态模态后误差均降至 **0.004%**；两级子结构不补模态误差不变（3.5%/61%/64%）。
  - 三维模型：8 个子结构无动态模态误差 8.9%/8.9%/17.4%；加 2 个动态模态后降至 **0.05%**。
- **结论**：静力完全精确；频率分析的质量矩阵是近似，必须补 CMS 动态模态；极少数额数外模态即可显著改善。

### Thermomechanical diffusion of hydrogen in a bending beam（弯曲梁氢扩散）
- **考核对象**：顺序耦合 mass diffusion：扩散由温度梯度（Soret 效应）与等效压力应力梯度（应力辅助扩散）共同驱动；性质为虚构值，仅为验证流程。
- **模型设置**：悬臂梁 100×10×1 mm；两端中性轴处指定氢浓度，其余面零通量；solubility s=1（浓度=归一化浓度）；diffusivity D=3.6×10⁻⁶ m²/h（不随温度变化）；pressure stress factor 与 Soret effect factor 按虚构公式以表格形式输入（温度和应力梯度同时施加时两者抵消，扩散仅由浓度梯度驱动——便于验证）；弹性 E=2×10¹¹ N/m²、ν=0.3、导热 10³ W/m·K。
- **分析步**：初始 273 K、全梁 50 ppm。Step 1 自由端浓度 ramp 到 100 ppm 求稳态；Step 2 端部弯矩（最大拉应力 7.5 MPa、最大等效压力应力梯度 650 MPa/m）10% 步长内 ramp 后保持至稳态；Step 3 施加温度梯度 3.0×10⁴ K/m 同样 ramp 至稳态。
- **结论**：验证顺序耦合质量扩散流程正确性；无材料界面时 s=1 假设可接受。

## 常见误区
- **子结构直接用于频率分析而不补动态模态**：静态凝聚的质量矩阵导致高阶频率误差可达 60% 以上；务必加 CMS 模态。
- **同一 input 文件生成并使用子结构**：不允许；生成与使用须分开，且每个 input 只生成一个子结构。
- **旋转/镜像后直接复用矩阵**：矩阵只在平动下有效，方向变化必须在 substructure property 中声明变换。
- **顺序耦合扩散忘记写/读 results file**：温度与等效压力应力须在前一分析以节点值/节点平均值写入结果文件供后续读取。

## 要点速记
1. 子结构静力分析无近似；动态分析必须加 CMS 内部模态（2 个即可把误差从 60% 降到 0.004%）。
2. 重复几何部件子结构生成一次、多次使用；多级嵌套无级数限制。
3. 子结构旋转/镜像用 substructure property 定义。
4. 顺序耦合质量扩散：先 temperature-displacement 写温度+等效压力应力，再 mass diffusion 读取驱动。
5. 氢扩散驱动三要素：浓度梯度、压力应力梯度、温度梯度（Soret）。

## 关联
- **ch002**：Hertz 接触中的子结构应用（局部非线性）。
- **ch005**：旋转板振动的子结构 preload。
- **ch016**：soils 扩散-应力耦合的相邻主题。
- **外部概念**：Guyan reduction、Component Mode Synthesis、Soret 效应、应力辅助氢扩散（氢脆背景）。
