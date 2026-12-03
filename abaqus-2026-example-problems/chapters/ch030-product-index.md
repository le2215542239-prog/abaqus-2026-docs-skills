# Chapter 30: Product Index

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus/Standard；Abaqus/Explicit；Abaqus/CAE；Abaqus/Viewer；Abaqus/AMS；Abaqus/Aqua；Abaqus/Design

## 核心要点

本章是按产品（求解器/模块）组织的例题索引：每个产品页列出本指南中适用于该产品的例题主题。用于反查"某产品能做什么类型的例题"，或选定求解器后找参考算例。

## 关键概念（各产品定位）

- **Abaqus/Standard**：隐式通用求解器——静力/准静态、屈曲、固结、热-应力、声学稳态、DSA、优化、子结构、增材/固化工艺等，覆盖面最广。
- **Abaqus/Explicit**：显式动力求解器——冲击/碰撞、UNDEX/CONWEP 爆轰、成形（轧制/锻/挤压）、气囊/安全带、DEM 颗粒、Eulerian 水滴/晃动等短时大变形问题。
- **Abaqus/CAE**：前后处理环境——惯性摩擦焊建模、锥形裂纹 contour integral、反应堆容器自适应重网格、壳-实体子模型、优化与 sizing 任务等依赖 CAE 功能的例题。
- **Abaqus/Viewer**：可视化——游艇船体 composite layup 例题。
- **Abaqus/AMS**：自动多级子结构——白车身（body-in-white）稳态动力学例题。
- **Abaqus/Aqua**：海洋工程——jack-up 基础、立管动力学。
- **Abaqus/Design**：设计灵敏度——轮胎、复合材料离心机、橡胶衬套、雨刮 DSA 例题。

## 参考表（产品 → 例题分布摘要）

| 产品 | 例题覆盖方向 | 本章对应章节 |
| --- | --- | --- |
| Abaqus/Standard | 静力/准静态（ch2/3）、屈曲塌陷（ch4）、成形（ch5 部分）、断裂（ch6）、导入（ch7）、机构（ch14）、电池（ch15）、压电/热电（ch16）、热-应力（ch17）、AM（ch19）、固化（ch20）、扩散（ch21）、岩土（ch22）、声学频域（ch23 部分）、Aqua（ch24）、优化（ch25/26）、DSA（ch27）、后处理（ch28/29） | 几乎全册 |
| Abaqus/Explicit | 冲击/动力（ch8）、Eulerian/协同（ch10）、气囊（ch13）、成形 ALE（ch5 部分）、断裂脱粘（ch6 部分）、UNDEX/CONWEP（ch23 部分）、DEM（ch18） | 短时非线性为主 |
| Abaqus/CAE | 惯性摩擦焊（ch5）、锥形裂纹（ch6）、反应堆容器（ch17）、壳-实体子模型（ch2）、拓扑/形状/bead 优化（ch25）、sizing（ch26） | 依赖 CAE 功能 |
| Abaqus/Viewer | 游艇船体 layup（ch2） | 可视化 |
| Abaqus/AMS | 白车身稳态动力学（ch9） | 子结构加速 |
| Abaqus/Aqua | jack-up、riser（ch24） | 海工 |
| Abaqus/Design | 轮胎/离心机/衬套/雨刮 DSA（ch27）、泡沫压痕（ch2） | 灵敏度 |

## 常见误区

- **按产品页找不到例题就放弃**：许多例题同时适用 Standard 与 Explicit（如消声器、刹车盘、成形），应两页都查。
- **以为索引即教程**：产品索引只列主题清单，具体建模细节要回到对应章节页面。

## 要点速记

1. 选定求解器后先查本索引圈定可用例题范围。
2. 同一物理问题（如刹车盘）常有 Standard 与 Explicit 双版本，注意对照。
3. CAE 依赖型功能（自适应重网格、优化任务）只在 CAE 产品页出现。

## 关联

- **ch001–ch029**：本索引指向的全部章节。
- **外部概念**：Abaqus 产品家族（Standard/Explicit/CFD/CAE/Viewer/AMS/Aqua/Design/fe-safe/Tosca/Isight）。

## 提取异常说明

- 各产品索引页本身是纯链接列表，无正文叙述；本章节文件据此整理为产品定位与分布摘要，未编造页面中不存在的细节。
