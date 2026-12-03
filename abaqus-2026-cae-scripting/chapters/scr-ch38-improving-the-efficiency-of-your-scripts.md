# Chapter scr-38: Accessing an Output Database / Improving the efficiency of your scripts（C++）

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Creating objects to hold loop counters / Creating objects to hold temporary variables / Using references to objects

## 核心要点
C++ ODB 程序的三条提速法则：把循环上限缓存成整数、把循环内反复访问的容器缓存成对象、接收 API 返回值时用引用避免拷贝构造。

## 关键概念
- **缓存循环计数器**：`for (int i=0; i < nodeSequence.size(); i++)` 每轮都重新计算 `size()`；改为 `int numNodes = nodeSequence.size();` 再循环。前提：循环期间上限不变。
- **缓存临时容器**：循环内每次调用 `strainField.values()` 都会重建 FieldValue 序列（大模型显著变慢）；在循环外取一次 `const odb_SequenceFieldValue& seqStrainVal = strainField.values();`。同理 `odb_SequenceFrame& frameRepository = step1.frames();` 缓存帧仓库后按下标取帧。
- **用引用接收**：许多 API 方法返回对象引用；写成 `odb_Instance& instance = ...instances()["PART-1-1"]` 不产生拷贝；写成 `odb_Instance instance = ...`（去掉 `&`）则触发拷贝构造。同理 `const odb_SequenceNode& nodeSequence = myInstance.nodes();`。
- **load case 帧例外**：访问 load case 帧不会创建帧仓库，无此性能损失。

## 代码示例
```cpp
// 慢：循环内反复重建序列
for (int loc = 0; loc < seqStressVal.size(); loc++) {
    ...
    const odb_SequenceFieldValue& seqStrainVal = strainField.values(); // 每轮重建!
}
// 快：循环外缓存
const odb_SequenceFieldValue& seqStressVal = stressField.values();
const odb_SequenceFieldValue& seqStrainVal = strainField.values();
int numFV = seqStressVal.size();
for (int loc = 0; loc < numFV; loc++) {
    const odb_FieldValue stressVal = seqStressVal[loc];
    if (stressVal.mises() > stressCap) {
        const odb_FieldValue strainVal = seqStrainVal[loc];
        // ...
    }
}
```
- **说明**：Mises 超限时打印应变的示例——把两个 `values()` 序列与上限都提到循环外。

## 常见误区
- **引用去 `&` 接收**：`odb_Instance instance = ...` 会拷贝整个对象；保持 `odb_Instance&`。
- **循环条件里调 API 方法**：`i < sequence.size()` 每次都重算；先存局部 int。
- **循环内取 `field.values()` / `step.frames()`**：每次都重建容器；循环外缓存。
- **担心 load case 帧访问**：`getFrame(loadCase=...)` 不建仓库，无需缓存。

## 要点速记
1. 循环上限先存 `int numNodes = seq.size();`。
2. 循环外缓存 `values()`、`frames()` 等容器引用。
3. 接收 API 返回值一律用引用（`Type&` / `const Type&`），避免拷贝构造。
4. 大模型遍历优先考虑 bulk data（见 scr-ch35）。

## 关联
- **scr-ch35**：bulkDataBlocks 与 values 的性能取舍。
- **scr-ch27**：FieldOutput 运算优于 FieldValue 循环（同一思想）。
- **外部概念**：C++ 引用语义与拷贝构造开销；循环不变量外提（loop hoisting）。
