# Chapter scr-35: Accessing an Output Database / Reading from an output database（C++）

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：tutorial ODB / Making the Odb commands available / Opening an output database / Reading model data / Reading results data / Reading field output data / Using bulk data access / Using regions to read a subset / Reading history output data / 场数据读取示例（均为 C++ 版）

## 核心要点
C++ 读 ODB 的完整链条：`#include <odb_API.h>` → `odb_Odb& odb = openOdb("...")` → 容器+迭代器遍历模型与结果数据；场数据两种读法——`values()`（FieldValue 序列，逐位置）与 `bulkDataBlocks()`（FieldBulkData 批量数组，性能更高）。

## 关键概念
- **必备头文件**：`odb_API.h`；用材料/截面再加 `odb_MaterialTypes.h`、`odb_SectionTypes.h`。
- **打开**：`odb_Odb& odb = openOdb("viewer_tutorial.odb");`（返回引用）。
- **模型数据**：`odb.rootAssembly()`；实例 `rootAssy.instances()["PART-1-1"]`；`instance.embeddedSpace()` 返回 `odb_Enum::odb_DimensionEnum`（THREE_D/TWO_D_PLANAR/AXISYMMETRIC）；节点 `instance.nodes()`→`odb_SequenceNode`，`node.coordinates()` 返回 `const float* const`；单元 `element.connectivity(numNodes)` 返回 `const int* const`。
- **集合/面**：`instance.nodeSets()["TOP"]` 得 `odb_Set&`；`set.nodes()`、`surface.elements()`、`surface.faces()`；装配级集合按实例名索引：`aSurface.instanceNames()` → `aSurface.elements(iName)`。
- **材料**：须先扩展 API——`odb_MaterialApi materialApi; odb.extendApi(odb_Enum::odb_MATERIAL, materialApi);` 再经 `materialApi.materials()` 遍历；`elastic.hasValue()` 判空。
- **场数据**：`lastFrame.fieldOutputs()` 仓库 + `odb_FieldOutputRepositoryIT` 迭代列变量名；`field.values()`→`odb_SequenceFieldValue`，`val.data(numComp)` 返回该位置数据数组指针。
- **Bulk 访问**：`disp.bulkDataBlocks()`→`odb_SequenceFieldBulkData`；块方法：`length()`（输出位置数）、`width()`（每位置分量数）、`data()`、`nodeLabels()`/`elementLabels()`/`integrationPoints()`、`numberOfElements()`、`sectionPoint()`、`baseElementType()`；每单元积分点数 = `length()/numberOfElements()`。
- **getSubset**：`field.getSubset(set)` / `getSubset(odb_Enum::INTEGRATION_POINT)` / `getSubset("CAX4")`，可链式；ELEMENT_NODAL/CENTROID 无数据时从积分点外推。
- **历史**：与 Python 相同结构——step 下 `historyRegions` 仓库，HistoryOutput 含 (frameValue, value) 序列（时域 stepTime、频域 frequency、模态 mode）。

## 代码示例
```cpp
odb_FieldOutput& disp = lastFrame.fieldOutputs()["U"];
const odb_SequenceFieldBulkData& seqBulk = disp.bulkDataBlocks();
for (int iblock = 0; iblock < seqBulk.size(); iblock++) {
    const odb_FieldBulkData& bulkData = seqBulk[iblock];
    int numNodes = bulkData.length();
    int numComp  = bulkData.width();
    float* data       = bulkData.data();
    int* nodeLabels   = bulkData.nodeLabels();
    for (int node = 0, pos = 0; node < numNodes; node++) {
        cout << "Node = " << nodeLabels[node] << " U = ";
        for (int comp = 0; comp < numComp; comp++)
            cout << data[pos++] << "  ";
        cout << endl;
    }
}
```
- **说明**：bulk 方式一次性拿到整块 float 数组与标签数组，避免逐 FieldValue 对象遍历。

## 常见误区
- **FieldValue 逐对象读大模型**：C++ 版 FieldValue 访问将废弃，性能差；大量数据用 `bulkDataBlocks()`。
- **小数据量也用 bulk**：访问位置少于块内单元/节点数时非 bulk 反而更快；随机访问跨块也应选非 bulk。
- **读材料忘 extendApi**：不经 `extendApi(odb_Enum::odb_MATERIAL, ...)` 无法访问材料仓库。
- **把历史挂到 frame**：历史输出在 step 的 historyRegions 下。

## 要点速记
1. 开头包含 `odb_API.h`（必要时加 MaterialTypes/SectionTypes）。
2. 用 `openOdb` 返回的引用与 `XxxRepositoryIT` 迭代器探查结构。
3. 大批量场数据用 `bulkDataBlocks()`，零星/随机访问用 `values()`。
4. 用 `getSubset` 链式过滤：elementType → position → region。
5. 读材料前先 `extendApi`。
6. 历史数据在 step 下按 HistoryRegion 组织。

## 关联
- **scr-ch25**：Python 版同内容，路径可互译。
- **scr-ch34**：所用容器/迭代器类定义。
- **scr-ch38**：效率技巧的进一步展开。
- **外部概念**：数据块（SoA）vs 对象序列（AoS）的性能取舍。
