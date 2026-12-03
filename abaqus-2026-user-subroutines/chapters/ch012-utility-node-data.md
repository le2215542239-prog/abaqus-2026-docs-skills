# Chapter 012: General Utility Routines / Node Data（节点数据通用工具例程）

> 来源：Abaqus User Subroutines Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Obtaining Node Point Information；Obtaining Node to Element Connectivity

## 核心要点
本章覆盖在用户子程序 UMESHMOTION 中查询节点级数据的两个 Abaqus/Standard 工具例程：按输出变量键取节点量（GETVRN），以及取与指定节点相连的单元列表（GETNODETOELEMCONN）。典型应用是油井出砂（sand production）类网格运动分析。

## 关键概念
- **GETVRN**：在 UMESHMOTION 中按节点输出变量键（如位移集合键 `U`）取节点量，返回当前增量步末的值。
- **GETNODETOELEMCONN**：取与指定节点相连的单元号列表及单元类型。
- **JGVBLOCK**：由 UMESHMOTION 接口传入的内部数据块指针数组，必须原样传递给这两个例程。
- **集合键规则**：与 getElMPtVar/getSecVar 相同，只能用集合输出变量键（如 `U`），单分量键（如 `U1`）不可用。

## 命令与 API

### 节点点信息
```fortran
      DIMENSION ARRAY(15),JGVBLOCK(*)
      ...
      CALL GETVRN(NODE,'VAR',ARRAY,JRCD,JGVBLOCK,LTRN)
```
- 输入：`NODE` 节点号；`'VAR'` 节点输出变量键；`JGVBLOCK` 内部数据块。
- 返回：`ARRAY` 该请求的实型分量（向量请求的分量依次位于位置 1、2、3 …）；`JRCD`=1 表示键无法识别、请求无效（如向非孔压/声学单元节点请求孔压，或请求当前分析步不可用的变量）、或所有请求分量为零，否则 `JRCD`=0；`LTRN` 参数（逐项说明在提取文本中缺失，需回原文页面核对）。
- 仅当前分析步中对结果文件输出有效的节点集合键可用；不可用分量返回初始化值 0.0；返回当前增量步末的值。

### 节点-单元连接关系
```fortran
      PARAMETER ( MAXNELEMS = 100 )
      DIMENSION JELEMLIST(MAXNELEMS),JELEMTYPE(MAXNELEMS),JGVBLOCK(*)
      ...
      NELEMS = MAXNELEMS
      CALL GETNODETOELEMCONN(NODE, NELEMS, JELEMLIST, JELEMTYPE,
     1                       JRCD, JGVBLOCK)
```
- 输入：`NODE` 节点号；调用前将 `NELEMS` 置为数组容量 `MAXNELEMS`。
- 返回：`NELEMS` 实际相连单元数；`JELEMLIST` 相连单元号列表；`JELEMTYPE` 对应单元类型；`JRCD` 返回码（逐项取值说明在提取文本中缺失）。

## 代码示例
```fortran
C  UMESHMOTION 中取节点位移并遍历相连单元
      DIMENSION ARRAY(15), JGVBLOCK(*)
      PARAMETER ( MAXNELEMS = 100 )
      DIMENSION JELEMLIST(MAXNELEMS), JELEMTYPE(MAXNELEMS)
      CALL GETVRN(NODE, 'U', ARRAY, JRCD, JGVBLOCK, LTRN)
      IF (JRCD .EQ. 0) THEN
        U1 = ARRAY(1)
        U2 = ARRAY(2)
        U3 = ARRAY(3)
      END IF
      NELEMS = MAXNELEMS
      CALL GETNODETOELEMCONN(NODE, NELEMS, JELEMLIST, JELEMTYPE,
     1                       JRCD, JGVBLOCK)
      DO K = 1, NELEMS
C       处理相连单元 JELEMLIST(K)，类型 JELEMTYPE(K)
      END DO
```
- **说明**：演示先用 `GETVRN` 按集合键 `'U'` 取位移三分量，再用 `GETNODETOELEMCONN` 遍历与节点相连的单元；注意调用前须把 `NELEMS` 设为数组容量。

## 常见误区
- **请求单分量键**：`GETVRN` 只接受集合键（如 `U`），请求 `U1` 等单分量会得到 `JRCD=1`。
- **忘记初始化 NELEMS**：调用 `GETNODETOELEMCONN` 前必须把 `NELEMS` 置为数组容量，否则可能溢出或漏取。
- **在 UMESHMOTION 之外使用**：这两个例程设计为从 UMESHMOTION 调用，`JGVBLOCK` 来自该子程序接口，不能凭空构造。
- **误读全零结果**：所有请求分量为零时同样返回 `JRCD=1`，需与真正的错误区分。

## 要点速记
1. 节点量用 `GETVRN(NODE,'VAR',ARRAY,JRCD,JGVBLOCK,LTRN)`，返回增量步末值。
2. 只用集合输出变量键；查节点变量表中 `.fil` 类别标 "yes" 的键。
3. 向量分量按 1、2、3 … 次序填入 `ARRAY`。
4. 相连单元用 `GETNODETOELEMCONN`，调用前置 `NELEMS=数组容量`。
5. 两例程均为 Abaqus/Standard，且在 UMESHMOTION 环境中使用。

## 关联
- **ch011 Element Data**：单元级查询例程（getElMPtVar/getSecVar）使用相同的集合键规则。
- **外部概念**：用户子程序 UMESHMOTION；节点输出变量标识符；油井出砂（sand production）网格运动应用。
