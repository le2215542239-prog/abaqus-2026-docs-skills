# Chapter 012: Structural Elements / Shear Panel Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Shear Panel Elements、Shear Panel Element Library

## 核心要点
剪切板单元是特殊面单元，模拟薄加强板/壳（如飞机机翼与机身薄蒙皮）：只能沿单元边传递剪力（shear flow），不传法向力、无弯曲刚度。**不应单独使用**，通常与加强桁架或梁单元配合。

## 关键概念
- **仅剪力传递**：四边传递平均剪流 S21、S43、S23、S41，满足 S21·S43 = S23·S41；等效剪流 q² = S21·S43 = S23·S41。
- **小位移+线弹性**：仅位移 DOF；仅用于小位移分析；不含大转动、热应变、材料/单元粘性阻尼效应；只能用线弹性材料。
- **公式基础**：Garvey (1951)。剪应变 γ = q/(Gt)（G 剪切模量、t 厚度）；应变能 E = ½q²A/(Gt)（A 单元面积）；节点不共面时按投影到参考平面计算。
- **法向**：正法向面=SPOS，负法向面=SNEG（接触定义）。

## 单元库
| 单元 | 说明 | Active DOF |
| --- | --- | --- |
| `SHEAR4` | 4 节点剪切板单元（仅 Abaqus/Standard） | 1,2,3 |

- 无附加变量；节点坐标 X,Y,Z；输出：等效剪流（equivalent shear flow）。

## 命令与 API
- `*SHELL GENERAL SECTION`：剪切板截面属性必须用 general shell section 定义并关联区域。
- 可用 distribution 定义空间变厚度（须有默认值）。
- 可在截面定义中直接定义单位面积附加质量（additional mass per unit area）；与 nonstructural mass 的差别：nonstructural mass 计入绕中面的转动惯量，截面附加质量不计。
- 载荷：`*DLOAD`、面载荷 `*DSLOAD`。

## 常见误区
- **单独使用剪切板单元**：无法向/弯曲刚度，必须与桁架/梁加强件共同建模。
- **用于大位移/非线性材料/热载荷**：不支持——大转动、热应变、非弹性均未包含。
- **指望弯曲响应**：无弯曲刚度；需弯曲刚度用壳单元（ch011）。

## 要点速记
1. 蒙皮-骨架结构：蒙皮用 `SHEAR4` 传剪，骨架用梁/桁架。
2. 截面用 `*SHELL GENERAL SECTION`；附加质量直接写截面定义。
3. 仅小位移、线弹性——超限即换壳单元。

## 关联
- **ch011**：壳单元（需弯曲刚度/非线性时）。
- **ch007/ch008**：truss/beam 加强件。
- **外部概念**：Nonstructural Mass Definition、Garvey (1951) 剪切板理论。
