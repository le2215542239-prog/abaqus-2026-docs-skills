# Chapter 018: Connector Elements / Connection Types

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Basic, Assembled, and Complex Connections、Using the Connection-Type Library

## 核心要点
连接类型决定连接器约束哪些相对运动分量、放开哪些分量。本章介绍三类连接类型（基本/组合/复杂）的分类与选用规则，并解释约束力/力矩的解释方法。选连接类型时先查本章，再查 ch019–ch020 的逐条库。

## 关键概念
- **基本连接（basic）**：分平移类、转动类、特殊转动类。一个连接单元最多包含 1 个平移基本类型 + 1 个转动（或特殊转动）基本类型。
- **组合连接（assembled）**：由基本类型预先组合而成（如 CYLINDRICAL、HINGE、UJOINT、WELD），使用方便，但不能再与任何基本或其他组合类型混用。
- **复杂连接（complex）**：同时影响多种自由度（如 BUSHING、SLIPRING、RETRACTOR、FLEXION-TORSION 类），不可与其他类型组合。
- **相对运动分量**：6 个分量 ui、θi（i=1..3），分受约束（constraint）与可用（available）两种；力 fi、力矩 mi 与之为功共轭对。
- **参考长度/角度（reference lengths and angles）**：本构响应（弹簧等）的零力位置可不同于初始位置，通过参考量定义本构位移/转角。

## 命令与 API
连接类型在 `*CONNECTOR SECTION` 数据行中按类别指定：
```text
*CONNECTOR SECTION, ELSET=...
<平移基本类型或空>, <转动基本类型或空>   ! 或单个组合/复杂类型
<orientation 名 1>, <orientation 名 2>
```
平移基本类型清单：ACCELEROMETER（仅 Explicit，Standard 中转为 CARTESIAN）、AXIAL、CARTESIAN、JOIN、LINK、PROJECTION CARTESIAN、RADIAL-THRUST、SLIDE-PLANE、SLOT。

转动基本类型清单：ALIGN、CARDAN、CONSTANT VELOCITY、EULER、FLEXION-TORSION、PROJECTION FLEXION-TORSION、REVOLUTE、ROTATION、ROTATION-ACCELEROMETER（仅 Explicit，Standard 中转为 CARDAN）、UNIVERSAL。

特殊转动类型：FLOW-CONVERTER——把节点材料流（自由度 10）转换为转动，可与平移基本类型组合。

## 参考表

| 类别 | 组合规则 | 例子 |
| --- | --- | --- |
| 平移基本 | 每单元最多 1 个 | AXIAL, LINK, SLOT, JOIN |
| 转动基本 | 每单元最多 1 个（可与 1 个平移搭配） | REVOLUTE, CARDAN, EULER, UNIVERSAL |
| 特殊转动 | 可与平移基本组合 | FLOW-CONVERTER |
| 组合 | 独占，不可混用 | CYLINDRICAL, HINGE, UJOINT |
| 复杂 | 独占，不可混用 | BUSHING, SLIPRING |

以 REVOLUTE 为例：1 个可用分量（绕局部 1 轴转角 θ1），2 个转动约束（θ2=θ3=0）；与本构位移共轭的动力力矩 m1 = 弹簧 + 阻尼 + stop 反力矩之和。

## 常见误区
- **把连接器约束力当作节点反力**：约束力是"作用于第二节点、但用第一节点局部系表示"的功共轭量，与节点反力一般不相等（HINGE 例子：载荷沿全局 Y，约束反力分量随指定运动而变，仅其矢量和等于外载）。
- **需要 2 个以上基本类型时硬塞进一个单元**：应改为在同一对节点上并联多个连接单元。
- **忽略本构零点**：弹簧零力位置与初始位置不同时必须定义参考长度/角度，否则出现虚假预紧力。

## 要点速记
1. 先分解连接的自由度：哪些相对运动被约束、哪些保留。
2. 每单元最多"1 平移 + 1 转动"基本类型，超限就并联单元。
3. 组合/复杂类型独占定义，不能与基本类型混用。
4. ACCELEROMETER / ROTATION-ACCELEROMETER 仅 Explicit 有效。
5. 读约束力矩时牢记"第二节点受力、第一节点局部系"约定。

## 关联
- **ch017**：连接单元 CONN2D2/CONN3D2 本身。
- **ch019 / ch020**：每个连接类型的逐条约束/可用分量表。
- **ch021**：在可用分量上定义弹性、阻尼、摩擦等行为。
