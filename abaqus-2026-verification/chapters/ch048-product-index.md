# Chapter 048: Product Index

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus/Standard；Abaqus/Explicit；Abaqus/CAE；Abaqus/AMS；Abaqus/Aqua；Abaqus/Design

## 核心要点
本章是整本 Verification Guide 的"按产品索引"：每个产品（Standard、Explicit、CAE、AMS、Aqua、Design）列出指南中适用于该产品的验证算例主题。当需要回答"某个功能在哪个求解器/产品下被验证过"时从这里反查。

## 关键概念
- **产品索引的用途**：正向章节按功能组织，产品索引按适用产品反查；同一算例可同时出现在多个产品下（如 connector 验证、co-simulation 同时属 Standard 与 Explicit）。
- **Abaqus/Standard**：索引最大，覆盖几乎全部章节——单元载荷与 patch tests、材料（弹性/粘弹/塑性/损伤/混凝土/热膨胀）、声学与冲击、connector、动力学子类、裂纹与水力致裂、热-电化学、增材制造、子结构、子模型、循环对称、结果传递、用户子程序（U 系列）、杂项建模/输出选项等。
- **Abaqus/Explicit**：Aqua 分析、CONWEP 爆炸载荷、connector 验证、co-simulation、动态分析、Explicit 单元载荷验证、cohesive 载荷、耦合温度-位移单元、分布牵引/边载荷、meshed beam cross-sections、杂项输出、CEL 旋转水盘、对称模型生成、用户子程序（VU 系列及 UANISOHYPER_INV/VUANISOHYPER_INV、UTEMP/VUTEMP 等）。
- **Abaqus/CAE**：仅 Pressurized thick-walled cylinder（自适应网格/误差指示器相关算例）。
- **Abaqus/AMS**：仅 Steady-state dynamics with nondiagonal damping using the AMS eigensolver。
- **Abaqus/Aqua**：Aqua load cases、Elastic-plastic joint elements、Jack-up foundation analysis、VWAVE。
- **Abaqus/Design**：全部六个 design sensitivity analysis 主题（controls、contact、continuum elements、elastic materials、special-purpose elements、structural elements）。

## 命令与 API
本章无命令；产品 ↔ 章节映射（本 skill 章节编号）：

| 产品 | 对应章节 |
|---|---|
| Abaqus/Standard | 几乎全部：ch002–ch047（单元、材料、过程、约束、相互作用、子程序、杂项） |
| Abaqus/Explicit | ch004–ch006（部分）、ch008、ch014、ch022、ch024、ch028、ch030、ch033（CEL/SPH 等）、ch037、ch038（部分）、ch044–ch045（V 系列子程序）、ch046（部分） |
| Abaqus/CAE | ch031（Pressurized thick-walled cylinder） |
| Abaqus/AMS | ch033（AMS nondiagonal damping SSD） |
| Abaqus/Aqua | ch025（Aqua load cases、jack-up、EP joints）、ch045（VWAVE） |
| Abaqus/Design | ch026（Direct design sensitivity analysis 全部主题） |

## 常见误区
- **以为产品索引是互斥划分**：不是；多产品共有的算例会重复列出。
- **在索引中找不到某功能就断定不支持**：索引只列"本指南中有验证算例"的主题，不等于产品功能全集。
- **混淆 Abaqus/AMS 与 Abaqus/Standard 的 AMS eigensolver**：AMS 索引只列非对角阻尼 SSD 一条；AMS eigensolver 的其余验证（ch033 频率提取）归在 Standard 下。

## 要点速记
1. 反查功能归属时先按产品索引定位，再回正向章节读详情。
2. Standard 索引覆盖最广；Explicit 索引聚焦动力、接触、CEL/SPH 与 VU 子程序。
3. CAE/AMS/Aqua/Design 四个小索引可直接记住：CAE→自适应圆柱；AMS→非对角阻尼 SSD；Aqua→海洋载荷+VWAVE；Design→DSA 六主题。
4. 新增验证算例时同步更新对应产品索引页。

## 关联
- **ch001**：前言与更新说明（全书导航）
- **ch026 / ch027**：Design sensitivity analysis（Design 产品索引内容）
- **ch025**：Abaqus/Aqua analysis
- **ch033**：AMS eigensolver 算例
- **外部概念**：SIMULIA 产品线划分（Standard/Explicit/CFD/电磁等）
