# Chapter 013: General Utility Routines / Obtaining Material Point Data in Abaqus/Standard

> 来源：Abaqus User Subroutines Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Obtaining Material Point Information in an Abaqus/Standard Analysis；Obtaining Constituent-Level Material Point Information；Obtaining Material Point Information Averaged at a Node；Obtaining Stress Invariants, Principal Stress/Strain Values and Directions, and Rotating Tensors；Accessing Abaqus Materials；Accessing Abaqus Thermal Materials；Decoding Material and Orientation Names

## 核心要点
本章汇总 Abaqus/Standard 中从用户子程序读取材料积分点数据的 utility routines（GETVRM、GETVRM_MF、GETVRMAVGATNODE、SPRINC/SPRIND/ROTSIG、UELMAT 材料访问例程、getMaterialName/getOrientationName）。在 UVARM/USDFLD/UMESHMOTION/UMAT/UELMAT/UELEMDRESP 中需要取用求解器算好的应力、应变、状态变量或材料名时查阅。

## 关键概念
- **GETVRM**：从 UVARM、UDMGINI 或 USDFLD 中读取材料积分点输出变量（按 output variable key 请求，如 `S`、`PE`、`SDV`）。
- **GETVRM_MF**：GETVRM 的多场/多组元版本，按 constituent ID（`KPHASE`）取复合组元级材料点信息；`KPHASE=0` 返回复合材料整体信息。
- **GETVRMAVGATNODE**：从 UMESHMOTION 调用，返回在节点处平均（由单元积分点外插后平均）的实值结果；只支持实值，整数与标志量不可用。
- **SPRINC / SPRIND / ROTSIG**：计算主值、主值加主方向（方向余弦）、以及把张量旋转到新基；最常从 UMAT 调用。
- **getMaterialName / getOrientationName**：从 UELEMDRESP 中解码（获取）材料名与 orientation 名。
- **材料访问例程（UELMAT）**：力学例程返回 `stress`、`ddsdde`；热例程 `MATERIAL_LIB_HT` 返回热流、内能时间导数、体积生热率及其导数；只能从 UELMAT 调用。

## 命令与 API

```fortran
CALL GETVRM('VAR',ARRAY,JARRAY,FLGRAY,JRCD,JMAC,JMATYP,MATLAYO,LACCFLA)
```
- `VAR`：输出变量 key（仅 results file 输出有效的 key 可用；须为集合型变量，如 `S` 可用而 `S11` 不可）。
- 返回：`ARRAY`（实值分量，15 维）、`JARRAY`（整值分量）、`FLGRAY`（CHARACTER*3 标志，YES/NO/N/A）、`JRCD`（0=正常；1=key 不识别/请求无效/所有请求分量为零）。
- `JMAC/JMATYP/MATLAYO/LACCFLA`：由调用子程序原样传入。

```fortran
SUBROUTINE GETVRM_MF(VAR,KPHASE,JPHASE2MAT,ARRAY,JARRAY,FLGRAY,
1 JRCD,JMAC,JMATYP,SECLAYO,LACCFLG)
```
- `KPHASE`：constituent 的 ID（在调用子程序中按组元名或微结构性质查得）；为 0 时返回 composite 的材料点信息。
- `JPHASE2MAT/JMAC/JMATYP/SECLAYO/LACCFLG`：由调用子程序提供并原样传入。

```fortran
CALL GETVRMAVGATNODE(NODE,JTYP,'VAR',ARRAY,JRCD,JELEMLIST,NELEMS,
1 JMATYP,JGVBLOCK)
```
- `NODE`：节点号；`JELEMLIST(NELEMS)`：参与平均的单元列表（可由 GETNODETOELEMCONN 获得）；只返回 `ARRAY`。

```fortran
CALL SPRINC(S,PS,LSTR,NDI,NSHR)          ! 主值
CALL SPRIND(S,PS,AN,LSTR,NDI,NSHR)       ! 主值+主方向
CALL ROTSIG(S,R,SPRIME,LSTR,NDI,NSHR)    ! 张量旋转
```
- `S`：应力或应变张量；`LSTR`：1=应力，2=应变；`NDI`/`NSHR`：正/剪分量数。
- 返回：`PS(I), I=1,2,3` 为三个未排序主值；`AN(I,J), J=1,2,3` 为对应 `PS(I)` 主方向的方向余弦；`SPRIME` 为旋转后张量。

```fortran
call getMaterialName(rName, charName)    ! UELEMDRESP 中取材料名
call getOrientationName(rName, charName) ! 取 orientation 名
```
- `charName` 为 `character*80`。（该页 "Variables to Be Provided / Returned" 参数明细在提取文本中缺失。）

**Accessing Abaqus Materials（UELMAT 力学材料例程，源文件 getmaterialmech；例程名在该页提取文本中未直接出现）**：传入 `stran`（增量初应变）、`dstran`（应变增量）、`npt`（积分点号）、`dvdv0`（当前/参考体积比）、`dvmat`（积分点体积）、`dfgrd`（增量末变形梯度）、`predef`/`dpredef`（预定义场变量值/增量）、`npredf`、`celent`（特征单元长度）、`coords`（考虑几何非线性时为当前坐标）；返回 `stress`（增量末应力）与 `ddsdde`（本构 Jacobian ∂Δσ/∂Δε）。

