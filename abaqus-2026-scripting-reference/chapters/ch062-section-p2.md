# Chapter 062: Python commands / Section commands（2/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：TrussSection object

## 核心要点
本章只有一页：桁架截面 `TrussSection` 的创建方法。桁架单元只有轴向刚度，截面只需材料与横截面积。

## 关键概念
- **TrussSection**：桁架（truss）截面，对应 *SOLID SECTION, ELSET=..., MATERIAL=... 桁架单元的截面定义；属性仅 `name`、`material`、`area`。
- **area**：横截面积，必须大于 0，默认 1.0。

## 命令与 API
- `mdb.models[name].TrussSection(name, material, area=1.0)` → TrussSection 对象。
  - `name`：String，repository 键（必填）。
  - `material`：String，材料名（必填）。
  - `area`：Float，横截面积，`area > 0`，默认 1.0。
  - 异常：`RangeError`（area 越界）与 `InvalidNameError`（名称非法）。
- ODB 侧同样可创建：`session.odbs[name].TrussSection(...)`。

## 代码示例
```python
m = mdb.models['Model-1']
# 钢索桁架截面，面积 50 mm²
m.TrussSection(name='Cable', material='Steel', area=50.0)
# 指派到区域
p = m.parts['Truss']
p.SectionAssignment(region=p.sets['All'], sectionName='Cable')
```
- **说明**：创建桁架截面并用 SectionAssignment 绑定到 set。

## 常见误区
- **area 给 0 或负值**：会直接抛 RangeError。
- **期望桁架截面带弯曲属性**：桁架单元无弯曲/剪切自由度，需弯曲请改用 BeamSection。

## 要点速记
1. TrussSection 只要 name、material、area 三个参数。
2. area 必须为正，默认 1.0。
3. 创建后用 SectionAssignment 挂到 edge/单元集合。

## 关联
- **ch061**：Section（1/2）全部其他截面类型。
- **ch059**：SectionAssignment（截面指派）。
- **外部概念**：*SOLID SECTION 桁架单元（T2D2/T3D2 等）。
