# Chapter 29: Postprocessing of Abaqus Results / Postprocessing examples

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Joining data from multiple results files and converting file format: FJOIN；Calculation of principal stresses and strains and their directions: FPRIN；Creation of a perturbed mesh from original coordinate data and eigenvectors: FPERT；Output radiation view factors and facet areas: FRAD；Creation of a data file to facilitate the postprocessing of elbow element results: FELBOW；Visualizing beam outputs with actual beam cross-section representation for contact；Translating Abaqus data to modal neutral file format for analysis in MSC.ADAMS

## 核心要点

本章给出一批 .fil 结果文件 Fortran 后处理程序（FJOIN/FPRIN/FPERT/FRAD/FELBOW）与两个可视化/接口例题（梁真实截面渲染、MSC.ADAMS modal neutral file 导出）。需要批量二次开发处理结果文件或对接多体软件时查阅。

## 关键概念

- **FJOIN**：拼接多个结果文件并转换格式；输入文件须改名为统一根名 + 单元号扩展名（如 fjoinxxx.002），输出为 fjoinxxx.fin；逐文件提示 NRU、单元号、格式（1=ASCII/2=binary），处理完打印 `END OF FILE #n`。
- **FPRIN**：从结果文件读积分点与节点平均应力/应变，调 Abaqus 工具例程 `SPRIND` 计算主值与主方向；默认假定输入为 .fil 扩展名（Fortran unit 8）。
- **FPERT**：读特征值屈曲分析结果（原始坐标 + 各阶特征向量），按 x_new = x_orig + Σᵢ φᵢ·ψᵢ 生成含几何缺陷的扰动网格（写入 fpert002.015 供 Riks 后屈曲分析读入）；ψᵢ 通常取壳厚等几何参数的分数。
- **FRAD**：输出辐射视角系数与 facet 面积；逐记录经 `DBFILE` 读取，按记录键（record key，记录第二项）识别——1922/2000 写标题与步/增量号，1605/1606/1607/1609 为辐射数据；可用 `LSTEPA`/`LINCA` 限定步与增量。
- **FELBOW**：elbow 单元后处理三模式——沿单元线变量分布、绕单管周向变量分布、截面椭圆化（ovalization）；生成 ASCII X–Y 数据供 CAE 读入；模式 2/3 要求结果文件中含积分点坐标（COORD）。
- **梁真实截面渲染**：接触分析自动生成的表面单元 vs 后处理 beam rendering 各有优劣：表面单元角部细节好、看 CPRESS 必须用它；应力/应变等单元结果只能在 beam rendering 上看；两者同显会互相遮挡。
- **abaqus adams 转换器**：把 SIM 数据库中的子结构（固定界面振动模态 + 约束模态）转成 MSC.ADAMS/Flex 的 modal neutral file (.mnf)；每个柔性体需单独生成一个 .mnf。

## 命令与 API

| 工具 | 命令 / 例程 |
| --- | --- |
| FJOIN | `abaqus fjoin`，交互式提示 |
| 主值计算 | `SPRIND`（应力/应变不变量、主值主方向、张量旋转） |
| 记录读取 | `DBFILE`；初始化 `INITPF` + `DBRNU` |
| ADAMS 导出 | `abaqus job=adams_ex1` → `abaqus adams`（SIM→.mnf）；`abaqus fetch job=adams_ex2` |
| 子结构生成 | 特征频率步 + substructure generation 步（flexible body），刚度/质量矩阵写入 SIM（单元集 PROP1） |
| MPC 连接 | 实体单元模型用 BEAM 型 MPC 连 hinge 孔面节点到中心线附加节点（传力+力矩）；梁单元模型自由度齐全无需 MPC |

## 代码示例

```text
abaqus fetch job=adams_ex2
abaqus job=adams_ex2          ! 特征频率 + 子结构生成
abaqus adams ...              ! SIM 数据库 → modal neutral file (.mnf)
```
- **说明**：实体模型 642 个 `C3D10`（1368 节点）+ 2 个 BEAM MPC；梁模型仅 10 个 `B31`。两者各取 20 阶固定界面模态 + 12 约束模态共 32 阶；等效模态基前 6 阶频率近似为零（刚体），Abaqus 侧成本差异大但 ADAMS 侧成本相当。

## 参考表

| 程序 | 输入 | 输出 | 典型用途 |
| --- | --- | --- | --- |
| FJOIN | 多个 .fil（根名+单元号扩展） | 合并 .fin（可换格式） | 分段结果合并、ASCII↔binary 转换 |
| FPRIN | .fil（unit 8） | 主应力/应变及方向 | 验证 FJOIN 拼接、自定义主值输出 |
| FPERT | 屈曲分析 .fil | 扰动节点坐标文件 | 后屈曲（Riks）初始缺陷引入 |
| FRAD | 辐射分析 .fil | vfout 视角系数/面积 | 腔体辐射设置核查 |
| FELBOW | elbow 单元 .fil | X–Y ASCII | 弯管变量沿线/周向分布、椭圆化 |

## 常见误区

- **FJOIN 文件不改名**：输入文件必须改成同一根名加单元号扩展名（.002/.003/...），否则找不到文件。
- **FPRIN 扩展名不匹配**：程序默认读 .fil（unit 8），FJOIN 产出的 .fin 必须先改扩展名。
- **FELBOW 忘写 COORD**：模式 2/3 需要积分点坐标，分析时未请求 COORD 输出则无法运行。
- **缺陷幅值过大**：FPERT 中 ψᵢ 应取几何参数的小分数，过大缺陷会扭曲屈曲载荷评估。
- **梁上看 CPRESS**：接触压力属于表面单元，beam rendering 视图下会报"变量不可用"诊断。

## 要点速记

1. 多段结果合并与格式转换用 FJOIN；主值主方向用 FPRIN+SPRIND。
2. 后屈曲缺陷网格用 FPERT：坐标 + Σψᵢφᵢ。
3. 辐射视角系数核查用 FRAD 的记录键过滤（1605–1609）。
4. elbow 单元沿线/周向/椭圆化可视化用 FELBOW，提前请求 COORD。
5. 接触结果看表面单元视图，单元应力应变看 beam rendering 视图。
6. 对接 MSC.ADAMS：子结构生成 → `abaqus adams` → .mnf，一柔性体一文件。

## 关联

- **ch028**：后处理程序初始化框架（ARRAY/JRRAY、INITPF/DBRNU）。
- **ch004**：屈曲与后屈曲分析（FPERT 的下游应用）。
- **ch014**：机构分析（ADAMS 多体对接的另一入口）。
- **外部概念**：MSC.ADAMS/Flex 模态中性文件、Craig-Bampton 固定界面模态综合。
