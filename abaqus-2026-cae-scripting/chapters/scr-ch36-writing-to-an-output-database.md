# Chapter scr-36: Accessing an Output Database / Writing to an output database（C++）

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Creating a new output database / Writing model data / Writing results data / Writing field output data / Default display properties / Writing history output data / Exception handling（均为 C++ 版）

## 核心要点
C++ 从零建 ODB：`Odb(...)` 构造 → 写模型（Part/addNodes/addElements/Instance/集合/Material/Section）→ 写结果（Step/Frame/FieldOutput.addData、HistoryPoint/HistoryRegion/HistoryOutput.addData）→ `odb.save()`；异常用 `odb_BaseException` 捕获。

## 关键概念
- **`odb_Odb& odb = Odb("myData","derived data","test problem","testWrite.odb");`**：构造空库并自动建 RootAssembly；`odb.save()` 保存。
- **Part/Instance**：`odb.Part("part-1", odb_Enum::THREE_D, odb_Enum::DEFORMABLE_BODY)`；节点单元只能加到 Part（先建网格后实例化）；`odb.rootAssembly().Instance("part-1-1", part1)`，可给局部坐标系。
- **批量加网格**：`part1.addNodes(nodeLabels, coordinates, nodeSetName)`；`part1.addElements(elLabels, connect, "S4R", "s4_els", shellCat)`（connect 为 `odb_SequenceSequenceInt`）。
- **集合**：`instanceA.ElementSet("elSetA", eLabelsA)`；装配级节点集须带实例名：`rootAssy.NodeSet("nodeSetRA", namesRA, nodeLabelsRA)`。
- **材料/截面须 extendApi**：`odb_MaterialApi materialApi; odb.extendApi(odb_Enum::odb_MATERIAL, materialApi);` 然后 `materialApi.Material(name)` + `material.Elastic(table, "ISOTROPIC")`；截面同理用 `odb_SectionApi` + `odb_Enum::odb_SECTION`，`sectionApi.HomogeneousSolidSection(...)`；材料不存在会抛异常。
- **Step/Frame**：`odb.Step("s1","Perturbation Step", odb_Enum::TIME)`（域 TIME/FREQUENCY/MODAL，可选 timePeriod 与 previousStepName）；`step2.Frame(1, 0.3, "first frame")`。
- **FieldOutput**：`frameOne.FieldOutput("S","stress tensor", odb_Enum::TENSOR_3D_FULL, compLabels, invariants)`；`addData(position, instance, labels, data, sectionPoint)`；数据用 `odb_SequenceSequenceFloat`；`localCoordSystem` 单个变换作用于全部值，列表则须与数据等长。
- **History**：`odb_HistoryPoint hPoint1(instanceA.elements(0))` → `step1.HistoryRegion("ElHist","output at element", hPoint1)` → `hr1.HistoryOutput("S11","one component")` → 三种 addData 形式：`addData(0.001, 0.1)`（单点）、`addData(timeSeq, valueSeq)`、`addData(odb_SequenceSequenceFloat)`。
- **默认显示**：`step1.setDefaultField(tensorField)` / `step1.setDefaultDeformedField(vectorField)`；deformed 不能用不变量或分量；逐 step 设置。
- **异常**：`catch(odb_BaseException& exc)`，`exc.UserReport().CStr()` 取 Abaqus 错误消息。

## 代码示例
```cpp
odb_Odb& odb = Odb("myData","derived data","test problem","testWrite.odb");
odb_Part& part1 = odb.Part("part-1", odb_Enum::THREE_D, odb_Enum::DEFORMABLE_BODY);
part1.addNodes(nodeLabels, coordinates, "nset-1");
part1.addElements(elLabels, connect, "S4R", "s4_els", shellCat);
odb_Instance& instanceA = odb.rootAssembly().Instance("part-1-1", part1);
odb_Step& step2 = odb.Step("sT", "Time domain analysis", odb_Enum::TIME, 1.0);
odb_Frame frameOne = step2.Frame(1, 0.3, "first frame");
odb_FieldOutput& vectorField = frameOne.FieldOutput("U", "displacement vector",
    odb_Enum::VECTOR, vectorCompLabels, vectorInvar);
vectorField.addData(odb_Enum::NODAL, instanceA, labels2, vecDat);
step2.setDefaultDeformedField(vectorField);
odb.save();
```
- **说明**：C++ 建库最小链条，数据容器用 `odb_SequenceInt`/`odb_SequenceSequenceFloat`。

## 参考表
分量与不变量表与 Python 版一致（VECTOR→MAGNITUDE；TENSOR_3D_FULL→MISES/TRESCA/PRESS/INV3/三主值；PLANAR 另含 INPLANE/OUTOFPLANE 主值），见 scr-ch26。

## 常见误区
- **先截面后材料**：`HomogeneousSolidSection` 要求材料已存在，否则抛异常。
- **装配级集合缺实例名**：标签仅在实例内唯一，`rootAssy.NodeSet` 必须传实例名序列。
- **历史 addData 长度不齐**：frameValue 与 value 数目必须相等。
- **不 catch `odb_BaseException`**：openOdb 失败会以异常形式抛出。
- **给实例加网格**：节点/单元只能加到 Part。

## 要点速记
1. 用 `Odb(...)` 建库、`save()` 保存、`ABQmain` 入口。
2. 材料/截面先 `extendApi` 再创建。
3. 场数据：FieldOutput 构造 + `addData(position, instance, labels, data[, sectionPoint])`。
4. 历史数据：HistoryPoint→HistoryRegion→HistoryOutput→三种 addData 之一。
5. 用 `setDefaultField`/`setDefaultDeformedField` 控制 CAE 默认显示。
6. 用 try/catch(`odb_BaseException&`) 包住 ODB 操作。

## 关联
- **scr-ch26**：Python 版写 ODB，API 一一对应。
- **scr-ch35**：C++ 读路径。
- **scr-ch39**：完整 C++ 写库示例程序。
- **外部概念**：C++ 异常处理（try/catch/…）；引用返回语义。
