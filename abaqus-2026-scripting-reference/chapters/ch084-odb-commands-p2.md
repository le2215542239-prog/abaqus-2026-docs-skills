# Chapter 084: C++ commands / Odb commands（2/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：RebarOrientation、SectionCategory、SectionPoint、SectorDefinition、UserData、UserXYData、Top level commands

## 核心要点
ODB C++ 命令第 2/2 部分：取向/截面分类等小对象，ODB 内保存 XY 数据的 UserData 机制，以及顶层命令（openOdb、upgradeOdb、isUpgradeRequiredForOdb、maxEnvelope/minEnvelope）。

## 关键概念
- **SectionCategory / SectionPoint**：`odb.SectionCategory(name, description)` 创建截面类别；`odb.sectionCategories()[name].SectionPoint(number, description)` 定义截面点，编号约定见梁/壳单元文档。用于梁壳结果在截面内的定位。
- **RebarOrientation**：成员 region（OdbSet）、csys（OdbDatumCsys）、axis=AXIS_1/2/3、angle——钢筋取向定义。
- **SectorDefinition**：循环对称模型信息：numSectors + symmetryAxis（对称轴上两点坐标）。
- **UserData / UserXYData**：`odb.userData().XYData(name, data, ...)` 把 X–Y 数据对存入 ODB；UserXYData 成员含 name、sourceDescription、contentDescription、positionDescription、xAxisLabel、yAxisLabel、legendLabel、description、data。
- **顶层命令**：不挂在对象上的全局函数。

## 命令与 API

### 顶层命令（Top level commands）
- `odb_Odb& openOdb(const odb_String& path, readOnly=false, readInternalSets=false)`：打开既有 .odb 文件，创建 Odb 对象。旧版本库抛 OdbError 并提示 `abaqus upgrade -job <new> -odb <old>`；过新版本库抛"Abaqus installation must be upgraded"。
- `upgradeOdb(...)`：把旧版 ODB 升级到当前版本。
- `isUpgradeRequiredForOdb(path)`：返回 Boolean，true 表示需要升级。
- `maxEnvelope(fields, invariant 或 componentLabel)` / `minEnvelope(...)`：对一组 fieldOutput 逐点取最大/最小包络；返回 `odb_SequenceFieldOutput`：第一个是极值场，第二个是极值来源场的索引（按传入列表顺序）。矢量/张量必须给不变量（MAGNITUDE/MISES/TRESCA/PRESS/INV3/MAX_PRINCIPAL/MID_PRINCIPAL/MIN_PRINCIPAL）或分量标签。**不接受关键字参数**（positional only）；异常 OdbError、TypeError。

### 其余对象
| 对象 | 路径/成员 |
| --- | --- |
| SectionCategory | `odb.SectionCategory(name, description)` |
| SectionPoint | `odb.sectionCategories()[name].SectionPoint(number, description)` |
| RebarOrientation | 只读成员：region、csys、axis、angle |
| SectorDefinition | 只读成员：numSectors、symmetryAxis |
| UserData | `odb.userData().XYData(name, data, sourceDescription='', contentDescription='', positionDescription='', legendLabel, xValuesLabel='', yValuesLabel='', axis1QuantityType, axis2QuantityType)`；异常 InvalidNameError |
| UserXYData | 只读成员：name、各 description、data |

## 代码示例
```cpp
// 打开 ODB（只读）并做多步场包络
odb_Odb& odb = openOdb("Job-1.odb", true);
odb_SequenceFieldOutput fields;      // 收集各帧 S 场
// ... 填充 fields ...
odb_SequenceFieldOutput env = maxEnvelope(fields, odb_Enum::MISES);
odb_FieldOutput& maxField = env.get(0);   // 最大 Mises 场
// 把 XY 曲线存进 ODB
odb.userData().XYData("curve-1", {{0.0, 0.0}, {1.0, 2.5}});
```
- **说明**：演示 openOdb 只读打开、maxEnvelope 返回值结构（索引场取来源）与 UserData 存曲线。

## 常见误区
- **给 maxEnvelope 用关键字传参**：该函数明确"takes no keyword arguments"，必须位置传参。
- **张量场不给比较依据**：矢量/张量必须提供 invariant 或 componentLabel 之一。
- **忽略第二个返回值**：包络结果第二场记录极值来源索引，丢弃它就失去了溯源能力。
- **直接打开旧版 ODB**：先用 isUpgradeRequiredForOdb 探测，必要时 upgradeOdb，否则 openOdb 抛 OdbError。

## 要点速记
1. 打开 ODB 先探测升级：isUpgradeRequiredForOdb → upgradeOdb → openOdb。
2. 只读分析传 readOnly=true，避免无意写库。
3. 包络函数返回"极值场 + 来源索引"两个 fieldOutput，按序取用。
4. 截面点编号遵循梁/壳单元编号约定，勿自造。
5. 存入 ODB 的 XY 数据用 `odb.userData().XYData`，会话级则用 session.XYData（见 ch073）。

## 关联
- **ch083（Odb commands 1/2）**：ODB 对象模型与 FieldOutput/FieldValue。
- **ch073（XY commands）**：Python 侧 XYData 对象与会话仓库。
- **外部概念**：`abaqus upgrade` 命令行、包络图（envelope plot）。
