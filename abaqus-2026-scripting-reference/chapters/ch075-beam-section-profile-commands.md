# Chapter 075: C++ commands / Beam Section profile commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Profile object、ArbitraryProfile、BoxProfile、CircularProfile、GeneralizedProfile、HexagonalProfile、IProfile、LProfile、PipeProfile、RectangularProfile、TProfile、TrapezoidalProfile

## 核心要点
本章是 ODB C++ 接口（`sectionApi`）中的梁截面轮廓（beam section profile）命令集，用于定义梁横截面的几何属性。Profile 为抽象基类，具体形状由 11 个派生对象描述。读取或构造梁截面几何定义时查阅。

## 关键概念
- **Profile**：抽象基类，仅含成员 `name()`（仓库键，odb_String）；访问路径 `sectionApi.profiles()[name]`。
- **ArbitraryProfile**：任意薄壁截面，由点坐标与段厚度表格定义。
- **GeneralizedProfile**：广义截面，直接给面积与惯性常数（面积、惯性矩、扭转常数、翘曲常数等），不描述几何形状。
- **标准薄壁/实心形状**：Box（箱形）、Circular（圆）、Hexagonal（六角管）、I（工字）、L（角钢）、Pipe（圆管）、Rectangular（矩形）、T（T 形）、Trapezoidal（梯形）。
- 尺寸符号（a、b、h、r、t 等）对应 Beam Cross-Section Library 中的截面尺寸约定。

## 命令与 API
所有构造函数 Path 均为 `sectionApi.<Type>`，返回对应 `odb_*Profile&`，异常为 `RangeError`。各类型参数一览：

| 类型 | 必需参数（除 name 外） | 说明 |
| --- | --- | --- |
| ArbitraryProfile | `table`（odb_SequenceSequenceDouble） | 首行：第一点 1、2 坐标；后续行：下一点坐标 + 该段厚度 |
| BoxProfile | a、b、uniformThickness（bool）、t1 | uniformThickness=false 时还需 t2、t3、t4（各段壁厚） |
| CircularProfile | r（外半径，>0） | 实心圆截面 |
| GeneralizedProfile | area、i11、i12、i22、j、gammaO、gammaW | 面积、绕 1/2 轴惯性矩与交叉惯性矩、扭转常数、扇性矩、翘曲常数 |
| HexagonalProfile | r（外半径）、t（壁厚） | 约束 t < (√3/2)·r |
| IProfile | l、h、b1、b2、t1、t2、t3 | l=1 轴距下翼缘面偏置；h 高；b1/b2 下/上翼缘宽；t1/t2 翼缘厚；t3 腹板厚 |
| LProfile | a、b、t1、t2 | 两肢长与两肢厚，约束 t1 < b、t2 < a |
| PipeProfile | r（外半径）、t（壁厚） | 圆管 |
| RectangularProfile | a、b | 实心矩形 |
| TProfile | b、h、l、tf、tw | b 翼缘宽；h 高；l=1 轴距腹板边缘偏置；tf < h、tw < b |
| TrapezoidalProfile | a、b、c、d | 梯形四尺寸 |

注：各尺寸的确切几何含义以官方 Beam Cross-Section Library 图示为准；提取文本中的公式符号（如惯性矩下标）部分缺失。

## 代码示例
```cpp
// 定义工字钢截面轮廓
odb_IProfile& prof = sectionApi.IProfile(
        "I-beam",   // name
        50.0,       // l：1 轴偏置
        200.0,      // h：高度
        100.0,      // b1：下翼缘宽
        100.0,      // b2：上翼缘宽
        10.0,       // t1：下翼缘厚
        10.0,       // t2：上翼缘厚
        6.0);       // t3：腹板厚
// 或直接给断面特性
odb_GeneralizedProfile& gen = sectionApi.GeneralizedProfile(
        "gen", 5200.0, 2.1e7, 0.0, 2.1e7, 5.0e5, 0.0, 1.0e9);
```
- **说明**：演示几何型（IProfile）与特性型（GeneralizedProfile）两种截面定义方式；其余形状构造模式相同。

## 常见误区
- **非均匀壁厚漏给 t2–t4**：BoxProfile 的 `uniformThickness=false` 时 t2、t3、t4 是必需的，虽原型给了默认值 0.0。
- **违反几何约束**：如 HexagonalProfile 的 t < (√3/2)r、LProfile 的 t1 < b 等，越界抛 RangeError。
- **以为 Profile 可直接实例化**：Profile 是抽象基类，必须用具体派生类型。
- **混淆 PipeProfile 与 CircularProfile**：Pipe 是空心管（r+t），Circular 是实心圆（仅 r）。

## 要点速记
1. 先看 Beam Cross-Section Library 确认尺寸符号含义，再写参数。
2. 所有 profile 构造函数第一个参数都是 name，返回值是 `odb_*Profile&`。
3. 无几何形状的截面用 GeneralizedProfile 直接给断面特性。
4. ArbitraryProfile 的 table 首行只有坐标没有厚度，注意与其他行格式不同。
5. 薄壁约束（t < 宽度类尺寸）写代码时就校验，避免 RangeError。

## 关联
- **ch085/ch086（Property and Section commands）**：profile 定义后由 BeamSection 等截面对象引用（`sectionApi` 同属截面命令域）。
- **ch087（Infrastructure commands）**：`odb_String`、`odb_SequenceSequenceDouble` 基础类型。
- **外部概念**：Abaqus *BEAM SECTION / *BEAM GENERAL SECTION 关键字、Beam Cross-Section Library。
