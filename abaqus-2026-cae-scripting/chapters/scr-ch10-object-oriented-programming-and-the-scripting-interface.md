# Chapter scr-10: Using the Abaqus Scripting Interface / Object-oriented programming and the Abaqus Scripting Interface

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：The Abaqus Scripting Interface and methods；The Abaqus Scripting Interface and members；Object-oriented programming and the Abaqus Scripting Interface—a summary

## 核心要点
把面向对象术语映射到 ASI：方法（含 constructor）、只读成员与 `setValues()` 修改机制，以及用 `__members__`/`__methods__` 做对象内省。

## 关键概念
- **方法**：ASI 大多数命令是对象的方法，如 `session.viewports['Viewport-1'].setValues(width=50)`。
- **constructor**：创建对象的方法，名字大写开头且通常与所建类型同名（`session.Viewport(...)` 建 Viewport 对象）；有些对象无 constructor（如 `Vertex`），随宿主对象创建而创建。
- **成员（member）**：对象封装的数据，如 Viewport 的 `width`；**成员只读**，直接赋值抛 `TypeError: readonly Attribute`，必须用 `setValues()` 修改。
- **类型约定**：类型名与 constructor 大写开头；操作对象的方法小写开头。
- **内省**：`obj.__members__` 列成员名，`obj.__methods__` 列方法名。

## 命令与 API
- `obj.setValues(member=value)` — 修改只读成员的唯一途径。
- `session.viewports['myViewport'].__members__` / `.__methods__` — 列出成员/方法。
- `type(mySection)` → `<type 'HomogeneousSolidSection'>` — 查看对象类型。
- `getattr(mySection, member)` — 配合 `__members__` 遍历打印每个成员值。
- 典型访问：参考文档 Access 行 + 成员/方法；constructor 用 Path 行。

## 代码示例
```python
import section
shellSection = mdb.models['Model-1'].HomogeneousShellSection(
    name='Steel Shell', thickness=1.0, material='Steel')
print('Original shell section thickness = ', shellSection.thickness)  # 1.0
shellSection.setValues(thickness=2.0)          # 改只读成员
# myShell.thickness = 2.0  → TypeError: readonly Attribute

mySection = mdb.models['Model-1'].HomogeneousSolidSection(
    name='solidSteel', material='Steel', thickness=1.0)
for member in mySection.__members__:
    print('mySection.%s = %s' % (member, getattr(mySection, member)))
# mySection.category = SOLID / dimension = THREE_DIM / layout = HOMOGENEOUS ...

# 无 constructor 的对象：Vertex 随 Part 创建
print(mdb.models['Model-1'].parts['Part-1'].vertices[0].pointOn)
```
- **说明**：演示 constructor 建对象、`setValues` 改成员、成员遍历内省与成员对象（顶点）访问。

## 常见误区
- **直接给成员赋值**：`myShell.thickness = 2.0` 抛 `TypeError: readonly Attribute`；改成员一律 `setValues(thickness=2.0)`。
- **以为所有对象都能 new**：`Vertex` 这类对象没有 constructor，只能由宿主（Part 几何）创建后访问。
- **大小写混淆**：constructor 大写、普通方法小写；看错会误以为 `setValues` 能创建对象。

## 要点速记
1. 用 `setValues()` 改任何 ASI 对象成员，绝不直接赋值。
2. 用 `obj.__members__` 与 `obj.__methods__` 现场探索陌生对象。
3. 用 Access/Path 描述拼接出正确的访问与构造语句。
4. 先 constructor 建对象，再用其方法填数据（如 Odb 的 `addNodes`/`addElements`、FieldOutput 的 `addData`）。
5. 用变量引用对象让脚本可读：`myViewport = session.viewports['Side view']`。

## 关联
- **scr-ch04**：OOP 基本概念（类、实例、继承）。
- **scr-ch08**：Access/Path 文档约定。
- **scr-ch09**：成员取值类型（SymbolicConstants、Boolean）。
- **外部概念**：只读属性、内省（introspection）。
