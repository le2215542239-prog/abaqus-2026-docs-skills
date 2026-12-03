# Chapter 010: General Utility Routines / History Data（历史数据通用工具例程）

> 来源：Abaqus User Subroutines Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Setting a User-Defined Value；Obtaining Sensor Information

## 核心要点
本章覆盖两类"历史/输出级"数据工具：在传热分析中累积一个用户自定义标量（经输出变量 ALLUSER 输出），以及在子程序中按名称查询传感器（sensor）ID 与当前值。

## 关键概念
- **SETALLUSER**：Abaqus/Standard 传热类用户子程序中累积用户自定义值；累积结果可作为输出变量 `ALLUSER` 请求输出。
- **IGETSENSORID / IVGETSENSORID**：按传感器名在查找表 `jSensorLookUpTable` 中取得传感器 ID（Standard / Explicit 版本）。
- **GETSENSORVALUE / VGETSENSORVALUE**：按名称直接取得传感器当前值（Standard / Explicit 版本）。
- **sensorValues**：以传感器 ID 为下标的值数组，可与 ID 查询例程配合使用。

## 命令与 API

### 设置用户自定义值（Abaqus/Standard）
```fortran
      CALL SETALLUSER(userValue)
```
- 输入：`userValue` 本次调用要累加的值。
- 用途：在传热分析（heat transfer）所用的 Abaqus/Standard 用户子程序中定义随分析逐步累积的用户值；累积值经输出变量 `ALLUSER` 输出。
- （`userValue` 的累积语义细节在提取文本中仅有上述说明，更多参数说明在提取文本中缺失。）

### 传感器信息（Standard 与 Explicit）
```fortran
     character*80 mySensorName
     ...
     iMySensorID =  IGETSENSORID(mySensorName, jSensorLookUpTable )
     iMySensorID = IVGETSENSORID(mySensorName, jSensorLookUpTable )
     dMySensorValue = sensorValues(iMySensorID)
     ...
     dMySensorValue =   GETSENSORVALUE(mySensorName,
C                       jSensorLookUpTable, sensorValues )
     dMySensorValue =  VGETSENSORVALUE(mySensorName,
C                      jSensorLookUpTable, sensorValues )
```
- `IGETSENSORID(mySensorName, jSensorLookUpTable)` / `IVGETSENSORID(...)`：返回传感器 ID；`jSensorLookUpTable` 为传感器查找表。
- `sensorValues(iMySensorID)`：用 ID 从值数组中取当前值。
- `GETSENSORVALUE` / `VGETSENSORVALUE`：以函数形式按名称直接返回 `dMySensorValue`（double precision）。
- （各参数的逐项定义列表在提取文本中缺失；`jSensorLookUpTable`、`sensorValues` 由求解器传入相应用户子程序接口，需回原文页面核对。）

## 代码示例
```fortran
C  先取传感器 ID，再按 ID 读值；也可一步按名取值
      character*80 mySensorName
      mySensorName = 'MY_SENSOR'
      iMySensorID = IGETSENSORID(mySensorName, jSensorLookUpTable)
      dMySensorValue = sensorValues(iMySensorID)
C  等价的一步写法：
      dMySensorValue = GETSENSORVALUE(mySensorName,
C                    jSensorLookUpTable, sensorValues)
```
- **说明**：演示两种取传感器值的方式——ID 查询 + 数组索引，或直接 `GETSENSORVALUE` 按名取值；Explicit 对应 `IVGETSENSORID`/`VGETSENSORVALUE`。

## 常见误区
- **混淆产品版本**：`SETALLUSER` 仅限 Abaqus/Standard 传热分析子程序；传感器例程的 Standard/Explicit 版本名（有/无 `V` 前缀）不可混用。
- **未经查找表取 ID**：ID 必须通过 `IGETSENSORID`/`IVGETSENSORID` 由 `jSensorLookUpTable` 查得，不能臆造下标。
- **忘记请求 ALLUSER 输出**：`SETALLUSER` 的累积值只有在输出中请求变量 `ALLUSER` 时才可见。

## 要点速记
1. 传热分析中累积用户标量用 `SETALLUSER(userValue)`，输出变量名 `ALLUSER`。
2. 传感器按名查 ID：`IGETSENSORID`（Standard）/ `IVGETSENSORID`（Explicit）。
3. 按 ID 从 `sensorValues(...)` 数组取值，或直接用 `GETSENSORVALUE`/`VGETSENSORVALUE` 按名取值。
4. 例程名带 `V` 前缀的是 Abaqus/Explicit 版本。

## 关联
- **ch009 Model Data**：同属 General Utility Routines，模型级查询例程。
- **外部概念**：Abaqus 传感器（sensor）定义与 `*SENSOR`；输出变量 `ALLUSER`。
