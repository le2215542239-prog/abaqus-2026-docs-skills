# Chapter 013: Material Verification / Thermal properties

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Field-variable-dependent conductivity、Conductivity and specific heat、Gap conductance、Piezoresistivity properties: Piezoresistive effect

## 核心要点

本章验证材料热性能：场变量相关导热率、导热率与比热、界面 gap conductance、压阻效应。设置温度/场变量相关热属性或热-电耦合分析前查本章。

## 关键概念

- **Field-variable-dependent properties**：材料属性（导热率、比热）随预定义场变量（FV）变化，FV 随分析历程变化。
- **Gap conductance**：接触界面导热，随 gap clearance、预定义场变量等在求解过程中变化。
- **Piezoresistive effect**：压阻效应——电阻率随应力变化，用 steady-state thermal-electrical-structural 耦合分析考核。
- **Explicit 稳态逼近法**：Explicit 无稳态传热程序，用足够长的瞬态分析逼近稳态（本章惯例：总时长按问题选定，如 1.40×10⁶ 或 6）。

## 各组算例要点

### 场变量相关导热率（一维稳态）
- **模型**：三段热杆串联——Element 1（长 1.0、面积 3.0、k=150.0）+ Element 2（长 2.0、面积 3.0、k 随场变量变化）+ Element 3（长 3.0、面积 3.0、k=150.0）；场变量在 4 个增量内线性变化。
- **程序**：Standard 稳态（coupled temperature-displacement 与纯热单元两组）；Explicit 用 CPE4RT 瞬态（总时长 1.40×10⁶）。
- **边界**：T1=1000.0、T4=0.0。
- **验证结论**：杆中段两端节点（2、3）温度与精确解一致。

### 导热率与比热（瞬态）
- **模型**：DC1D3 热链（Standard）/ CPE4RT（Explicit），另测 CPE4T、CPEG4T；一端温度固定，另一端施加热流。
- **考核**：conductivity 与 specific heat 均随 FV 变化，FV 随时间改变；总时长 6。
- **验证结论**：节点温度确认热属性确实按 FV 取值（温度由这些参数算出，故参数实现正确）。

### Gap conductance（CPEG4T/C3D8RT/DC3D8/DC3D10/DCC3D8/SC8RT/S4RT）
- **模型**：均匀一维热流，generalized plane strain（仅 Standard）与三维单元；Standard 稳态、Explicit 瞬态逼近稳态。
- **考核**：gap clearance、预定义场变量等值在求解中变化，进而改变界面导热率与解。
- **验证结论**：结果与精确解一致。

### 压阻效应（Q3D8/QAX4，Standard）
- **模型**：轴对称与三维单元的一维电流流动。
- **程序**：steady-state thermal-electrical-structural 耦合分析。
- **验证结论**：结果与精确解一致。

## 常见误区

- **Explicit 直接求稳态**：Explicit 只有瞬态，须用长时模拟并确认达到稳态（文档给出参考时长）。
- **场变量只加在材料定义忘了预定义场**：FV 必须通过预定义场给定并随历程变化，否则属性取初值。
- **gap conductance 当常数验证**：其考核点正在于随 clearance/FV 变化，静态值验证不充分。

## 要点速记

1. 热属性随 FV 变化的验证判据：节点温度与精确解一致即反推属性实现正确。
2. 三段杆模型是场变量相关导热率的标准基准（k=150 夹 FV 相关段）。
3. Explicit 热验证统一用"长瞬态逼近稳态"。
4. 压阻效应用 Q3D8/QAX4 做一维电流 steady-state thermal-electrical-structural 验证。

## 关联

- **ch012**：热膨胀与固化建模（同属热相关材料行为）。
- **ch006**：热单元/热电单元载荷选项验证。
- **ch007**：热/热电单元 patch test。
- **外部概念**：接触热导（gap conductance）、Joule heating。
