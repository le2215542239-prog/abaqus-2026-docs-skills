# Chapter 019: Analysis Procedures and Techniques / Coupled thermal-electrochemical analysis

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Fully coupled thermal-electrochemical procedures / Modeling a half-cell lithium metal anode battery with multiphysics Butler-Volmer surface loading / Modeling a solid electrolyte and solid-state battery

## 核心要点

本章验证 Abaqus/Standard 全耦合热-电化学分析：锂离子电池充放电仿真（Newman 多孔电极理论）、锂金属负极半电池（Butler-Volmer 表面载荷）与固态电解质电池。用于确认电池模型的电压-容量曲线与文献/实验吻合。

## 关键概念

- **Fully coupled thermal-electrochemical procedure**：求解锂离子在电解液与电极中的扩散及电荷转移过程（3D porous electrode theory Newman formulation），并考虑热损失、温度演化与温度相关材料属性。
- **Newman porous electrode theory**：三维多孔电极理论公式，描述电极/电解液中离子输运与电荷转移。
- **Butler-Volmer surface interaction load**：描述固态电极与隔膜界面电荷转移的表面相互作用载荷，用 `*MULTIPHYSICS LOAD` 施加。
- **QEC3D8 / QEC3D8R / QEC3D6 / QEC3D4**：支持热-电化学自由度的耦合单元。
- **Arrhenius-type temperature dependence**：若干属性的 Arrhenius 型温度依赖。
- **C rate**：充放电倍率（0.25C–5C 放电、1C 充电等）。

## 命令与 API

- 单元： pouch cell 用 `QEC3D8` / `QEC3D8R`；固态电池用 `QEC3D8` / `QEC3D6` / `QEC3D4`。
- 输入：用 `*MULTIPHYSICS LOAD` 定义 Butler-Volmer 表面载荷的半电池模型输入文件。
- 网格均为准一维设置：面内仅 1 个单元，厚度方向分层（活性电极 25 单元、隔膜 11 单元等）。

## 验证结论

- **Kokam 7.5 Ah pouch cell**（对照 Ecker et al. 2015 Part I/II）：电极堆总尺寸 0.101 × 0.085 × 0.000147 m；负极石墨、正极 Li(Ni0.4Co0.6)O2；25°C 环境下 0.25C/1C/3C/5C 放电与 1C 充电的电压-容量曲线与实验良好吻合；带 swelling 的充电分析中 swelling 表的选择不影响 1C 充电电压曲线。
- **锂金属负极半电池**（对照 Donnelly 硕士论文）：固态锂负极 + LCO 多孔正极；网格 44 个 QEC3D8/QEC3D8R（负极厚度 1、多孔正极 25、隔膜 18）；0.01C/1C/2C 充电曲线与论文结果吻合。
- **固态电解质电池**（对照 Tian et al.）：纳米级尺寸——隔膜 1500 nm、正极 1820 nm；仅 3 个单元（QEC3D8/QEC3D6/QEC3D4）；负极-隔膜与正极-隔膜界面电荷转移用 Butler-Volmer 表面载荷；正极中锂浓度用扩散过程建模；1C 放电曲线与文献吻合。

## 常见误区

- **把模型建成三维**：这些验证算例本质上是一维问题，面内只用 1 个单元即可，过多面内单元浪费计算。
- **忽略温度依赖**：所有算例都计入热效应与 Arrhenius 温度依赖，纯等温假设会失去验证意义。

## 要点速记

1. 电池仿真选用 QEC3D 系列热-电化学自由度单元。
2. 界面电荷转移用 Butler-Volmer 表面相互作用 + `*MULTIPHYSICS LOAD`。
3. 验证基准为实验/文献的电压-容量（或电压-时间）曲线。
4. 多 C rate 扫描（0.25C–5C）是检验模型鲁棒性的标准做法。
5. 固态电池界面在纳米尺度建模，注意单位一致性。

## 关联

- **ch013**：热物性（导热、比热）输入；温度依赖属性。
- **ch018**：电磁/电化学同为电相关场分析。
- **外部概念**：Newman 电池模型、Arrhenius 方程、固态电池界面阻抗。
