# Chapter 009: General Utility Routines / Model Data（模型数据通用工具例程）

> 来源：Abaqus User Subroutines Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Obtaining Part Information；Obtaining Physical Constants in an Abaqus/Standard Analysis；Accessing Abaqus Table Collections；Accessing Abaqus Event Series Data

## 核心要点
本章汇集从用户子程序中查询"模型级"信息的工具例程：部件实例与内部/局部编号映射、物理常数、Table Collection（参数表/属性表插值）以及 Event Series（事件序列）数据。写需要感知模型拓扑或材料表的子程序时查阅。

## 关键概念
- **GETPARTINFO / VGETPARTINFO**：由全局（internal）节点/单元号反查所属 part instance 名与 part 局部编号（Standard / Explicit 版本）。
- **GETPHYSICALCONSTANT**：在 Abaqus/Standard 用户子程序中读取 `*PHYSICAL CONSTANTS` 定义的物理常数。
- **Table Collection**：`*TABLE COLLECTION` 定义的参数表（parameter table）与属性表（property table）集合；访问前须用 `setTableCollection` 激活。
- **getPropertyTable / vGetPropertyTable / vGetPropertyTablePtr**：属性表插值，分别对应 Standard、Explicit、以及 Explicit 指针版（多自变量时性能更好）。
- **Event Series**：事件序列数据，用 `getEventSeriesSliceProperties` 查询一个 slice 的属性。

## 命令与 API

### 部件信息
```fortran
      CHARACTER*80 CPNAME
      ...
      CALL GETPARTINFO(INTNUM, JTYP, CPNAME, LOCNUM, JRCD)
C     或（Abaqus/Explicit）
      CALL VGETPARTINFO(INTNUM, JTYP, CPNAME, LOCNUM, JRCD)
```
- 输入：`INTNUM` 内部（全局）节点或单元号；`JTYP`=0 查节点，=1 查单元。
- 返回：`CPNAME` 包含该编号的 part instance 名（空串表示装配层级、不属于任何实例）；`LOCNUM` 对应的 part 局部编号；`JRCD` 返回码（0 无错，1 出错）。

### 物理常数（Abaqus/Standard）
```fortran
      include 'aba_phcon_param.inc'
      ...
      call GETPHYSICALCONSTANT (jKey, value, jError)
```
可从任何 Abaqus/Standard 用户子程序调用，获取分析中定义的物理常数；相关 keyword 为 `*PHYSICAL CONSTANTS`。
（`jKey` 的可选键值列表在提取文本中缺失，需查 `aba_phcon_param.inc` 或原文页面核对。）

### Table Collection 访问（Standard 与 Explicit）
激活（除 UMDFLUX、UEPACTIVATIONVOL、UELEMDRESP 及材料相关子程序外，所有用户子程序都必须先激活）：
```fortran
      character*80 tcName
      call setTableCollection(tcName, jError)
```
- `getParameterTable(parameterTableLabel, numParams, iParamsDataType, iParams, rParams, cParams, jError)`：读整张参数表（行优先展开）。`iParamsDataType` 取值 `j_tcsI_PDT_int / j_tcsI_PDT_float / j_tcsI_PDT_string`（定义于 `aba_tcs_param.inc`）。
- `getParameterTableRow(parameterTableLabel, jRow, numParams, iParamsDataType, iParams, rParams, cParams, jError)`：读指定行 `jRow`。
- `getPropertyTable(propertyTableLabel, rIndepVars, temp, field, numProps, rProps, dPropDVar, numDervs, jError)`：Standard 属性表插值；`numDervs`=0 不算导数，=1 对第一个变量，≥2 对所有变量。
- `vGetPropertyTable(propertyTableLabel, nBlock, rIndepVars, temp, field, numProps, rProps, dPropDIVar, dPropDTemp, jDervs, jError)`：Explicit 块式插值，`jDervs`=1 对所有自变量和温度求导。
- `vGetPropertyTablePtr(...)`：同上用 `SMASetPointer` 传入 `integer*8 mIndepVars(maxIndepVars)` 指针数组，多自变量时更快。
- 查询类：`queryTableCollectionSize(jSize, jError)`、`queryTableCollectionNames(tcNames, numTCs)`、`queryTableCollection(jTableColl, cTableColl, jError)`、`queryParameterTable(parameterTableLabel, numParams, numRows, jError)`、`queryPropertyTable(propertyTableLabel, jPropTable, rPropTable, cPropTable, jError)`。

