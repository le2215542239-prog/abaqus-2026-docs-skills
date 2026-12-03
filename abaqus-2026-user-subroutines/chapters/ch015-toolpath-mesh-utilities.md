# Chapter 015: Toolpath-Mesh Intersection Utility Routines

> 来源：Abaqus User Subroutines Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Setup Utility Routines；Compute Utility Routine；Data Retrieval Utility Routines

## 核心要点
本章覆盖 toolpath-mesh intersection（刀具路径-网格相交）模块的全部 utility routines：分析步开始时的 Setup 例程、每增量调用一次的 Compute 例程 PtkCompute、以及在单元循环内取相交记录的数据读取例程。用于增材制造/移动热源类模拟，配合 UEPACTIVATIONSETUP、UMDFLUXSETUP、UEPACTIVATIONVOL、UEPACTIVATIONFACET、UMDFLUX 使用。

## 关键概念
- **调用时序**：Setup 例程在分析步开始时由 UEPACTIVATIONSETUP / UMDFLUXSETUP 调用；数据读取例程在增量开始、PtkCompute 调用之后，由上述 SETUP 子程序及单元循环内的 UEPACTIVATIONVOL / UEPACTIVATIONFACET / UMDFLUX 调用。
- **toolpath 形状**：`iPtkEventSeriesShape_Point`、`iPtkEventSeriesShape_InfiniteLine`、`iPtkEventSeriesShape_Box`、`iPtkEventSeriesShape_ScanPattern`。
- **相交算法**：`iPtkEventSeriesAlgorithm_SubElement`、`iPtkEventSeriesAlgorithm_SubSegment`、`iPtkEventSeriesAlgorithm_Undefined`（point/infinite line 用 Undefined）。
- **相交记录（Record）**：一次相交的量存入定长实型数组；取第 i 次相交时 Record 下标偏移 (i-1)×record size；全部参数宏定义在头文件 `aba_ptk_enums.inc`。
- **event series / scan strategy**：路径由 event series（PtkSetEventSeriesProperties）或 scan pattern（PtkSetMeshAndScanStrategies）定义，用 `cPtkID`（character*80 tag 名）标识。

## 命令与 API

所有例程需 `#include <PtkUtilitySubs.hdr>` 与 `#include <aba_ptk_enums.inc>`。

**Compute 例程**：
```fortran
      character *80 cPtkID
      call PtkCompute (cPtkID,tStart,tEnd)
```
- `cPtkID`：event series 的 tag 名或 scan strategy 名；`tStart`/`tEnd`：增量起止的步时间（或总时间，取决于 event series 按哪种时间定义）。在一个分析增量内计算网格与 toolpath 的几何相交。

**数据读取例程**：
- **PtkGetDataAccess**：获取某单元相交记录的访问指针。传入 `cPtkID`（tag 名）、`Noel`（单元号）；返回 `ptr_iEventRecordHandler`（相交记录指针）、`nRecords`（单元内相交次数）、`nRecordLength`（记录长度）、`nFieldLength`（场记录长度）、`jPtkShape`（toolpath 形状枚举）、`jPtkAlgo`（相交算法枚举）。
- **PtkGetData**：取给定单元的相交记录。传入 PtkGetDataAccess 返回的记录指针；返回 `Record`（大小 nRecordLength 的实型数组，内容见参考表）与 `Field`（大小 nFieldLength；与相交段/子段/子单元关联的 event series 场；subsegment 的场 = 主段场 × 子段权重）。

**Setup 例程**：
- **PtkSetEventSeriesProperties**：定义 event series 属性。主要数组参数：
  - `iEventType`：toolpath 类型（Point / InfiniteLine / Box）。
  - `jPtkEvtOps(nPtkEventOpt_ArraySize)`：`iPtkEventOpt_Algorithm`（box 用 SubElement/SubSegment；point/line 用 Undefined）、`iPtkEventOpt_AbsoluteOffsets`（=1 时偏移矢量 F 按绝对值解释，否则按 box 长度归一化，归一化分量须在 –1 到 1；point/line 不用）、`iPtkEventOpt_SegmentTransition`（=1 激活 box 段间过渡，扫掠路径不重叠）、`iPtkEventOpt_Conservative`（=1 时网格外部分按场内部分比例补偿以保持总场守恒；infinite line 不用）。
  - `jPtkEvtProps(nPtkIntEventProperties_ArraySize)`：`iPtkIntEventProperties_BoxSubDiv1/2/3` 为 box 在段局部 xl/yl/zl 方向的子段划分数。
  - `rPtkEvtProps(nPtkRealEventProperties_ArraySize)`：`iPtkRealEventProperties_Offset1/2/3`（偏移矢量 F 分量）、定义段局部 z1–x1 平面的矢量 v 分量（y1=v×x1，z1=x1×y1，均相对全局坐标）、`iPtkRealEventProperties_BoxLength1/2/3`（box 在段局部方向的长度）。
