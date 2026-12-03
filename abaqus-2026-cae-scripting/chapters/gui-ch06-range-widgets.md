# Chapter gui-06: Building Dialog Boxes / Range widgets

> 来源：Abaqus GUI Toolkit User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Sliders · Spinners

## 核心要点
本章介绍两个范围取值 widget：`AFXSlider`（拖动滑块取值）和 `AFXSpinner`/`AFXFloatSpinner`（文本框+上下箭头微调整数/浮点值）。

## 关键概念
- **AFXSlider**：用户仅用鼠标拖动滑块设值；扩展 `FXSlider`，支持在滑条内显示数值、min/max 端标签、小数位数控制。
- **AFXSpinner**：文本框 + 两个箭头按钮，箭头递增/递减整数；扩展 `FXSpinner`，增加可选标签。
- **AFXFloatSpinner**：与 `AFXSpinner` 类似但允许浮点值。

## 命令与 API
- `AFXSlider(parent, tgt, sel, opts)`；常用 opts：`AFXSLIDER_INSIDE_BAR`（值显示在滑条内）、`AFXSLIDER_SHOW_VALUE`（显示数值）、`LAYOUT_FILL_X`（横向填满）。
- `AFXSlider.setMinLabelText('Min')` / `setMaxLabelText('Max')`：端点标签。
- `AFXSlider.setDecimalPlaces(1)`：小数位数。
- `AFXSlider.setRange(lo, hi)` / `setValue(v)`。
- `AFXSpinner(parent, ncols, 'Label:')`；`setRange(lo, hi)`、`setValue(v)`。
- `AFXFloatSpinner`：浮点版本。

## 代码示例
```python
# 滑块：值显示在滑条内，范围 20–80，初始 50，一位小数
slider = AFXSlider(p, None, 0,
    AFXSLIDER_INSIDE_BAR|AFXSLIDER_SHOW_VALUE|LAYOUT_FILL_X)
slider.setMinLabelText('Min')
slider.setMaxLabelText('Max')
slider.setDecimalPlaces(1)
slider.setRange(20, 80)
slider.setValue(50)

# 微调框：4 列宽、带标签的整数 spinner
spinner = AFXSpinner(p, 4, 'AFXSpinner:')
spinner.setRange(20, 80)
spinner.setValue(50)
```
- **说明**：两者构造后都用 `setRange`/`setValue` 初始化；slider 还可配置端标签与小数位数。

## 常见误区
- **用 spinner 输浮点**：`AFXSpinner` 只处理整数；浮点必须用 `AFXFloatSpinner`。
- **忘记设 `AFXSLIDER_SHOW_VALUE`**：不显式加此 flag，用户看不到当前数值（或按 `AFXSLIDER_INSIDE_BAR` 需要的位置显示）。

## 要点速记
1. 连续范围、纯鼠标操作用 `AFXSlider`；精确数值微调用 `AFXSpinner`。
2. 浮点微调用 `AFXFloatSpinner`，整数用 `AFXSpinner`。
3. 用 `AFXSLIDER_INSIDE_BAR|AFXSLIDER_SHOW_VALUE` 让滑块值可见。
4. 构造后总是 `setRange()` + `setValue()` 初始化。

## 关联
- **gui-ch04**：Text widgets——spinner 内嵌文本框的行为。
- **gui-ch17**：GUI commands——把 range widget 连接到 int/float keyword。
- **外部概念**：范围控件（range control）的 value/range 模式。