### Event Series
```fortran
      include 'aba_evs_param.inc'
      character*80 evsName, cProps(n_evsC_size)
      dimension iProps(n_evsI_size), rProps(n_evsR_size)
      call getEventSeriesSliceProperties(evsName, iProps, rProps, cProps)
```
- 返回：`iProps(i_evsI_numFields)` 字段数；`iProps(i_evsI_numEvents)` 该 slice 事件数；`iProps(i_evsI_time)`=1 STEP TIME / =2 TOTAL TIME；`rProps(i_evsR_tStart)` / `rProps(i_evsR_tEnd)` slice 首末事件时间。

## 代码示例
```fortran
C  激活 table collection 并插值属性表（Abaqus/Explicit 指针版）
      character*80 propertyTableLabel
      integer*8 mIndepVars(maxIndepVars)
      dimension temp(nBlock), field(nBlock,*)
      call SMASetPointer(mIndepVars(1), eqps)
      call SMASetPointer(mIndepVars(2), eqpsRate)
      call vGetPropertyTablePtr(propertyTableLabel, nBlock, mIndepVars,
     1     temp, field, numProps, rProps, dPropDIVar, dPropDTemp,
     2     jDervs, jError)
```
- **说明**：演示先用 `SMASetPointer` 把自变量数组指针装入 `mIndepVars`，再调用指针版属性表插值。

## 参考表
`queryPropertyTable` 返回的 `jPropTable` 关键索引（`aba_tcs_param.inc`）：

| 索引 | 含义 |
| --- | --- |
| `i_tcsI_PRT_numProps` | 属性个数 |
| `i_tcsI_PRT_numIndVars` | 自变量个数 |
| `i_tcsI_PRT_numFieldVars` | 场变量个数 |
| `i_tcsI_PRT_tempDep` | 0/1：是否温度相关 |
| `i_tcsI_PRT_extrapolation` | 0 常数外推 / 1 线性外推 |
| `i_tcsI_PRT_regularize` | 0/1：数据是否规则化 |
| `i_tcsI_PRT_origin` | 0/1：第一自变量 0 点属性值是否保留 |

`queryTableCollectionSize` 的 `jSize` 索引：`i_tcsI_TCDB_numTCs`、`i_tcsI_TCDB_maxParams`、`i_tcsI_TCDB_maxParamRows`、`i_tcsI_TCDB_maxProps`。

## 常见误区
- **忘记 setTableCollection**：未激活 table collection 就调用 get/query 系列例程会出错；除少数例外子程序外都必须调用。
- **数组维度不足**：`maxParams`、`maxProps`、`maxIndepVars` 等必须不小于实际表规模；先用 query 系列例程查尺寸再分配。
- **误用例程版本**：Standard 用 `getPropertyTable`，Explicit 用 `vGetPropertyTable`/`vGetPropertyTablePtr`，不可混用。

## 要点速记
1. 全局编号 ↔ part 局部编号用 `GETPARTINFO`/`VGETPARTINFO`，`JTYP` 区分节点/单元。
2. 访问任何表之前先 `setTableCollection(tcName, jError)` 激活。
3. 先用 `queryParameterTable`/`queryTableCollectionSize` 查尺寸，再定 `maxParams`/`maxRows`。
4. 需要导数时置 `numDervs`/`jDervs`，`dPropDVar` 按"先属性后变量"块序返回。
5. 物理常数只在 Abaqus/Standard 子程序中经 `GETPHYSICALCONSTANT` 读取。
6. Event Series 的 slice 时间类型由 `iProps(i_evsI_time)` 区分 STEP/TOTAL TIME。

## 关联
- **ch010 History Data**：同为通用工具例程，处理传感器/用户自定义值。
- **ch011 Element Data**：`getSecVar`/`getElMPtVar` 等单元级查询例程。
- **外部概念**：`*TABLE COLLECTION`、`*PHYSICAL CONSTANTS` keyword；`aba_tcs_param.inc`、`aba_evs_param.inc`、`aba_phcon_param.inc` include 文件。
