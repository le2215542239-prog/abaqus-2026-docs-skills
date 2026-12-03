# Chapter 014: General Utility Routines / Obtaining Material Point Data in Abaqus/Explicit

> 来源：Abaqus User Subroutines Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Obtaining Material Point Information in an Abaqus/Explicit Analysis；Obtaining Principal Stress/Strain Values and Directions；Obtaining Contact Constraint Point Information in an Abaqus/Standard Analysis

## 核心要点
本章覆盖 Abaqus/Explicit 中从用户子程序（如 VUSDFLD）读取材料点数据的 VGETVRM、计算主应力/应变的 VSPRINC，以及 Abaqus/Standard 中读取接触约束点信息的 GETVRC（按文档结构归入本章）。需要取用 Explicit 求解器算好的应力、应变、损伤或接触量时查阅。

## 关键概念
- **VGETVRM**：Explicit 版材料点数据访问例程，按 output variable key 成块（nblock 个材料点）返回实值/整值/标志数组。
- **VSPRINC**：对 nblock 个材料点的应力/应变对称张量批量计算三个主值。
- **GETVRC**：Abaqus/Standard 中读取接触约束点（contact constraint point）信息的例程，key 覆盖接触应力/应变、能量密度与时间积分量（接口块在该页提取文本中缺失，见"常见误区"）。
- **ndir/nshr**：Explicit 中传入 VUSDFLD 的正/剪分量数，决定张量返回分量个数 ndir+nshr。

## 命令与 API

```fortran
      include 'vaba_param.inc'
      parameter( nrData=6 )  ! 请求变量的最大分量数（对称张量取 6）
      character*3 cData(maxblk*nrData)  ! maxblk 为 nblock 的最大值
      dimension rData(maxblk*nrData), jData(maxblk*nrData)
      ...
      call vgetvrm( 'VAR', rData, jData, cData, jStatus )
```
- `VAR`：输出变量 key；返回 `rData`（实值分量）、`jData`（整值分量）、`cData`（标志，YES/NO/N/A）、`jStatus`（0=请求成功；1=key 不识别/无效/不支持）。
- 不适用的分量返回初始化值：rData=0.0、jData=0、cData=N/A。整值与字符串变量与请求 key 的关联不受支持。
- 取 PRF 变量（CEEQNET/CEEQSSNET/SDEFRESNET）时，实值按网络 ID 递增放入 `rData`、网络 ID 放入 `jData`；网络多时需加大 `nrData`。

```fortran
      call vsprinc( nblock, s, eigVal, ndir, nshr )
```
- `s(nblock,ndir+nshr)`：应力或应变对称张量；`nblock`：本次调用处理的材料点数；`ndir`/`nshr`：正/剪分量数。
- 返回 `eigVal(nblock,I), I=1,2,3`：三个未排序主值。

## 代码示例

```fortran
      include 'vaba_param.inc'
      parameter( nrData=6 )
      dimension rData(maxblk*nrData), jData(maxblk*nrData)
      character*3 cData(maxblk*nrData)
      ...
C     在 VUSDFLD 中读取塑性应变（当前增量初的值）
      call vgetvrm( 'PE', rData, jData, cData, jStatus )
C     rData 分量：PE11,PE22,PE33,PE12,PE23,PE13；jData=0，cData=N/A
```
- **说明**：VGETVRM 典型用法；对带塑性的材料请求 `PE` 时，jData 全为 0、cData 全为 N/A。

## 参考表

VGETVRM 支持的 output variable keys（按文档列出）：