- **PtkGetEventSeriesNumDivisionPoints**(`cEventSeries`,`numSubDiv`)：取 subsegment 算法 box toolpath 的划分点数。
- **PtkGetEventSeriesDivisionCoordinates**(`cPtkID`,`subDivPtCoords`)：取划分点在段局部坐标系中的坐标，`subDivPtCoords` 大小为 3×numSubDiv。
- **PtkSetEventSeriesDivisionPointWeights**(`cPtkID`,`subDivPtWts`)：设置各划分点权重，数组大小 numSubDiv。
- **PtkSetMeshAndScanStrategies**：构造模块单例并设置网格与 scan pattern 数据。激活算法参数置 1 为 sweep 激活、0 为逐层激活；`iPtkScanData`（变长整型数组：区域数 `iPtkIntScanPatternProps_numRegions`、每区域 island 数、每 patch 的应变张量 ID `iPtkIntScanIsland_StrainID` 等）；`rPtkScanData`（建造坐标系 I–J–K 方向余弦 `ori11`–`ori33`（必须正交归一）、原点 `origin1/2/3`、打印起止时间 `startTime/endTime`、每区域层间旋转角、扫描区域 (xmin,ymin,zmin)–(xmax,ymax,zmax)、每 patch 局部旋转与 (xmin,ymin)–(xmax,ymax)）。
- **特征应变库**：整型选项数组大小 `iSMAPtkStrainLibOptions_Size`，`iEigLib(iSMAPtkStrainLibOptions_numStrains)` 为库中应变总数 numEigenStrainsInLib；`rEigLib`（6×numEigenStrainsInLib，每个应变 6 个分量）；`cEigLib`（character*80 tag 名数组，用于诊断消息）。（定义该库的例程名在提取文本中缺失。）
- **PtkAssignEigLibToScanStrategies**：把特征应变库关联到 scan pattern（该例程的参数明细在提取文本中缺失）。

## 代码示例

```fortran
#include <PtkUtilitySubs.hdr>
#include <aba_ptk_enums.inc>
      character *80 cPtkID
      ...
C     计算本增量内 toolpath 与网格的相交，然后逐单元取记录
      call PtkCompute (cPtkID,tStart,tEnd)
      ...
C     单元循环内（UMDFLUX / UEPACTIVATIONVOL 等）：
C     call PtkGetDataAccess(cPtkID,Noel,ptr_iEventRecordHandler,
C    1   nRecords,nRecordLength,nFieldLength,jPtkShape,jPtkAlgo)
C     do i = 1, nRecords   ! 第 i 条记录偏移 (i-1)*nRecordLength
C        call PtkGetData(ptr_iEventRecordHandler,Record,Field)
C     end do
```
- **说明**：演示 PtkCompute → PtkGetDataAccess → PtkGetData 的标准取用流程（后两个调用按文档参数表重构，精确签名以头文件 PtkUtilitySubs.hdr 为准）。

## 参考表

表 1：point toolpath 相交记录（记录大小 `nPtkPointEventRecord_Size`）：

| Record 数组索引 | 内容 |
|---|---|
| `iPtkPointEventRecord_CoordStart1/2/3` | 相交起点相对单元参考坐标的 x/y/z |
| `iPtkPointEventRecord_CoordEnd1/2/3` | 相交终点相对单元参考坐标的 x/y/z |
| `iPtkPointEventRecord_timeStart` / `timeEnd` | 相交起止时间 |

表 2：infinite line toolpath 相交记录（记录大小 `nPtkInfiniteLineEventRecord_Size`）：

| Record 数组索引 | 内容 |
|---|---|
| `iPtkInfiniteLineEventRecord_VolFraction` | 体积分数 vf |
| `iPtkInfiniteLineEventRecord_ExposedArea` | 相交面积 A |
| `iPtkInfiniteLineEventRecord_EACenter1/2/3` | 相交中心 Xa 的 x/y/z 坐标 |
| `iPtkInfiniteLineEventRecord_ExposedATime` | toolpath 经过相交中心的时刻 |

（box toolpath 的记录表在提取文本中缺失。）记录语义：point/line 路径一条记录 = 一个段与某单元的相交；box 路径一条记录 = 一个子段与单元的相交或一个在路径内的子单元。

## 常见误区
- **在 PtkCompute 之前取数据**：数据读取例程必须在增量开始、调用 compute 例程之后调用。
- **忘记记录偏移**：取第 i 次相交必须将 Record 下标偏移 (i-1)×record size，不能直接顺序读。
- **I–J–K 不正交**：scan pattern 的建造轴系三矢量必须正交归一，否则方向定义错误。
- **归一化偏移超界**：偏移矢量 F 按 box 长度归一化时分量必须在 –1 到 1；要绝对值需设 `iPtkEventOpt_AbsoluteOffsets=1`。
- **参数宏硬编码数字**：所有索引/枚举均应使用 `aba_ptk_enums.inc` 中的宏名，不要写字面量。

## 要点速记
1. 流程固定：Setup（步开始）→ PtkCompute（每增量）→ PtkGetDataAccess/PtkGetData（单元循环）。
2. 两个头文件 `PtkUtilitySubs.hdr`、`aba_ptk_enums.inc` 必须包含。
3. toolpath 四种形状：Point、InfiniteLine、Box、ScanPattern；box 才有子段/子单元算法与划分点。
4. 记录内容按路径类型查表，用枚举宏索引 Record 数组。
5. subsegment 的关联场 = 主段场 × 子段权重，权重由 PtkSetEventSeriesDivisionPointWeights 设置。

## 关联
- **ch016**：UEPACTIVATIONSETUP/UMDFLUXSETUP/UMDFLUX 等子程序的功能索引。
- **外部概念**：Toolpath-Mesh Intersection Module（模块总述与图示）、增材制造单元激活、UMDFLUX 移动热通量。
