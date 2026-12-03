# Chapter 020: Analysis Procedures and Techniques / Piezoelectric analysis

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Static analysis for piezoelectric materials / Frequency extraction analysis for piezoelectric materials / General analysis procedures for piezoelectric materials

## 核心要点

本章验证 Abaqus/Standard 压电材料分析：静力分析（机械载荷+电表面电荷）、特征频率提取、以及通用分析流程（瞬态动力学中施加电势或集中电荷）。用于确认压电耦合单元的应力/电通量密度响应与解析关系一致。

## 关键概念

- **Piezoelectric coupling**：压电耦合，机械场与电场双向耦合；材料沿局部 3 方向（或 2 方向）极化。
- **Electrode by equation constraint**：用电势自由度方程约束使一个面上所有节点电势相同，模拟电极。
- **CAX4E / CAX8E / CPE4E / C3D8E**：压电耦合单元（轴对称/平面应变/三维实体）。
- **Piezoelectric coefficient matrix vs. strain coefficient matrix**：文献中常用的应力系数矩阵与 Abaqus 输入的应变系数矩阵可相互换算（见 Piezoelectric analysis 一节）；制造商通常提供前者。
- **Distributed electrical charge / concentrated nodal electrical charge**：两种电激励方式，与施加电势互为对偶。

## 命令与 API

- 静力算例：单个 `CAX4E` 轴对称单元模拟 PZT4 陶瓷圆筒（厚 20 mm，内径 5 mm、外径 25 mm）；step 1 顶面压力，step 2 顶面分布电荷；底面电势为 0，电极由方程约束生成。
- 频率提取：16 个 `CAX4E` 或 4 个 `CAX8E` 网格，提取前 10 阶模态；另含一个无约束 `CPE4E` 单单元测试（温度/场变量相关的压电与介电属性）。
- 瞬态动力学：`C3D8E`（PZT-5H 杆 1×1×10，长度方向 5 个单元），顶面电势 0.014 s 内线性升至 1 V 后保持；`ppzodyn1.inp` 施加电势、`ppzodyn2.inp` 施加集中节点电荷。

## 验证结论

- 静力 step 1：轴向应力等于所加压力的负值（−1.0×10⁶），其余方向应力可忽略；电通量密度两方向均可忽略（符合通量守恒方程）；竖向电势梯度恒定；顶面最大竖向位移 −1.65×10⁻⁷。
- 静力 step 2：施加分布电荷后，电通量密度等于所加电荷密度的负值（−1.0×10⁻³）；模型由平衡考虑应处于无应力状态，结果确认应力可忽略。
- 频率提取：CAX4E 模型最低频率 41.8 kHz，CAX8E 模型 44.6 kHz；模态供后续线性动力学选项（restart）使用；无约束 CPE4E 测试的结果与温度/场变量无关属性的等效模型一致。
- 瞬态：1 V 电势产生 1 V/m 电势梯度；由压电常数估算自由材料电荷密度 = 3.01×10⁻⁸，作用面积 10，静反力电荷约 3.01×10⁻⁷，`ppzodyn1.inp` 结果确认；`ppzodyn2.inp` 改为施加集中电荷 3.01×10⁻⁷，得到顶面电势恰为 1 V——两种激励方式互为验证。

## 常见误区

- **混淆压电系数两种矩阵**：制造商提供的"压电系数矩阵"（应力系数）与 Abaqus 输入的"应变系数"矩阵不同，需按文档换算关系转换。
- **不用方程约束建电极**：电极面电势必须通过方程约束统一，逐点手动赋等值电势易出错。

## 要点速记

1. 压电验证模型固定：PZT4 圆筒（CAX4E）与 PZT-5H 杆（C3D8E）。
2. 用电势激励与电荷激励两种输入互验（ppzodyn1/ppzodyn2）。
3. 频率提取结果供后续线性动力学 restart 使用。
4. 静力载荷下用电通量守恒方程核对电通量密度应为零。
5. 温度/场变量相关材料属性应与等效常属性模型结果一致。

## 关联

- **ch004**：压电单元简单载荷测试（piezoelectric loading）。
- **ch006**：压电单元载荷选项。
- **外部概念**：压电本构方程（应力-电荷形式）、机电耦合系数。
