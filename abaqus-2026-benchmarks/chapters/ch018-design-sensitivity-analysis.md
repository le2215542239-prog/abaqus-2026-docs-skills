# Chapter 018: Analysis Tests / Design sensitivity analysis

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：悬臂梁 DSA、圆孔板应力集中系数敏感度、改进 NAFEMS 3DNLG-1 大挠度敏感度

## 核心要点
本章考核 Abaqus/Design 的设计敏感度分析（DSA）：semianalytical 方法、扰动尺寸选择、incremental vs total DSA 公式，并与解析解和 overall finite difference（OFD）对比。做形状/尺寸/材料参数敏感度与梯度优化准备时查阅。

## 关键概念
- **semianalytical method**：扰动设计参数并用差分近似敏感度；扰动尺寸存在"最优值"——偏小则舍入/相消误差（cancellation error）主导，偏大则截断误差（truncation error）主导。
- **Abaqus/Design 默认扰动尺寸算法**：逐单元确定扰动尺寸并配 central difference 计算敏感度；特征值分析默认按第一阶模态确定扰动尺寸并复用于其余模态（可用 DSA solution controls 令 sizing algorithm 每增量执行、逐模态重算）。
- **incremental vs total DSA formulation**：incremental 公式对历史相关问题（塑性加卸载）准确；total 公式在历史依赖强时（卸载段）假设失效、偏差大。
- **DSA solution controls**：频率步中控制扰动尺寸计算频率的控制项。

## 模型设置与对比结论
- **悬臂梁（端载）**：考核端部挠度对梁长 L 的敏感度，解析解由 Euler-Bernoulli 梁理论给出（$d\delta/dL$ 表达式符号在提取文本中缺失）；CPS8、S4R、B31 三类单元。粗网格下误差 0.1% 的扰动尺寸：central differencing 取 5e-4 / 1e-3 / 1e-3（CPS8/S4R/B31），forward differencing 取 2e-7 / 6e-7 / 9e-7。截断误差随网格加密而增长——粗网格上合适的扰动尺寸在细网格上可能失效；取 1e-9 时两类差分在所有单元类型上误差增长均不显著。特征值/固有频率敏感度与解析解及 OFD 极好吻合；逐模态重算扰动尺寸几乎无差别。DSA 相比 OFD 的优势：(1) 自动确定扰动尺寸；(2) 敏感度与频率提取同一次分析完成，省机时。
- **圆孔板应力集中**：CPS4 四分之一模型，孔半径 10、板宽 40 倍半径模拟无限板；线静态步（P=100）后接 static perturbation 步（载荷扰动 50，线性问题敏感度恰按比例缩放一半）；考核孔形状由圆变椭圆时最大绝对应力的敏感度——节点坐标对半轴 a 的参数化梯度 dx/da、dy/da 作为 parameter shape variation 输入（公式符号在提取文本中缺失）。
- **改进 3DNLG-1（Z 形悬臂+塑性）**：72 个单元；屈服 4000，塑性应变 0.05/0.10 时硬化至 8000/9000；总载 50000（合力 70710.6 沿梁轴），分 4 步加载/卸载（步 1 加 25%、步 2 加满、步 3 卸 75%、步 4 全卸）。设计参数：厚度 T、载荷 P、斜杆倾角 θ；输出变量：端部挠度 U 与 A 点截面矩 M。B31、B33、S4R、S4 分别与 OFD 逐元对比；incremental 公式与 OFD 紧密吻合；total 公式在加载段有与其内在近似一致的偏差、卸载段（强历史依赖）偏差大；壳单元敏感度乘以梁宽后与梁单元可比；Abaqus 只在积分点输出敏感度（M 取最接近 A 的积分点）。

## 常见误区
- **扰动尺寸一成不变**：截断误差随网格加密增长，换网格后必须重校扰动尺寸。
- **total DSA 用于历史相关问题**：卸载/塑性路径相关阶段 total 公式假设不成立，须用 incremental 公式。
- **拿积分点敏感度当节点值**：壳/实体敏感度只在积分点输出，比较时注意位置对应。
- **用 OFD 当效率基准**：OFD 需多次完整重分析，应优先用 Abaqus/Design 内置敏感度。

## 要点速记
1. 扰动尺寸先扫描误差曲线找最优区间，避开相消与截断两端。
2. 网格加密后重新校核扰动尺寸。
3. 历史相关问题（塑性、卸载）只用 incremental DSA。
4. 频率敏感度默认用第一阶模态的扰动尺寸，必要时用 DSA solution controls 逐模态重算。
5. 线性问题可用 static perturbation 步按比例验证敏感度。

## 关联
- **ch036**：NAFEMS 3DNLG 几何非线性基准（本章敏感度算例的原型）。
- **ch003**：屈曲/特征值分析。
- **外部概念**：伴随法（adjoint）敏感度、形状优化。
