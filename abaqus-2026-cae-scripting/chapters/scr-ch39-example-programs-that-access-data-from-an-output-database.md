# Chapter scr-39: Accessing an Output Database / Example programs that access data from an output database（C++）

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：odbMaxMises.C / odbWrite（C++）/ odbDump / odbFilter.C / stressRange（C++）/ felbow.C

## 核心要点
C++ 版 ODB 示例程序目录：最大 Mises 搜索（用 bulk data）、从零建库、整库转储（dump）、按帧间隔瘦身（filter）、多工况应力范围（包络）、FELBOW 弯管后处理。均用 `abaqus fetch` 取回、`abaqus make` 编译。

## 关键概念
- **odbMaxMises.C**：`abaqus odbMaxMises.exe -odb viewer_tutorial.odb [-elset " ALL ELEMENTS"]`；与 Python 版逻辑相同但用 `bulkDataBlocks()` + `bulkData.mises()` 数组直接取 Mises，性能优先；用 `fieldRep.isMember(Stress)` 判存在、`elementSets().isMember(name)` 校验集合。
- **odbWrite（C++）**：完整建库——`#include <odb_API.h>/<odb_MaterialTypes.h>/<odb_SectionTypes.h>`，`ABQmain` 中建 ODB、材料、壳截面、SectionCategory、Part/节点/单元、Instance、场（U 向量 + S 张量两层 section point）、历史数据，并读历史做运算写回、`odb.save()`。
- **odbDump**：打印 ODB 全部内容的转储工具，命令行指定库名。
- **odbFilter.C**：按用户给定的帧间隔把各 step 的帧复制到新 ODB 以减小体积；首末帧总是保留（如 100 帧、间隔 37 → 复制 0、37、74、100 帧）；配套示例 `ringshell.inp`。
- **stressRange（C++）**：`step.getFrame(iter.currentValue())` 遍历 load case → `stressField.getScalarField("S11")` → `maxEnvelope(sFields) - minEnvelope(sFields)` → `step.Frame(0, 0, "Stress Range")` + `rangeFrame.FieldOutput(range, "S11 Range")` + `odb.save()`。
- **felbow.C**：FELBOW 的 C++ 版；先 `abaqus make job=felbow.C` 编译链接（自动与共享库/接口库链接成可执行），再 `abaqus felbow <filename.odb>` 运行；选项 2 需要 COORD 输出。

## 命令与 API
- 取回：`abaqus fetch job=odbMaxMises.C` / `odbWrite` / `odbDump` / `odbFilter.C` / `stressRange` / `felbow.C`。
- 编译：`abaqus make job=felbow.C`。
- 关键调用：`bulkData.mises()`、`bulkData.elementLabels()`、`bulkData.integrationPoints()`、`field.getSubset(myElset)`、`step.getFrame(loadCase)`、`maxEnvelope/minEnvelope(odb_SequenceFieldOutput&)`。

## 代码示例
```cpp
// stressRange：多工况 S11 应力范围
odb_SequenceFieldOutput sFields;
odb_LoadCaseRepositoryIT iter(step.loadCases());
for (iter.first(); !iter.isDone(); iter.next()) {
    odb_Frame frame = step.getFrame(iter.currentValue());
    odb_FieldOutput& stressField = frame.fieldOutputs()["S"];
    sFields.append(stressField.getScalarField("S11"));
}
odb_SequenceFieldOutput maxFields = maxEnvelope(sFields);
odb_SequenceFieldOutput minFields = minEnvelope(sFields);
odb_FieldOutput range = maxFields.get(0) - minFields.get(0);
odb_Frame rangeFrame = step.Frame(0, 0, "Stress Range");
rangeFrame.FieldOutput(range, "S11 Range");
odb.save();
```
- **说明**：C++ 版包络运算——序列收集各工况标量场，max/min 包络相减得范围场并写回。

## 常见误区
- **忘记 `abaqus make`**：C++ 程序必须先编译链接成可执行（入口 ABQmain），不能像 Python 脚本直接跑。
- **felbow 选项 2 缺 COORD**：积分点坐标未输出时投影模式不可用。
- **含空格参数不加引号**：`-elset " ALL ELEMENTS"` 须双引号。
- **odbFilter 误以为均匀抽帧**：首末帧强制保留，间隔从 0 起算。

## 要点速记
1. 用 `abaqus fetch job=<名>` 取 C++ 源，`abaqus make job=<名>.C` 编译。
2. 大模型极值搜索用 `bulkDataBlocks()` + `mises()` 数组。
3. 用 `maxEnvelope − minEnvelope` 求多工况范围。
4. 用 odbFilter 思路按帧间隔瘦身大 ODB。
5. 用 `isMember` 先校验仓库键再取对象。

## 关联
- **scr-ch28**：对应 Python 版示例脚本。
- **scr-ch36/37**：写库与运算 API 的完整说明。
- **外部概念**：Fortran FELBOW 的 C++ 等价物；命令行可执行后处理工具链。
