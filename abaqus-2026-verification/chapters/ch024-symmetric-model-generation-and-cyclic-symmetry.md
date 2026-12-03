# Chapter 024: Analysis Procedures and Techniques / Symmetric model generation and analysis of cyclic symmetry models

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Symmetric model generation and results transfer / Analysis of cyclic symmetric models

## 核心要点

本章验证两项对称建模技术：(1) symmetric model generation——把轴对称网格截面绕对称轴旋转生成 360° 三维模型，并用 symmetric results transfer 把轴对称分析结果作为初始条件传入；(2) cyclic symmetry（循环对称）模型的分析，与 360° 全模型对照验证。用于缩减旋转/周期结构模型的建模与计算成本。

## 关键概念

- **Symmetric model generation (revolve)**：将轴对称截面网格绕对称轴旋转生成全 360° 三维模型。
- **Symmetric results transfer**：把轴对称分析结果读入生成的三维模型作为初始条件。
- **Cyclic symmetric model**：只建一个扇区（segment），扇区边界用循环对称约束；文件名约定 `..._nn_...` 为扇区模型、`..._360_...` 为对应全模型。
- **Nodal diameter**：循环对称模态的节径数，频率提取与稳态动力分析按 0/1/2 节径分别验证。
- **Mismatched mesh**：扇区两侧主/从面网格不一致时的循环对称热传导（element-type / node-type secondary surface 均测试）。

## 命令与 API

- symmetric model generation 测试单元：轴对称连续体 CAX3/4/6/8 及 H/I/R 变体、CGAX 系（带 twist）、CAX_T 热-位移耦合系、DCAX4；壳/膜 SAX1/2、MAX1/2、MGAX1/2、DSAX1/2；嵌入连续体的表面单元 SFMAX1/2、SFMGAX1/2（三维侧对应 SFM3D4R/SFM3D8R）。
- 材料基准：E=1×10⁴, ν=0.3；hybrid 超弹性 C10=1.9×10³, D11=2.4×10⁻⁴；rebar E=1×10⁶, ν=0.3。
- 加载：连续体模型刚性体参考节点沿负轴向指定位移 0.1；生成 360° 模型后以 symmetric results transfer 读入轴对称结果。isoparametric、skew、single rebar 均验证；三角/楔形单元不验 rebar。
- cyclic symmetry 测试的 option 组合：`CLOAD`、`DLOAD`、`DSLOAD`、`MPC`、`TRANSFORM`、`VISCO` 预加载、`SUBMODEL`（含 TYPE=SURFACE）、`MODEL CHANGE`、solution mapping/rezone（`..._basis.inp` → `..._rezone.inp`）、多频率提取步与 restart。
- 热载荷全覆盖：FILM、CFILM、SFILM、CFLUX、DFLUX、DSFLUX、RADIATE、CRADIATE、SRADIATE。
- 对称轴方向变体：平行于 X/Y/Z 轴、单节点端部、以及 X/Y/Z 线性组合的任意轴（`..._heat_XYZ.inp`）。

## 验证结论

- symmetric model generation：生成的三维模型正确，轴对称结果正确传送到三维模型（位移场、rebar 等均一致）。
- cyclic symmetry：所有扇区模型的频率提取、模态稳态动力（一/二节径）、静力非线性、瞬态/稳态/非线性热传导结果均与对应 360° 全模型一致（页面结论性文字在提取文本中缺失，此结论依据全模型对照的测试设计与输入文件命名恢复，详见"提取异常"）。

## 常见误区

- **三角/楔形单元加 rebar**：symmetric model generation 中三角与楔形单元不验证 rebar，不要假设支持。
- **忽略网格不匹配处理**：扇区两侧网格不同时须明确主/从面类型（element-type 或 node-type secondary surface）。

## 要点速记

1. 旋转对称结构先用轴对称模型预分析，再 revolve 成 360° 并传送结果，省去三维预加载计算。
2. 循环对称扇区模型必须与 360° 全模型对照验证频率与响应。
3. 节径（nodal diameter）是循环对称模态分析的关键参数，逐节径验证。
4. 对称轴不必沿坐标轴，可为任意方向（线性组合轴已验证）。
5. MPC、TRANSFORM、SUBMODEL、MODEL CHANGE 均可与循环对称联用。

## 关联

- **ch021**：循环对称与 SUBMODEL 联用已在本章验证。
- **ch023**：循环对称与 MODEL CHANGE 联用。
- **外部概念**：旋转周期结构（叶轮、电机）扇区建模、Campbell 图。

## 提取异常

- `simaver-c-cyclicsymmodel.htm` 的提取区间（5709–5984）只有输入文件清单，Problem description / Results and discussion 正文缺失；上述"验证结论"中该页的表述依据文件命名约定恢复，未逐字引用原文。
- `simaver-c-symmodelgen.htm` 提取区间的绝大部分为输入文件列表，正文描述完整保留。
