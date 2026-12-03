# Chapter 065: Viewing results（5/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：X–Y 数据读取（thickness/free body/ASCII/keyboard）、保存与 ODB 复制、X–Y 图生成、X–Y 运算（一）

## 核心要点
本章讲 X–Y 数据对象的读取来源、保存/持久化、X–Y 图的生成方式，以及 Operate on XY Data 中的基本运算（四则、abs、average、微分、积分、拟合、插值、线性化）。

## 关键概念
- **保存精度**：X–Y 数据对象只有 6 位有效数字。
- **临时数据**：对话框中点 Plot 出的图始终视为临时数据（不论是否已 Save）；保存后才能多对象同图、运算、出报告。
- **复数**：读取时可经 Result Options 选显示形式；保存时只按当前复数形式保存（不是完整复数）；Y 轴标题追加形式缩写（如 `S-Mises CPX: Mg`）并成为保存名一部分。

## 操作路径
**读取来源**（Tools→XY Data→Create，或 XY Data Manager/toolbox 的 Create）：
- **Thickness**：读壳或 composite solid 厚度方向的场输出；当前步帧；选 Position→变量→Elements（四种 Selection Method 同 ch064）；Y 值=厚度方向位置，X 值=变量值；每变量×单元组合一个对象。
- **Free body**：读会话中所有 active free body cut；在各相关时间帧做 free body 计算，生成力/力矩/热流率对时间的数据；力+力矩+4 分量全选时每 cut 生成 8 个对象；cut 的激活在 Free Body Cut Manager 控制。
- **ASCII file**：逗号/tab/空格分隔（连续分隔符视作一个）；`Read X values from field`（默认 1）/Y（默认 2）；可指定 quantity types；`Read all` 或 `Skip`（0=全读、1=隔行读；始终从首行起）。
- **Keyboard**：表编辑器输入；右键特殊编辑选项或从 ASCII 读入；可设 quantity types。
- 各对话框：**Plot** 画临时数据；**Save/Save As** 保存（ODB Field Output 来源必须接受默认名；history 多变量各按缩短名保存）；运算后轴标签按量纲自动重定义，可在 Edit XY Data 中改 quantity types。

**保存与持久化**：会话内保存 → 可运算/同图/报告；跨会话 → XY Data Manager 的 copy to ODB（需写权限打开；只能追加）或写 report 文件；ODB 中对象编辑前须 load to session。**Edit XY Data**（Tools→XY Data→Edit→对象名）：表格逐点编辑、改 quantity types、Save。

**生成 X–Y 图**：history（Create XY Data→ODB history output 或 Tools→XY Data→History Output）；field output；Path（先 Tools→Path 建路径再 Create→Path）；非 ODB（Operate/ASCII/Keyboard）；已存对象单画（Tools→XY Data→Plot→名）或多画（Tools→XY Data→Plot 对话框多选）；Results Tree 的 XYData 容器右键 Plot。viewport linking 可跨 viewport 联动显示。

**Operate on XY Data**（Tools→XY Data→Create→Operate on XY data）：
- 构建：点对象名+Add to Expression（内置函数选中即自动入式）；多选拖选自动加逗号；对象名须引号、参数逗号、括号分组；**Plot Expression** 求值画图；**Save As** 保存；**Clear Expression** 清空。
- **+（加）**：标量+对象（Y 逐点加）；对象+对象（X 取并集，插值/外推对齐后 Y 相加；与 sum 函数同效；可交换）。
- **–（负/减）**：前置取负（Y 取反）；对象−标量；标量−对象；对象−对象（对齐后 Y 相减）。
- **\*（乘）**：标量×对象；对象×对象（对齐后 Y 相乘；可交换）。
- **/（除，不可交换）**：标量/对象（有便捷函数 1/A）；对象/标量；对象/对象。
- **abs(A)**：Y 取绝对值。
- **average(A,B,...)**：多对象对齐后逐 X 求 Y 平均（可交换）。
- **current average**：Y=截至当前 X 的所有 Y 的平均；末点=整体平均。
- **differentiate(X)**：三点抛物线段数值导数；首尾点取抛物线端点梯度，中间点取邻点抛物线中点斜率。
- **integrate(X)**：梯形法则数值积分。
- **fit(X)**：曲线拟合并按规则间隔取点；`typeOfFit` 默认线性最小二乘，可改 `SPLINE_INTERPOLATION`；`numFitPoints=n` 自定义点数（默认最小二乘 2 点、spline 100 点）。
- **interpolate(X, ...)**：非均匀数据按规则 X 增量重插值（默认增量=源数据最小 X 增量）；对象名是唯一必需参数，有可选参数（细节见页面）。
- **linearize(X)**：把 Y 分离为常量/线性分量，结果恰好 2 点；要求输入 X 等间距。
- 三角函数族：cos/acos/cosh/sin/asin/sinh/tan/atan/tanh。

## 常见误区
- **以为保存的是完整复数**：保存的是当前复数形式（如实部）。
- **指望 6 位以上精度**：X–Y 数据只保留 6 位有效数字。
- **在 Pick from viewport 模式点 Done**：选择丢失，须重选 Selection Method。
- **linearize 用于非等间距数据**：不允许。

## 要点速记
1. 先 Save 再做多对象图/运算/报告。
2. 跨会话复用：copy to ODB。
3. 对象间运算自动插值对齐 X，注意外推段可信度。
4. 求导噪声大时先 smooth 或 fit（见 ch066）。
5. 表达式里对象名必须加引号。

## 关联
- **ch064**：X–Y 概念与 ODB field/history 读取
- **ch066**：X–Y 运算（二）滤波/平滑/组合、轴与曲线定制
- **外部概念**：free body cut、quantity type、trapezoidal rule
