# Chapter 087: Using plug-ins（2/2）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：MCF plug-in（查看/排序准则）、adaptivity plotter、Report Generator、Excel Utilities、STL 导入/导出、Amplitude Plotter、Combine ODBs、Find Nearest Node、Volume Weighted Average Temperature、planar constraint、Reset Midside Nodes、ODB Reducer/Builder、AM Modeler（热机/eigenstrain，trajectory/pattern）、Event series、View cut along a path

## 核心要点
本章逐一介绍随 Abaqus/CAE 安装的示例/工具 plug-in 的用途与操作，全部从 **Plug-ins** 菜单进入。这些 plug-in 同时也是学习 plug-in 写法的范例。

## 各 plug-in 速查

**NVH / MCF（Visualization 模块，两个 plug-in）**
- 第一个计算 modal contribution factors：读 ODB（须写权限，MCF 写回为 history output）；选有效 frequency step（后接 modal steady-state dynamic 步且含至少一个模态的 GU/GPU 输出）与 Valid SSD Steps、响应点、场变量（POR/U/V/A；U 须同时请求分量）。
- 第二个查看：选 Valid Frequency Step 与 Valid SSD Step，Plot MCF 对话框生成 bar/polar/vector 图与 X–Y、projection 图（每个图一个视口，可平铺查看）；POR 结果可设 P Reference value。排序准则基于灵敏度分析：按部分响应幅值排序，并给出"某模态部分响应增 10% 时总响应幅值的变化量"（sensitivity）；可输出前 n 个主导模态。排序看相位一致性——与总响应同相的模态贡献更大（示例：35 Hz 时 mode 36 幅值小于 mode 8 但相位更一致、排名更高）。

**Adaptivity Plotter**（任意模块）：读取当前 .cae（必须可用），选 adaptivity process 与 remeshing rules，绘各 error indicator（如 ENDENERI）的 MaxBase 范数（最大能密度处归一值）与全局 Norm、error target（如 5%）、element count（Y 轴为百分比，须乘图例缩放系数，如 800）；Plot 出 X–Y 图（可选新视口），Export 出 HTML 表。

**Report Generator**（Visualization）：由 ODB 生成 HTML 报告，选内容与外观，自动生成并在默认浏览器打开；默认输出到当前工作目录且**覆盖已有报告**（要保留就移走）；常用设置可存 report options file 复用；报告 File Summary 列出全部文件。

**Excel Utilities**（仅 Windows；Plug-ins → Tools → Excel Utilities）：Excel ↔ CAE 双向传 amplitude 与 X–Y data。导入：选文件/工作表/起始位置，默认两列，勾 `Import multiple curves` 按列对导多条曲线；amplitude 可选 tabular 或 smooth step；amplitude 存进当前模型，X–Y 数据存会话。导出：单个对象附 chart，多个不附；仅 tabular/smooth step amplitude 可导出。

**STL Import/Export**：导入（File → Import 相关入口）把 .stl 转为新 CAE 模型+新 inp 文件；ASCII 格式 Windows/Linux 均可，binary 仅 Windows；并入已有模型用 Copy Objects 对话框。导出：Part/Assembly 模块导几何（实体转壳，用 faceted 表示，精度受 **Curve refinement** 控制），Mesh/Visualization 模块导网格（二次单元在边中点拆线性、quad 拆三角；Visualization 导出按当前 plot state）；ASCII/binary 均可。

**Amplitude Plotter**（Interaction/Load 模块）：绘制一个或多个同类型 amplitude 的 X–Y 图；Min/Max X Value 缩放；`Save XY Data` 生成命名 X–Y 数据对象（仅会话级，不入模型库，可在 Visualization 用）。

**Combine ODBs**（Visualization）：合并多个 ODB——指定 Job name、primary ODB、逐个或双击 Name 列批量加 ODB；可按 step/frame/变量过滤（符号常量 `"ALL"`/`"FIRST"`/`"LAST"` 须带引号；Default/Primary/单 ODB 行分别设置，可加多行 filter）；可右键 Read from XML File 读配置；旧版本 ODB 自动升级存为新文件再合并；勾 `Open the combined ODB after job completion` 完成后自动打开。

