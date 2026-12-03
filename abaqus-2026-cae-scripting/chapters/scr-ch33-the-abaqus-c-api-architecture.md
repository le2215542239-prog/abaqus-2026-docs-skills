# Chapter scr-33: Accessing an Output Database / The Abaqus C++ API architecture

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Class naming convention / Constructors / Header files

## 核心要点
C++ API 的三条架构约定：类名一律 `odb_` 前缀防命名冲突；构造器分持久/非持久/大批量三类，命名规则不同；头文件名与类名相同，`odb_API.h` 总揽全部。

## 关键概念
- **类命名**：所有类以 `odb_` 开头（如 `odb_String`、`odb_FieldValue`），避免与用户代码命名冲突。
- **非持久对象构造器**：标准 C++ 构造器，如 `odb_String partName("New_Part");`。
- **持久对象构造器**：在既有 API 对象上调用**首字母大写**的方法，方法名即所建对象名，如 `step1.Frame(2, 1.3, "frame 2 of step1 at time 1.3")`；对象也可用小写版方法名取回：`step1.frames(1)`。
- **大批量对象例外**：为效率，node/element/field value 不用大写构造器，而用 `addNodes`/`addElements`/`addData`：
  - `part1.addNodes(nodeLabels, coordinates, nodeSetName);`
  - `const odb_SequenceNode& nodeSeq = part1.nodes();`
  - `odb_Node node1 = part1.nodes(1);`
- **头文件约定**：文件名 = 类名（`odb_FieldValue` 声明于 `odb_FieldValue.h`）；`odb_API.h` 包含使用 API 所需全部头文件；个别类需额外头文件。

## 命令与 API
| 对象类别 | 创建方式 | 例 |
| --- | --- | --- |
| 非持久对象 | 标准 C++ 构造器 | `odb_String partName("New_Part")` |
| 持久对象 | 大写首字母方法 | `step1.Frame(2, 1.3, "...")` |
| 大批量对象 | `addNodes`/`addElements`/`addData` | `part1.addNodes(labels, coords, setName)` |
| 取回持久对象 | 小写方法/容器 | `step1.frames(1)` |

## 常见误区
- **用标准构造器建持久对象**：持久对象必须由父对象的大写方法创建，不能 `new`。
- **对 node/element 找大写构造器**：它们走 `addNodes`/`addElements`/`addData` 批量接口。
- **只包含单个类头文件**：直接 `#include <odb_API.h>` 最稳妥。

## 要点速记
1. 认准 `odb_` 前缀定位 API 类。
2. 持久对象用大写构造器方法创建、小写方法取回。
3. 大批量对象（节点/单元/场值）用 add* 批量方法。
4. 头文件按类名命名；包含 `odb_API.h` 一次到位。

## 关联
- **scr-ch30**：手册中 Path/Prototype 文档约定（大写构造器的文档呈现）。
- **scr-ch34**：`odb_String`/`odb_Sequence*` 等 utility 类。
- **外部概念**：工厂方法模式；命名空间替代方案（前缀防冲突）。
