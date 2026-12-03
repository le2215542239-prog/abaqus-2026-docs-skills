# Chapter scr-30: Accessing an Output Database / Abaqus Scripting Interface documentation style

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：How the commands are ordered / Access / Path / Prototype / Return value / How the object model relates to commands（C++ 版）

## 核心要点
教你看懂《Abaqus Scripting Reference Guide》的条目结构：每个对象按 **Access**（如何取到实例）、**Path**（构造器的挂载路径）、**Prototype**（C++ 原型/签名）、**Return value**（返回值）组织；参考手册章节按功能字母排序。

## 关键概念
- **Access**：对象实例在数据模型中的位置描述，如 `odb.steps()[name].frames(i).fieldOutputs()[name]`；C++ 中对应逐层取容器再按键索引。
- **Path**：仅构造器有——创建对象的方法路径；C++ 约定**构造器首字母大写**（如 `frame.FieldOutput(...)`），操作型方法首字母小写。
- **Prototype**：返回类型 + 方法名 + 参数列表；必选参数在前，默认参数在后并给出默认值。例：`odb_Frame Frame(int incrementNumber, float frameValue, const odb_String& description="")`。
- **Return value**：所有命令都有返回值；构造器总是返回所建对象的引用；抛异常时不返回值。
- **手册排序**：章节按功能（对应 CAE 模块/toolset）字母序；章内主对象在前、其余字母序；不依附对象的独立方法（如 `evaluateMaterial()`）列章末。
- **C++ 对象模型路径**：`odb.steps()["10 hz"].frames.get(3).fieldOutputs()["U"].values(47)`——容器用 `()` 方法取，键用 `[]`，序列用 `.get(i)`。

## 命令与 API
| 文档小节 | 内容 | C++ 例 |
| --- | --- | --- |
| Access | 取实例的路径 | `odb.parts()["PART-1-1"]` |
| Path | 构造器挂载点 | `odb.steps()[name].frames(i).FieldOutput` |
| Prototype | 签名与默认值 | `Frame(int incrementNumber, float frameValue, const odb_String& description="")` |
| Return value | 返回类型 | 构造器返回对象引用 |

## 代码示例
```cpp
// 按 Access 描述逐层取 FieldOutput
odb_StepContainer stepCon = odb.steps();
odb_Step step = stepCon["Side load"];
odb_SequenceFrame frameSeq = step.frames();
odb_Frame lastFrame = frameSeq.get(frameSeq.size() - 1);
odb_FieldOutputContainer fieldCon = lastFrame.fieldOutputs();
odb_FieldOutput field = fieldCon["S"];
odb_FieldOutput iPointFieldData = field.getSubset(odb_Enum::INTEGRATION_POINT);
odb_SequenceInvariant myInvariants = field.validInvariants();
```
- **说明**：演示 C++ 接口"容器 → 键索引 → 序列 .get()"的固定访问模式，以及 `getSubset`/`validInvariants` 用法。

## 常见误区
- **大小写不分**：C++ API 中构造器大写开头、操作方法小写开头，看错会找不到方法。
- **读 ODB 时找构造器**：读取场景下对象随 `openOdb` 已存在，无需构造器；只有写入/创建 ODB 才用 Path 里的构造器。
- **忽略异常语义**：语句抛异常时命令无返回值，不能假设返回值可用。

## 要点速记
1. 查手册先看 Access 确定取对象路径。
2. 写入场景用 Path 找构造器；读取场景直接按键取。
3. Prototype 中默认参数列在最后，照默认值可省略。
4. 记住 C++ 命名约定：构造器大写、方法小写。
5. C++ 访问链：`container = obj.members()` → `container["key"]` / `seq.get(i)`。

## 关联
- **scr-ch23**：Python 版对象模型与命令对应关系。
- **scr-ch31**：C++ 版对象模型细节。
- **外部概念**：API 文档的接口契约式描述（Access/Path/Prototype 三元组）。
