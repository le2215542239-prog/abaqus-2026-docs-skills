# Chapter 068: Python commands / Step commands (miscellaneous)（2/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：SubstructureGenerateModes object

## 核心要点
本章只有一页：`SubstructureGenerateModes` 对象——子结构生成步中按模态区间指定保留模态的对象。

## 关键概念
- **SubstructureGenerateModes**：定义一段保留模态（retained eigenmodes）区间：起始模态号、终止模态号、步长。供 SubstructureGenerateStep 的 modeRange/retainedEigenmodesMethod 相关参数使用。

## 命令与 API
成员（无构造方法页面，按数组元素使用）：
- `start`：Int，区间最低模态号。
- `end`：Int，区间最高模态号。
- `increment`：Int，从最低模态到最高模态之间取中间模态的步长。

## 代码示例
```python
# 在子结构生成步中保留模态 1–30，每隔 2 取一个
m.SubstructureGenerateStep(name='Sub1', previous='Freq',
    substructureIdentifier=100,
    modeRange=((1, 30, 2),))
```
- **说明**：modeRange 元组的 (start, end, increment) 对应 SubstructureGenerateModes 三成员；字段顺序请以 SubstructureGenerateStep 页面为准。

## 常见误区
- **increment 省略默认为 1 的假设**：需要连续区间时确认 increment 值，避免跳过模态。
- **与 frequencyRange 混用**：按频率范围保留用 SubstructureGenerateFrequency（lower/upper），按模态号才用本对象。

## 要点速记
1. start/end/increment 三元组定义保留模态区间。
2. 按频率选择改用 SubstructureGenerateFrequency。

## 关联
- **ch066**：SubstructureGenerateStep（本对象的使用端）。
- **ch067**：SubstructureGenerateFrequency 及 Step miscellaneous（1/2）。
- **外部概念**：子结构（superelement）模态截断。
