# Chapter 085: Customizing model display（3/3）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Customizing slicing options（view cut slicing）

## 核心要点
本章只有一页：Visualization 模块中 view cut 的 slicing 选项——沿活动切的全范围或沿预定义路径按间隔显示一系列切片，并可在切片位置显示合力/合力矩。

## 关键概念
- **View cut slices**：类似 view cut 的 on-cut 部分，但显示在沿活动切范围的一系列间隔位置上，而非只在切平面本身。在 View Cut 相关对话框的 **Slicing** 页配置（仅 Visualization 模块）。
- **两种切片布置**：沿活动切范围等间隔；或沿会话中预定义的 path（Tools → Path 创建的路径）布置。
- **合力显示**：启用 slicing 时可同时显示各切片位置的 resultant force and moment。
- **旋转切切片**：translational 与 rotational view cut 都可显示切片；旋转切还可旋转切片本身并改变其旋转轴。

## 操作要点与限制
- **前提**：只有单个 view cut 激活且仅在 Visualization 模块才能启用 slicing。
- **作用域**：slicing 选项可设为所有 view cut 共用或特定于某个切；多切激活时 slicing 不能显示，但生成多个活动切的 free body 报告时，cut-specific slicing 选项仍会计入 free body 计算。
- **全范围显示**：切片沿活动切的整个范围显示，**不受** View Cut Manager 中 Motion of Selected Cut 重定位的影响。
- **大曲率/折叠模型**：沿路径 slicing 时切片的切割面可能同时穿过模型的多个部分。缓解方法：用 display group 隐藏模型的一部分，或修改 path 定义让 slicing 只沿部分弯曲段显示。

## 常见误区
- **多切激活时找切片显示**：多切模式（Allow for multiple cuts）下不显示切片；切片只在单切激活时可用。
- **以为移动切面会移动切片序列**：切片始终覆盖切的全程，重定位只切平面本身不影响切片布置。

## 要点速记
1. 切片序列 + 合力显示是沿截面做内力分布检查的标准手段。
2. 路径切片前先定义好 path；曲率大时裁剪路径范围。
3. 需要多切报告时仍可定义 cut-specific slicing，报告会采纳。

## 关联
- **ch084**：view cut 的创建/显示/合力合力矩（slicing 的前置）。
- **ch078**：free body cut 显示选项。
- **外部概念**：Tools → Path（创建穿过模型的路径）；自由体切报告（Generating tabular data reports）。