| 类别 | Keys |
|---|---|
| 应力 | `S`（全部应力分量）、`SP`（主应力）、`MISES`、`PRESS`、`TRIAX`（应力三轴度）、`LODE`（Lode 角项） |
| 应变 | `LE`、`LEP`、`ER`/`ERP`（对数应变率及主值）、`THE`（热应变） |
| 塑性 | `PE`、`PEP`、`PEEQ`、`PEEQR`、`PEEQT`（单轴拉伸等效塑性应变，定义公式在提取文本中缺失）、`PEQC`（多屈服/失效面模型） |
| 蠕变/PRF | `CE`、`CEP`、`CEEQ`、`CEEQNET`、`CEEQSSNET`、`SDEFRESNET` |
| 相变/硬化 | `TE`、`TEEQ`、`ALPHA`、`ALPHAP` |
| 温度/退化 | `TEMP`、`SDEG` |
| 损伤起始准则 | `DUCTCRT`、`JCCRT`、`HCCRT`、`SHRCRT`、`FLDCRT`、`FLSDCRT`、`MSFLDCRT`、`MKCRT` |
| 其他 | `POR`（孔隙流体压力）、`EVF`（Eulerian 单元体积分数）、`RD`、`VVF`（cap 塑性/多孔金属塑性） |

GETVRC 可用的接触约束点变量（Abaqus/Standard）：

| 类别 | Keys（均为实值） |
|---|---|
| 接触应力/应变 | `CSTRESS`（接触应力，摩擦方向数+1 个分量）、`CDISP`（首项为穿透距离，约束张开为负、未找到配对主面为 -1e+36，其余为累积切向滑移）、`CSLIPEQ`、`CSLIP_PLEQ`、`CSLIP_PL` |
| 接触面积 | `CNAREA`（耦合分析且温度/孔压激活时为 2 个分量） |
| 能量密度（单位面积） | `ELSEDEN`、`ELPDDEN`、`ELSDDEN`、`ELVDDEN`、`ELCDDEN`、`ELJDDEN`、`ELDDDEN` |
| 时间积分量 | `ELSJDT`/`ELSJDTA`（电流热流）、`ELHTL`/`ELHTLA`（离开从面的热流）、`ELSFDRT`/`ELSFDRTA`（摩擦耗散热流）、`ELPTL`/`ELPTLA`（离开从面的孔隙流体体积通量）、`ELECDT`/`ELECDTA`（电流） |

PRF 变量数组维数：`CEEQNET`=粘性网络总数；`CEEQSSNET`=用 modified Darveaux 模型的网络数；`SDEFRESNET`=用 Anand 模型的网络数。

## 常见误区
- **把 VGETVRM 当增量末值用**：它返回的是当前增量**开始**时刻的值。
- **把返回剪应变当工程剪应变**：VGETVRM 返回的是张量剪应变分量，不是工程分量。
- **对称张量分量数搞错**：返回 ndir+nshr 个分量，先正后剪、从 12 分量开始的自然排列（文档的 2D/3D 分量对照表在提取文本中缺失）。
- **对无材料单元类型使用**：DASHPOTx、SPRINGx、CONNxDx、MASS、ROTARYI 及全部 acoustic 单元不受支持。
- **GETVRC 接口签名**：该页提取文本中缺失（仅保留 key 表），使用时需回查官方文档确认参数列表，勿凭记忆拼写。
- **请求与材料模型不匹配的 key**：请求的变量必须对该材料模型有效，否则 jStatus=1。

## 要点速记
1. Explicit 读材料点量用 VGETVRM，Standard 读接触约束点量用 GETVRC。
2. VGETVRM 按块返回：数组维数用 maxblk*nrData，nblock 为本次块大小。
3. 需要主值时对块数据直接调 VSPRINC，返回三个未排序主值 eigVal。
4. 先查 key 表再写请求；CDISP 首项为穿透距离，负值表示张开。
5. 用 CEEQNET 等 PRF key 时按网络数调整 nrData。

## 关联
- **ch013**：Abaqus/Standard 对应的 GETVRM/SPRINC 例程与分量排序约定。
- **ch016**：用户子程序功能索引（VUSDFLD、UINTER 等）。
- **外部概念**：Parallel Rheological Framework、VUSDFLD/VUFIELD 用户子程序、Abaqus/Explicit 输出变量标识符。
