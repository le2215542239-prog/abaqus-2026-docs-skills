# Chapter 005: File Output Format

> 来源：Abaqus Output Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About the Results File

## 核心要点
本章是 results file（job-name.fil）内容的总入口页：说明哪些类型的输出可以写入 results file，以及它与 part/assembly 编号体系的关系。详细记录格式见 ch006。

## 关键概念
- **results file（.fil）**：供外部后处理器读取的顺序文件（二进制或 ASCII），Standard 直接写、Explicit 由 .sel 转换。
- **内部编号**：results file 不按 part 组织；assembly 模型中写入的是 Abaqus 内部全局节点/单元号，用户编号与内部编号的映射表打印在 data 文件中。
- **可写入的输出类型**：element、nodal、energy、modal、contact surface、section 输出；element matrix 输出；substructure matrix 输出（recovery matrix、reduced stiffness、mass matrix、load case vectors、gravity vectors）；cavity radiation view factor 矩阵。

## 命令与 API
本章为概念性页面，无独立命令；相关入口：
- 请求各类输出到 .fil：`*EL FILE`、`*NODE FILE`、`*ENERGY FILE`、`*MODAL FILE`、`*CONTACT FILE`、`*SECTION FILE` 等 keyword（详见 ch001 与各输出类型章节）。
- 读取 .fil 的编程接口见 ch006 的 "Accessing the Results File Information" 与 "Utility Routines for Accessing the Results File"。

## 参考表
**可写入 results file 的输出类型一览：**

| 输出类型 | 说明 | 详细定义 |
| --- | --- | --- |
| element / nodal / energy / modal / contact surface / section output | 常规结果输出 | Output to the Data and Results Files（ch001） |
| element matrix output | 单元刚度/质量矩阵（Abaqus/Standard） | Element Matrix Output in Abaqus/Standard |
| substructure matrix output | 子结构缩聚矩阵与载荷向量 | Writing the Recovery Matrix, Reduced Stiffness Matrix, ... |
| cavity radiation view factor matrices | 空腔辐射角系数矩阵 | Writing the View Factor Matrices to the Results File |

## 常见误区
- **在 results file 中按 part 实例查找节点号**：不行；.fil 只含内部全局编号，须借助 .dat 中的编号映射表对应回用户编号。
- **以为 set/surface 名原样出现**：实际以 assembly 与 part instance 名加下划线前缀（如 `Assembly_Part1-1_setname`）形式出现。

## 要点速记
1. results file 是顺序文件，二进制（默认）或 ASCII（跨平台用 ascfil 转换）。
2. .fil 无 part/assembly 记录，编号一律为内部全局号。
3. 编号映射在 .dat 文件中，不在 .fil 中。
4. 除常规场量外，单元矩阵、子结构矩阵、辐射角系数矩阵也走 .fil。
5. 记录级格式（record key）定义见 ch006。

## 关联
- **ch001**：About Output 中 results file 的格式、精度与 ASCII 编码规则。
- **ch006**：Results File Output Format——逐记录 key 的格式定义与读取例程。
- **外部概念**：Assembly Definition；ascfil 转换设施。