**Find Nearest Node**：给坐标找最近节点，可限定区域；用于 .cae 或 ODB 的 undeformed plot（不能用于 deformed plot）。

**Volume Weighted Average Temperature**：算全部或所选单元（视口拾取或命名集；多实例时只能选一个实例）的体积加权平均温度；可求当前帧值或全部分析步的 X–Y 时间曲线；ODB 必须含 **IVOL 与 TEMP** 场输出。

**Creating a planar constraint**：限制——多平面须平行（不自动检查）；温度场须对 solid 与 beam 区域分别建；analytical rigid surface 一般覆盖全平面但可能偏小（须目视确认，必要时 Part 模块改尺寸）；实体被编辑后约束须删了重建。

**Reset Midside Nodes**（Mesh 模块）：把所选区域（拾取/sets/surfaces，支持 Name filter）内二次单元的边中点重置到两端点平均位置；支持多级 undo/redo。

**ODB Reducer/Builder**（Visualization）：裁剪/重建 ODB。Model Features：Sets、Properties（section/material/profile 可 Keep all data 或 Nullify All/selected 只留空容器名）、Datums；Results Features：Steps/Frames（Match field requests / Last frame of last step / Last frame of each step / 逐帧 Select+Update Frame Selection）、Field outputs（All fields 或按 step/frame/field 精选，Apply To Step / All Steps/Frames 批量）、History outputs（全有或全无，**无过滤器**）；Mesh 页按 Currently displayed / session file display group / Bounding box/cylinder/sphere（Inside/Outside）/ Instances / Sets 选区域（Mesh Preview Toggle 预览）。关掉 Steps/Frames 则场与历史输出都不可用。设置可 Save/Load Settings；ODB name append 指定新库名后缀；Generate ODB (and close/stay)；完成后自动打开新库。

**AM Modeler（增材制造）**：Create AM Model 对话框选分析类型——**Thermo-Mechanical**（工艺：Trajectory-based powder bed fabrication / Laser direct energy deposition / Fusion deposition modeling / Pattern-based powder bed fabrication）或 **Eigenstrain**（Trajectory/Pattern based）；指定热/结构模型后 AM Modeler 树出现子节点：Material Input（结构输入）、Moving Heat Source（热输入）、Cooling（辐射/对流）、Event Series（工具轨迹/路径，见 Event series）；各节点右键 Create/Create-Edit，字段带默认值。

**View cut along a path**（Visualization）：选 path，滑块 Move along a path 从 Start 到 End 移动切平面（路径点处样条切线为平面法向）；Axis-2/Axis-3 滑块在 Frenet–Serret 标架的 Normal/Bi-normal 方向 ±90° 旋转切面；Reset Rotations 归零；可勾 Display free body forces。

## 常见误区
- **MCF 数据不全**：frequency step 缺 GU/GPU 或 SSD 步类型不对（direct/subspace 不行）都导致步无效。
- **平均温度插 ODB 没数据**：必须先请求 IVOL 与 TEMP 场输出。
- **Report Generator 覆盖旧报告**：同目录再生成即覆盖，先移走旧报告。
- **Combine ODBs 过滤常量不加引号**：`"ALL"`、`"FIRST"`、`"LAST"` 必须带引号。

## 要点速记
1. 这些 plug-in 的源码就在安装目录，是写自己 plug-in 的最好模板。
2. 增材建模一律从 AM Modeler 树四类子节点入手。
3. ODB 裁剪先存 settings 文件，批量任务可复用。
4. Excel 交互仅限 Windows。
5. STL 导出网格前确认 Curve refinement 等级。

## 关联
- **ch086**：plug-in 概念、注册与执行机制。
- **外部概念**：adaptive remeshing（error indicators）；AM 增材制造工艺仿真；Frenet–Serret 标架。
