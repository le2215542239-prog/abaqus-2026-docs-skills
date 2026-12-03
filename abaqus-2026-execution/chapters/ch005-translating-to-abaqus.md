# Chapter 005: Execution Procedures / Translating Nastran Data to Abaqus Files

> 来源：Abaqus Execution Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：fromnastran（.bdf/DMIG/Output2）、fromansys、frompamcrash、fromradioss、fromdyna、toZAERO、fromsimpack、moldflow

## 核心要点
汇总把 Nastran、ANSYS、PAM-CRASH、RADIOSS、LS-DYNA、Simpack、Moldflow 数据转换为 Abaqus 输入/矩阵文件的翻译器命令。把其他求解器模型迁入 Abaqus 时查本章；反向输出见 ch006。

## 关键概念
- **partial input file**：多数翻译器（PAM-CRASH、RADIOSS、Moldflow、Nastran）只生成模型数据，history 数据（步、载荷、输出请求）需手工补齐；`fromdyna` 会同时生成模型与 history 数据但输出变量用预选集合。
- **job-name.log**：所有翻译器把跳过/未转换的条目与单元重编号记入日志，转换后必须检查。
- **PART → element set**：PAM-CRASH/RADIOSS/LS-DYNA 翻译按 PART ID 分组单元集；同组必须同材料同截面，不同属性要给不同 PART ID。
- **DMIG / SIM**：Nastran 矩阵数据（DMIG）可经 `dmig2sim` 或 Output2 二进制转成 Abaqus 二进制 SIM 文件；Simpack FBI 文件经 `fromsimpack` 转 SIM 矩阵数据。
- **universal file**：Abaqus↔ZAERO 交换格式，含数据集 2411（节点/坐标）、2414（质量归一化模态）、2420（全局坐标系）、2453/2453b（文本/二进制质量矩阵）；文本为默认且是 ZAERO 唯一支持的格式。

## 命令与 API

```text
abaqus fromnastran job=名 [input=文件]
    [wtmass_fixup={OFF|ON}] [loadcases={OFF|ON}]
    [pbar_zero_reset=小实数] [surface_based_coupling={OFF|ON}]
    [beam_offset_coupling={OFF|ON}] [beam_orientation_vector={OFF|ON}]
    [cbar=2节点梁(默认B31)] [cquad4=4节点壳(默认S4R)]
    [chexa=8节点体(默认C3D8I)] [cpyram=5节点锥(默认C3D5)]
    [ctetra=10节点四面体(默认C3D10)] [cshear={UEL|SHEAR4}]
    [plotel={OFF|ON}] [cdh_weld={OFF|RIGID|COMPLIANT}]
    [dmig2sim={GENERIC|SUBSTRUCTURE}]
    [op2file1=矩阵op2] [op2file2=坐标op2] [op2target={INPUT|GENERIC|SUBSTRUCTURE}]

abaqus fromansys   job=名 [input=cdb文件]          # .cdb 须由 CDWRITE,,,jobname,cdb 生成
abaqus frompamcrash job=名 input=文件(带扩展名)
    [pLinkConnectors={ON|OFF}] [splitAirbagElements={ON|OFF}] [autoKJoinStops={OFF|ON}]
abaqus fromradioss job=名 [input=文件]             # RADIOSS 4.4/5.1 block 格式，支持 #include
abaqus fromdyna    job=名 [input=文件] [splitFile={OFF|ON}] [i10={OFF|ON}]
abaqus tozaero     ...（universal file 输出；mode 控制文本/二进制）
abaqus fromsimpack job=名 fbi=fbi文件名
abaqus moldflow    job=名 [input=名] {midplane|3D}
    [element_order={1|2}] [initial_stress={on|off}]
    [material=traditional] [orientation=traditional]
```

## 代码示例
```text
# Nastran 整体模型翻译（CEND / BEGIN BULK / ENDDATA 结构；支持两级 INCLUDE）
abaqus fromnastran job=wing input=wing.bdf
# DMIG 从 Output2 二进制转 SIM
abaqus fromnastran job=m op2file1=jobname_matrixdata.op2 op2file2=jobname.op2 op2target=SUBSTRUCTURE
# LS-DYNA 翻译并拆分 include 文件
abaqus fromdyna job=crash input=model.k splitFile=ON
# 生成 job-name_nodes.inc / _elements.inc / _model.inc + job-name.inp
# Moldflow 3D 实体（MPI 6 + mpi2abq.vbs 导出），二阶四面体+初始应力
abaqus moldflow job=part 3D element_order=2 initial_stress=on
```
- **说明**：展示最常用的三种翻译调用；`fromnastran` 输入须为 `.bdf/.dat/.nas/.nastran/.blk/.bulk`。

