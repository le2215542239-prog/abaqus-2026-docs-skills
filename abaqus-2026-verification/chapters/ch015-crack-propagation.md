# Chapter 015: Analysis Procedures and Techniques / Crack propagation

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Crack propagation analysis、Propagation of hydraulically driven fracture、Hydraulically driven branching fracture、Modeling slurry transport and placement in hydraulically driven fracture

## 核心要点

本章验证裂纹扩展技术：基于接触脱粘的三种判据（临界应力/裂纹长度-时间/COD）一致性、孔隙压力 cohesive 单元水力压裂、分支裂缝、以及 XFEM/cohesive 的浆液（proppant）输运。做断裂或水力压裂模拟前查本章。

## 各组算例要点

### 单裂纹尖端扩展——单边缺口板（CPE4/CPE8，Standard）
- **模型**：对称半模型，2×6 CPE4 网格；下排单元底面为部分粘接接触对的从面，主面为沿对称面的解析刚面；远离对称面两节点施加非零位移。
- **数据自举法**：pdebnods.inp（临界应力判据，评判距离取 0）先算，其脱粘时间与位置用于 pdebcrgr.inp 的 crack length vs time 数据，裂纹尖端后方张开位移用于 pdebcods.inp 的 COD 判据，尖端前方应力用于 pdebnodsd.inp（评判距离逐步变化），pdebchck.inp 不用接触而用 `*BOUNDARY, OP=NEW` 多步模拟脱粘做交叉核对。
- **变体**：`...2.inp` 全网格版本；`...nlg.inp` 有限变形+有限滑移版本；`...8.inp` 二阶单元版本。
- **验证结论**：三种判据的脱粘时间、脱粘时应力余量、单元应力应变在对应增量上完全相同；nlg 版本结果互洽。

### 水力驱动裂缝扩展（COH2D4P/COH3D8P，Standard）
- **模型**：半圆板平面应变，中间插入一层孔隙压力 cohesive 单元；两步瞬态土体固结分析。
- **载荷**：Step 1 缝口（cohesive 层左端）流量线性增加后保持恒定；Step 2 停止注入，缝内累积孔隙压力向介质泄放。同一问题另用一层三维单元建模。
- **验证结论**：Step 1 稳定扩展、缝内压力渐增；Step 2 裂缝最终闭合（提取文本截断，结论以此为准）。

### 水力驱动分支裂缝（COD2D4P，Standard）
- **考核功能**：crack branching + 流体从 Darcy 流到 Poiseuille 流的转变。
- **模型**：三条 cohesive 分支——一条竖直（水力注入驱动的新生裂缝）与两条水平（预存裂缝，材料强度削弱表示）；全域施加围压；cohesive 区顶/底面指定带摩擦接触，研究摩擦对裂缝进入预存裂缝的影响。
- **验证结论**：结果与 Zhang and Jeffrey (2006) 一致。

### 水力压裂中的浆液输运与铺置（COD2D4C/COD3D8C/CPE4P/C3D8P，Standard）
- **考核功能**：XFEM 与 cohesive 两种途径模拟含 proppant 浆液的输运与铺置。
- **模型**：20 m × 2.5 m × 1 m 矩形块。两个子试验：
  - **Slot test**：缝槽 1 m 长、0.2 m 高、0.5 mm 宽；注入速率 0.0004 m³/h。
  - **Hydraulic fracture test**：试件一端预设小初始裂缝；两步——geostatic 步建立初始平衡，再注入 proppant 浓度 0.6 的浆液、速率 50 m³/h 模拟压裂。
- **验证结论**：与同类的已发表研究对照（提取文本截断）。

## 关键概念

- **三种脱粘判据**：critical stress（可指定尖端前方评判距离）、crack length vs time、COD criterion——同一物理扩展必须给出相同结果，这是本章核心验证思想。
- **Pore pressure cohesive elements**（COH…P / COD…P）：带孔隙压力自由度的粘聚单元，模拟缝内流体压力驱动扩展。
- **Darcy→Poiseuille 流态转变**：缝内流体从渗流转变为缝流，是分支裂缝算例的考核点之一。
- **Proppant concentration**：浆液中支撑剂浓度（0.6），COD…C 单元支持输运模拟。

## 常见误区

- **三种判据结果不同时怀疑程序错误**：判据数据必须自洽（文档用同一模型的输出互喂数据），数据不自洽才会结果不同。
- **忽略评判距离参数**：critical stress 判据的评判距离（0 或变化）显著影响结果，pdebnodsd.inp 专门验证。
- **水力压裂忘做 geostatic 初始平衡**：先建立地应力平衡再注入，否则扩展路径错误。

## 要点速记

1. 接触脱粘裂纹扩展三判据须给出一致结果；基准是 pdebnods/pdebcrgr/pdebcods 文件族。
2. 交叉核对技巧：用 `*BOUNDARY, OP=NEW` 多步模拟等效脱粘（pdebchck.inp）。
3. 水力压裂用 COH…P/COD…P 孔隙压力 cohesive 单元 + 固结分析。
4. 分支裂缝模型：削弱预存分支强度 + 围压 + 摩擦接触。
5. 浆液输运基准：slot test（0.0004 m³/h）与 fracture test（浓度 0.6、50 m³/h）。

## 关联

- **ch005**：cohesive 单元本构响应验证（ts/co/gk）。
- **ch009**：line spring 表面裂纹单元。
- **ch012**：混凝土脆性开裂模型。
- **外部概念**：XFEM、Zhang & Jeffrey (2006) 水力分支裂缝、proppant 输运。