**MATERIAL_LIB_HT（UELMAT 热材料例程）**：传入 `npt`、`dvmat`、`predef`/`dpredef`、`npredf`、`temp`（增量初温度 θ）、`dtemp`、`dtemdx`（∂θ/∂x，增量末）、`celent`、`coords`（原始坐标）；返回 `rhoUdot`（ρ·dU/dt）、`rhodUdt`、`rhodUdg`、`flux`（热流矢量 f）、`dfdt`、`dfdg`、`rpl`（单位时间体积生热率）。

## 代码示例

```fortran
      DIMENSION ARRAY(15), JARRAY(15)
      CHARACTER*3 FLGRAY(15)
      ...
C     在 UVARM/USDFLD/UDMGINI 中读取应力张量与状态变量
      CALL GETVRM('S',ARRAY,JARRAY,FLGRAY,JRCD,JMAC,JMATYP,MATLAYO,
     1            LACCFLA)
C     ARRAY 分量顺序：11,22,33,12,13,23（对称张量）
      S11 = ARRAY(1)
      S12 = ARRAY(4)
```
- **说明**：演示 GETVRM 的调用方式与返回分量的排列约定；`SDV` 超过 15 个时需自行加大 `ARRAY/JARRAY` 维数。

## 参考表

GETVRM / GETVRMAVGATNODE 返回分量排序规则：

| 情形 | 排序 |
|---|---|
| 单下标分量/无分量请求 | 依次放入位置 1,2,3,… |
| 对称张量双下标分量 | 11, 22, 33, 12, 13, 23 |
| 非对称张量（变形梯度） | 上述之后追加 21, 31, 32 |
| 主值请求 | 恒返回 3 个值，最小在前、最大在第三（与分析维数无关） |
| 平面应力单元应力 | ARRAY(1)=S11, ARRAY(2)=S22, ARRAY(3)=0.0, ARRAY(4)=S12 |

并行流变框架（PRF）相关 key 的数组维数：

| 变量标识 VAR | ARRAY/JARRAY 大小 |
|---|---|
| CEEQNET | 粘性网络总数 |
| CEEQSSNET | 使用 modified Darveaux 模型的网络数 |
| SDEFRESNET | 使用 Anand 模型的网络数 |

PRF 变量的实值按网络 ID 递增放入 `ARRAY`，对应网络 ID 放入 `JARRAY`。

返回值时间点的取值时刻：

| 调用环境 | 返回时刻 |
|---|---|
| UVARM → GETVRM | 当前增量末（且迭代未收敛时非收敛解） |
| USDFLD → GETVRM | 当前增量初 |
| UMESHMOTION → GETVRMAVGATNODE | 当前增量末 |

## 常见误区
- **用单个分量 key（如 S11）请求 GETVRM**：只接受集合型变量 key（.fil 类别标 "yes" 者）；个别 key 不可用（文档列有禁用清单，提取文本中清单体缺失）。
- **假设 GETVRM 返回收敛解**：UVARM 每增量可能多次调用，最终迭代之前的返回值不是收敛解。
- **默认 15 维数组取大量 SDV/PRF 网络**：SDV 超过 15 个或 PRF 网络超过 15 个时必须改 DIMENSION 语句。
- **对无材料定义的单元类型使用**：该能力面向材料点量，大多数不需要材料定义的单元类型不受支持（具体清单在提取文本中缺失）；配合 UVARM 时仅 static perturbation 可用，其他线性摄动步不可用。
- **GETVRMAVGATNODE 取整值/标志量**：它只做平均，仅支持实值结果。

## 要点速记
1. 读积分点结果用 GETVRM，多组元用 GETVRM_MF，节点平均用 GETVRMAVGATNODE。
2. 张量分量永远按 11,22,33,12,13,23 排序，主值请求恒返回 3 个。
3. USDFLD 拿到增量初值、UVARM 拿到增量末（未必收敛）值，写逻辑前先确认时序。
4. 主值/主方向/张量旋转用 SPRINC、SPRIND、ROTSIG；UMAT 有限应变下用 `DROT` 作为 `R` 旋转弹/塑性应变张量。
5. 用 SDV、CEEQNET 等 key 前先数清个数，按需扩大 ARRAY/JARRAY。
6. UELMAT 中通过材料访问例程取 Abaqus 材料的应力/Jacobian（力学）或热流/生热（MATERIAL_LIB_HT，热）。

## 关联
- **ch014**：Abaqus/Explicit 对应的 VGETVRM/VSPRINC 例程。
- **ch016**：全部用户子程序按功能索引。
- **外部概念**：Using Abaqus/Standard Output Variable Identifiers（可用 key 表）、Parallel Rheological Framework、UMAT/UVARM/USDFLD/UMESHMOTION/UELMAT/UELEMDRESP 各子程序章节。
