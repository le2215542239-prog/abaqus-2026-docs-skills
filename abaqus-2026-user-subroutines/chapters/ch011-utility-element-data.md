# Chapter 011: General Utility Routines / Element Data（单元数据通用工具例程）

> 来源：Abaqus User Subroutines Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Obtaining Material Point Information from User Subroutine UVAREL；Obtaining the Element Orientation Name from UVAREL；Obtaining the Material Name from UVAREL；Obtaining Element Section Information from UVAREL；Obtaining Wave Kinematic Data in an Abaqus/Aqua Analysis

## 核心要点
本章覆盖单元级数据查询：在 UVAREL 中读取材料点输出变量、截面量、单元方向名与材料名，以及 Abaqus/Aqua 分析中读取波浪运动学数据（GETWAVE）。

## 关键概念
- **getElMPtVar**：在 UVAREL 中按输出变量键取材料点量（如应力 S 的集合键；单分量如 S11 不可用）。
- **getSecVar**：在 UVAREL 中取单元截面量（如截面力 SF 集合键）。
- **getUVarElOrientationName / getUVarElMaterialName**：取单元方向名 / 材料名；复合材料截面可按层（kLayer）取。
- **GETWAVE**：Abaqus/Aqua 分析中读取波浪分量（幅值、周期、波长、相位、方向余弦等）。
- **flgray**：`character*3` 标志数组，标记各返回分量是否适用（不适用时置 `N/A`）。

## 命令与 API

### UVAREL 中取材料点信息（Abaqus/Standard）
```fortran
      character*3 flgray(15)
      dimension array(15),jarray(15)
      ...
      call getElMPtVar('Var', kPt, kLayer, kSpt, array, jArray,
     1                 flgray, jError, abqInternal)
```
- 输入：`'Var'` 输出变量键；`kPt` 积分点；`kLayer` 层；`kSpt` 截面点（逐项定义在提取文本中缺失，此处按名称语义注明）。
- 返回：`array` 实型分量、`jArray` 整型分量、`flgray` 标志；`jError`=1 表示键无法识别、请求无效或所有请求分量为零，否则 0；`abqInternal` 为内部参数。
- 规则：仅集合（collective）输出变量键可用（如 `S`，不可用 `S11`）；不适用分量返回初始化值（array=0.0、jArray=0、`flgray`='N/A'）；返回当前增量步末的值；访问 `SDV` 且状态变量数超过 15 时须加大 `array`/`jArray` 维数。
- 支持单元：仅 continuum solid、solid shell、conventional shell、continuum shell；`SVOL` 不可用于本例程。

### UVAREL 中取方向名 / 材料名
```fortran
      character*80 cOriName
      call getUVarElOrientationName(kLayer, cOriName, jError, abqInternal)
      character*80 cMatName
      call getUVarElMaterialName(kLayer, cMatName, jError, abqInternal)
```
- 复合截面单元：方向名例程返回与单元关联的 section orientation；材料名例程可按每层调用取各层材料名。

### UVAREL 中取截面信息
```fortran
      character*3 flgray(15)
      dimension array(15),jarray(15)
      call getSecVar('Var', kPt, array, jArray, flgray, jError,
     1               abqInternal)
```
- 键规则同 getElMPtVar（集合键如 `SF` 可用、`SF1` 不可用）；返回当前增量步末值。
- 仅适用于需要截面积分的单元类型；所支持单元类型清单与可用键列表在提取文本中缺失，需回原文页面核对。

### Abaqus/Aqua 波浪运动学
```fortran
       PARAMETER(MWCOMP=number of wave components)
       DIMENSION WAMP(MWCOMP),WPERD(MWCOMP),WXLAMB(MWCOMP),
     1 WPHI(MWCOMP),WOFF(3),WANG(2,MWCOMP)
       ...
       CALL GETWAVE(MWCOMP,NWCOMP,WAMP,WPERD,WXLAMB,WPHI,WOFF,WANG,
     1 ELEVB,ELEVS,JWTYPE,JRCD)
```
- 返回：`NWCOMP` 波浪分量数（Stokes 理论恒为 1）；`WAMP`/`WPERD`/`WXLAMB`/`WPHI` 各分量的幅值/周期/波长/相位角；`WOFF` 仅网格化波浪数据（JWTYPE=2）用，为网格坐标系原点相对全局系的位置；`WANG(2,*)` 波向方向余弦（相对全局系；Stokes 五阶波为 WANG(1,1)、WANG(2,1)，Airy 波按第 K1 个波，网格波为数据网格方向）；`ELEVB` 用户定义海床标高；`ELEVS` 静水面标高；`JWTYPE`=0 Airy、=1 Stokes 五阶、=2 网格化波浪数据；`JRCD`=0 读取正确，=−1 出错（如 NWCOMP 大于 MWCOMP）。

## 代码示例
```fortran
C  UVAREL 中读取当前积分点的应力与材料名
      character*3 flgray(15)
      character*80 cMatName
      dimension array(15), jarray(15)
      call getElMPtVar('S', kPt, kLayer, kSpt, array, jArray,
     1                 flgray, jError, abqInternal)
      if (jError .eq. 0) then
        sig11 = array(1)
C       ... 其余应力分量依次位于 array(2..6)
      end if
      call getUVarElMaterialName(kLayer, cMatName, jError, abqInternal)
```
- **说明**：演示用集合键 `'S'` 取应力张量并按 `jError` 判定有效性，再取当前层材料名；`array` 分量次序由输出变量标识符文档定义（提取文本中未给出具体次序，标注缺失）。

## 常见误区
- **请求单分量键**：`getElMPtVar`/`getSecVar` 只接受集合键（S、SF 等），请求 S11、SF1 之类单分量会返回 `jError=1`。
- **在不受支持单元上使用**：getElMPtVar 仅支持实体/壳类单元；getSecVar 不能用于大多数不需截面积分的单元。
- **SDV 数组维数过小**：状态变量超过 15 时未扩大 `array`/`jArray` 维数会越界。
- **GETWAVE 数组过小**：`MWCOMP` 小于实际分量数时 `JRCD=−1`。

## 要点速记
1. UVAREL 内取材料点量用 `getElMPtVar`，取截面量用 `getSecVar`，均为增量步末值。
2. 只用集合输出变量键；查 `.fil` 类别列标 "yes" 的键。
3. 复合材料按 `kLayer` 分别取材料名/方向名。
4. 用 `flgray` 判断分量是否适用（`N/A` 表示不适用）。
5. Aqua 分析读波浪用 `GETWAVE`，先按 `JWTYPE` 区分波浪理论再解释 `WANG`/`WOFF`。

## 关联
- **ch012 Node Data**：UMESHMOTION 中的节点级查询（GETVRN、GETNODETOELEMCONN）。
- **外部概念**：用户子程序 UVAREL；Abaqus/Standard Output Variable Identifiers；Abaqus/Aqua 波浪理论（Airy / Stokes 五阶 / 网格化波浪）。
