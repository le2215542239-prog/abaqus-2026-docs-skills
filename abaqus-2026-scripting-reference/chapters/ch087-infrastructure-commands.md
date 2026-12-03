# Chapter 087: C++ commands / Infrastructure commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：BaseException object、Repository object、RepositoryIterator object、Sequence object、String object、Union object

## 核心要点
ODB C++ 接口的基础设施类型：异常基类、仓库（Repository）与迭代器、序列、字符串、联合类型。所有其他 ODB C++ 命令的签名都建立在这些类型之上。

## 关键概念
- **odb_BaseException**：捕获 ODB 中抛出的所有异常；`UserReport()` 返回错误描述字符串。用法：`catch (odb_BaseException& exc)`。
- **odb_Repository**：按名存取对象的容器；`operator[](name)` 取下标访问（char* 或 odb_String）。**不检查键是否存在**，需谨慎使用。
- **odb_TypeRepositoryIT**：仓库迭代器，`odb_TypeRepositoryIT(const odb_TypeRepository& repository)` 构造。
- **odb_SequenceType**：序列类型（如 odb_SequenceDouble、odb_SequenceInt、odb_SequenceElement）；构造空序列，可选 `intialSize`（预分配内存，默认 0）；odb_SequenceElement 另可传 `instance` 或 `assembly`（二者互斥）。
- **odb_String**：字符串包装；`odb_String(const char*)` 或空构造；凡接受 odb_String 的接口都可直接传 char*。
- **odb_Union**：可存多种类型的联合；`type()` 返回当前类型：odb_UNION_INT / odb_UNION_FLOAT / odb_UNION_DOUBLE / odb_UNION_BOOL / odb_UNION_STRING；异常 odbException。

## 命令与 API

| 类型 | 关键接口 | 说明 |
| --- | --- | --- |
| odb_BaseException | `odb_String UserReport() const` | 所有 ODB 异常的基类 |
| odb_Repository | `operator[](odb_string name) const` | 返回仓库中该名对象；无越界/存在性检查 |
| odb_TypeRepositoryIT | 构造函数传仓库引用 | 遍历仓库 |
| odb_SequenceType | `odb_SequenceType(intialSize=0)` | odb_SequenceElement 可用 instance/assembly 限定归属 |
| odb_String | `odb_String(const char*)` / `odb_String()` | 与 char* 互通 |
| odb_Union | `odb_UnionType type()` | 判断当前承载类型 |

## 代码示例
```cpp
#include <odb_API.h>
// 遍历材料仓库并安全取异常信息
odb_MaterialRepository& mats = materialApi.materials();
odb_MaterialRepositoryIT it(mats);
for (it.first(); !it.isDone(); it.next())
    process(it.currentValue());
try {
    odb_String s("Steel");
    double E = 210000.0;
    odb_Union u = E;                 // 联合承载 Double
    if (u.type() == odb_UNION_DOUBLE)
        use(u);
} catch (odb_BaseException& exc) {
    std::cerr << exc.UserReport().cString();
}
```
- **说明**：演示仓库迭代器循环模式、odb_Union 类型判别与 BaseException 捕获。迭代器接口（first/isDone/next）为惯用法，具体方法名以原页面为准。

## 常见误区
- **用 `operator[]` 取不存在的键**：仓库下标访问不做检查，键缺失行为未定义——先迭代确认或用更安全的访问方式。
- **混淆 `intialSize` 拼写**：文档原文即 `intialSize`（非 initialSize）。
- **odb_Union 不判 type 就取值**：先查 `type()` 再按对应类型解释，避免类型混淆。
- **odb_SequenceElement 同时传 instance 与 assembly**：两个可选参数互斥。

## 要点速记
1. 异常处理统一 `catch (odb_BaseException&)`，用 `UserReport()` 取描述。
2. 遍历仓库用 `odb_TypeRepositoryIT`，不要依赖下标检查。
3. 接受 odb_String 的地方直接传 char* 即可。
4. odb_Union 先判 type 再用。
5. 预分配序列用 `intialSize`（注意原文拼写）。

## 关联
- **ch083/ch084（Odb commands）**：所有 Odb 对象通过 Repository 访问、Sequence 传数据。
- **ch074–ch082**：材料/幅值/连接器命令签名中的 odb_String、odb_SequenceDouble、odb_Union 均由本章定义。
- **外部概念**：Abaqus ODB C++ API 头文件 odb_API.h。