## 参考表
关键翻译映射（节选，完整映射见原页面表格）：

| 源 | Abaqus 等价 |
| --- | --- |
| Nastran CQUAD4/CTRIA3 | S4/S3R/S8R/STRI65 + *SHELL SECTION（可用 `cquad4` 改） |
| Nastran CHEXA/CTETRA | C3D8I/C3D10 等 + *SOLID SECTION |
| Nastran CBAR/CBEAM | B31 + *BEAM SECTION（`cbar` 可改） |
| Nastran RBE2/RBE3 | *KINEMATIC COUPLING / *DISTRIBUTING COUPLING（`surface_based_coupling=ON` 时转 *COUPLING） |
| Nastran MAT1/MAT8/MAT9 | *ELASTIC ISO/LAMINA/ANISOTROPIC 等 |
| LS-DYNA *MAT_JOHNSON_COOK | *PLASTIC, HARDENING=JOHNSON COOK + RATE DEPENDENT/SHEAR FAILURE/TENSILE FAILURE |
| LS-DYNA *ELEMENT_SHELL | S3R/S4R；*MAT_NULL 壳→SFM3D3/SFM3D4R 面单元 |
| LS-DYNA *ELEMENT_MASS_PART(_SET) | *NONSTRUCTURAL MASS, UNITS=TOTAL MASS + *MASS ADJUST（2025 FD04 新增） |
| ANSYS SOLID185/186/187 | C3D8/C3D20R/C3D10 |
| PAM-CRASH PART/BEAM·SOLID·SHELL | 对应梁/体/壳属性与分组；SPRING/KJOIN→connector |

## 常见误区
- **PARAM, WTMASS 未生效**：Nastran 的 WTMASS 默认被忽略，需 `wtmass_fixup=ON`（或环境变量 `fromnastran_wtmass_fixup`）才乘到密度/质量/转动惯量上。
- **梁截面零值**：Nastran 允许 PBAR 面积/惯量为零，Abaqus 不允许；默认替换为 1.0×10⁻²⁰，要保留零须显式 `pbar_zero_reset=0`。
- **ANSYS .cdb 生成方式不对**：必须用 `CDWRITE,,,<jobname>,cdb`（第二字段 ALL 或 DB，第八字段 BLOCKED），其他用法会导致翻译失败。
- **不支持的材料被静默替换**：PAM-CRASH/RADIOSS/LS-DYNA 中不支持的材料模型会被翻成线弹性（或双线性弹塑性）并给名义值——必须检查 log。
- **LS-DYNA i10 整数格式**：需命令行 `i10=ON`、文件内 `*KEYWORD i10=y` 或关键字尾加 `%`（如 `*NODE %`）三种方式之一开启，否则按标准 i8 读数出错。
- **指望翻译器产出完整可运行输入**：多数翻译器只产出模型数据；边界条件、步、输出需手工补齐。Moldflow 输入文件从不含载荷/边界（3D MPI 6 例外，自带抑制刚体模态的边界）。
- **大模型用 material/orientation=traditional**：会把材料/方位逐单元写进 .inp，官方明确不推荐（性能差），应走二进制 .mpt/.opt 文件。

## 要点速记
1. 翻译后第一件事：检查 `job-name.log` 中被跳过的条目与单元重编号。
2. 记住 `fromnastran` 的 `loadcases=ON` 可把线性静力的多个 SUBCASE 合成一个 STEP 内的多个 LOAD CASE。
3. 用 `dmig2sim`/`op2target` 把 Nastran 超单元矩阵带入 Abaqus 子结构工作流。
4. LS-DYNA 模型优先试 `fromdyna`（同时生成 history 数据），但输出请求要人工补全。
5. Moldflow 流程：midplane 导 `.pat+.osp`；3D 用 MPI 6 的 `mpi2abq.vbs` 导 `_mesh.inp+.xml`；初始应力/材料走 `.str/.shf/.mpt/.opt/.tpt` 配套文件。
6. 各翻译器的环境文件默认值（`fromnastran_*` 等）可在站点级统一设定，见 Configuration Guide。

## 关联
- **ch006**：Abaqus→Nastran 反向翻译（tonastran、matrixtonastran、odbtonastran）与子结构导出到 Adams/Simpack/EXCITE。
- **ch004**：`abaqus fetch` 可取出翻译器示例输入；`sim_version` 管理 SIM 文件版本。
- **外部概念**：Nastran DMAP/DMIG、FBI（Simpack Flexible Body Interface）、Moldflow MPI、ZAERO 气动弹性。
