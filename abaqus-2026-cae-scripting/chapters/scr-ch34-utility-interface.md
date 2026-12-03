# Chapter scr-34: Accessing an Output Database / Utility interface

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Utility interface classes / Utility interface examples

## 核心要点
C++ ODB API 不使用 STL，而是自带 utility 类族：`odb_String`（字符串）、`odb_Sequence*`（有序容器）、`*Repository`（按名取对象的仓库）及配套迭代器。掌握这三类是写 C++ 后处理程序的基础。

## 关键概念
- **`odb_String`**：存储/传递字符串，支持追加与修改；转 C 字符串用 `.CStr()`。
- **`odb_Sequence*`**：有序容器，可追加与检索。基本类型序列：`odb_SequenceInt`、`odb_SequenceFloat`、`odb_SequenceString`、`odb_SequenceInvariant`、`odb_SequenceElementFace`；序列的序列：`odb_SequenceSequenceFloat`、`odb_SequenceSequenceSequenceFloat`、`odb_SequenceSequenceInt`、`odb_SequenceSequenceElementFace`；Abaqus 对象序列：`odb_SequenceNode`、`odb_SequenceElement`、`odb_SequenceFieldValue`、`odb_SequenceFrame`、`odb_SequenceSectionPoint`、`odb_SequenceLoadCase`。
- **Repositories**：按名称存取对象的仓库，由 API 创建——**用户只能检索不能写入**；用迭代器遍历。包括 `odb_PartRepository`、`odb_FieldOutputRepository`、`odb_SectionCategoryRepository`、`odb_HistoryRegionRepository`、`odb_SetRepository`、`odb_HistoryOutputRepository`、`odb_StepRepository`、`odb_InstanceRepository`。
- **迭代器模式**：`XxxRepositoryIT iter(repo); for (iter.first(); !iter.isDone(); iter.next())`，取 `iter.currentKey()` / `iter.currentValue()`。

## 命令与 API
```cpp
// String
odb_String type = stressField.baseElementTypes()[0];
odb_String elementType = odb_String("Element type is ") + type;
cout << elementType.CStr() << endl;

// Sequence：取表面在指定实例上的面列表并逐面复制
odb_Set& mySurface = rootAssy.surfaces()["TARGET"];
const odb_SequenceElementFace allFaces = mySurface.faces("PART-1-1");
odb_SequenceSequenceElementFace newFaces;
for (int i = 0; i < allFaces.size(); i++) {
    odb_SequenceElementFace newList;
    for (int j = 0; j < allFaces[i].size(); j++)
        newList.append(allFaces[i][j]);   // odb_Enum::odb_ElementFaceEnum
    newFaces.append(newList);
}

// Repository 迭代
odb_StepRepository stepCon = odb.steps();
odb_StepRepositoryIT iter(stepCon);
for (iter.first(); !iter.isDone(); iter.next()) {
    cout << "step name : " << iter.currentKey().CStr() << endl;
    const odb_Step& step = iter.currentValue();
    cout << "step description : " << step.description().CStr() << endl;
}
```
- **说明**：三类 utility 的典型用法——字符串拼接输出、嵌套面序列复制、仓库迭代器遍历所有 step。

## 常见误区
- **拿 STL 容器套**：API 返回的是 `odb_Sequence*`，用 `.size()`/`.append()`/`[]`，不是 `std::vector`。
- **试图向 repository 写入**：仓库由 API 创建，用户只读；创建对象走构造器方法。
- **忘记迭代器三段式**：`first()`/`isDone()`/`next()` 缺一不可，顺序错了会漏项或死循环。
- **`cout << odb_String`**：须先 `.CStr()` 转换。

## 要点速记
1. 字符串一律用 `odb_String`，输出用 `.CStr()`。
2. 有序数据用对应 `odb_Sequence*` 类型，嵌套列表用 SequenceSequence*。
3. 按名取对象用 `odb.xxx()["name"]` 仓库；遍历用 `XxxRepositoryIT` 迭代器。
4. 仓库只读；创建对象用父对象的大写构造器方法。

## 关联
- **scr-ch33**：类命名与构造器约定。
- **scr-ch35/36**：读/写代码中大量用到这些容器。
- **外部概念**：迭代器模式；仓库（Repository）模式；C++ 前置 STL 时代的自定义容器库。
