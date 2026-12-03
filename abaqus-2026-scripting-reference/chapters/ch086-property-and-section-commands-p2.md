# Chapter 086: C++ commands / Property and Section commands（2/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：TransverseShearShell object、TrussSection object

## 核心要点
截面命令第 2/2 部分（收尾）：壳的横向剪切刚度对象 TransverseShearShell 与桁架截面 TrussSection。

## 关键概念
- **TransverseShearShell**：壳截面的横向剪切刚度（k11、k22 与耦合项 k12），挂在既有壳截面下：`sectionApi.sections()[name].TransverseShearShell`；作为 ShellSection/GeometryShellSection 的 `transverseShear` 成员出现。
- **TrussSection**：桁架截面，`sectionApi.TrussSection(name, material, area=1.0)`；area 必须 > 0，默认 1.0。

## 命令与 API

| 类型 | 原型 | 说明 |
| --- | --- | --- |
| TransverseShearShell | `odb_TransverseShearShell& TransverseShearShell(double k11, double k22, double k12)` | k11/k22：第一/第二方向剪切刚度；k12：耦合项；三个参数全必需；无异常声明 |
| TrussSection | `odb_TrussSection& TrussSection(const odb_String& name, const odb_String& material, double area)` | 异常 RangeError（area≤0）与 InvalidNameError |

## 代码示例
```cpp
// 桁架截面
odb_TrussSection& tr = sectionApi.TrussSection("Truss-1", "Steel", 78.5);
// 给已有壳截面补横向剪切刚度
odb_TransverseShearShell& ts =
    sectionApi.sections()["Shell-5mm"].TransverseShearShell(
        1.0e6,   // k11
        1.0e6,   // k22
        0.0);    // k12
```
- **说明**：演示顶层截面构造与"挂在既有截面下"的子对象构造两种模式。

## 常见误区
- **TransverseShearShell 在顶层创建**：它没有顶层路径，必须挂在 `sections()[name]` 下。
- **TrussSection 面积给 0 或负值**：area ≤ 0 触发 RangeError。
- **k12 省略**：三个剪切刚度参数都是必需的，不能省略耦合项（不需要时显式传 0.0）。

## 要点速记
1. 横向剪切刚度是壳截面的子对象，不是独立截面。
2. 桁架截面只需材料名和截面积。
3. k11/k22/k12 记序：两方向主刚度在前，耦合项殿后。

## 关联
- **ch085（Property and Section 1/2）**：HomogeneousShellSection/GeometryShellSection 等壳截面母体与 TransverseShearBeam（梁的横向剪切对应物）。
- **外部概念**：Abaqus *TRANSVERSE SHEAR STIFFNESS、*SOLID SECTION（桁架）关键字。
