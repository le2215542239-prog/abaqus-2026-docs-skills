# Chapter 005: Procedures（3/3）

> 来源：Abaqus Theory Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Design sensitivity analysis for frequency analysis、Choosing the finite difference interval

## 核心要点
本章是 DSA（design sensitivity analysis）的收尾：频率分析中特征值/特征向量灵敏度的解析公式，以及数值差分求导时有限差分步长（perturbation size）的启发式自动选择算法。内容较少，故短于常规长度。

## 关键概念
- **频率分析 DSA（distinct eigenvalue case）**：对特征问题 K·φ = λ·M·φ 关于设计参数 h 微分，再左乘 φᵀ 并利用特征方程化简，得特征值灵敏度：dλ/dh = φᵀ(∂K/∂h − λ·∂M/∂h)φ 形式（提取文本中具体公式符号缺失，此处为结构描述）。除质量阵与刚度阵对 h 的导数外，其余量在特征问题解出后全部已知。
- **归一化影响**：特征向量可按"最大分量为 1"或"广义质量为 1"（mα=1）缩放，默认前者；灵敏度公式依赖所选缩放。
- **重复特征值（repeated eigenvalue）**：上述公式只对互异特征值成立；重复特征值的灵敏度不能逐个独立处理，须从同一个 reduced eigenvalue system 同时解出（该系统由数值差分得到），因此同一设计参数对该组重复模态只能用一个扰动步长。
- **有限差分步长选择的启发式算法**：
  - 逐单元选择：同一设计参数在不同单元上的最优扰动步长可以不同。
  - 标量度量（scalar metric）β：静力步取单元 pseudoload 的范数（pseudoload 反正要算）；频率步取矩阵关于特征向量的投影——互异特征值时该度量即特征值灵敏度公式的分子；重复特征值时取该组特征向量之和（与 reduced eigenvalue system 的差分计算一致）。
  - 流程：对跨数量级的一系列扰动步长计算 β，比较相邻步长间 β 的相对变化 δ，取 δ 最小者为最优步长 h*；若最小 δ 仍不小于指定容差，则扩展步长范围（有上限）继续测试。
  - 注意：δ 容差不直接控制差分精度，只控制寻找最优步长的努力程度——更紧的容差意味着更多搜索计算，但不保证灵敏度更准。

## 命令与 API
无独立命令；DSA 通过输入文件中的设计参数定义与 DSA 输出请求激活（见 Analysis User's Guide 的 design sensitivity analysis 章节）。

## 常见误区
- **对重复特征值直接套互异公式**：结果错误；必须走 reduced eigenvalue system 路径。
- **以为收紧有限差分度量容差就能提高灵敏度精度**：容差只影响最优步长搜索的迭代努力，不构成精度保证。

## 要点速记
1. 特征值灵敏度 = 特征向量加权的刚度/质量导数二次型，特征问题解出后只剩 ∂K/∂h、∂M/∂h 要算。
2. 重复特征值用单一扰动步长、从缩减特征系统同时解出全部灵敏度。
3. 有限差分步长按单元自适应，度量取 pseudoload 范数（静力）或特征向量投影（频率）。
4. 最优步长 = 标量度量相对变化最小处；不达标则扩范围重试。

## 关联
- **ch004**：DSA 总论与静力应力分析的 DDM（direct differentiation method）公式。
- **ch003**：特征值提取（Lanczos/子空间迭代）与模态变量定义。
- **外部概念**：结构优化中的灵敏度分析、半解析法（semi-analytic sensitivity）。
