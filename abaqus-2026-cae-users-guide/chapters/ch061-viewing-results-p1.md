# Chapter 061: Viewing results（1/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Visualization module 概览、plot states、toolsets、性能建议、job diagnostics、step/frame 与 field output 变量选择

## 核心要点
本章是 Visualization module 的入门：支持的图类型、plot state 与定制选项体系、toolsets 清单、性能建议、Job Diagnostics 诊断查看，以及如何选择 step/frame 与各类 field output 变量。

## 关键概念
- **Plot state**：viewport 当前所处的图类型状态（undeformed/deformed/contour/symbol/material orientation/X–Y/动画）。plot state 持续存在，直到在该 viewport 生成其他类型图。
- **Frame**：按输出请求间隔保存的结果增量点；只能选择已保存的 frame。
- **Primary field output variable**：contour/probe/等值面 view cut/路径 X–Y 图所显示的变量。
- **Deformed field output variable**：决定变形图形状的节点变量（如位移）；**Symbol/Status/Stream variable** 分别用于符号图、按失效准则移除单元、流线显示。
- **Active steps/frames**：被激活的步/帧子集，贯穿整个会话，控制步进、动画与 X–Y history 数据生成。

## 界面与操作路径
**进入/退出**：context bar 的 Module list 选 Visualization；或 File→Open 打开 ODB；或 Job Manager 中 job 有结果时点击 Results。菜单栏出现 Result、Plot、Animate、Report、Options、Tools。绘图选项只在会话期间保存。

**图类型**：undeformed shape（初始/base state）、deformed shape（按节点变量值变形）、contour（ODB 显示应力/应变；MDB 显示载荷/预定义场/相互作用）、symbol（矢量/张量大小方向）、material orientation（积分点处材料方向 triad）、X–Y plot、三种动画（time history / scale factor / harmonic），另有 job diagnostics、probing、path X–Y、stress linearization、view cuts、X–Y 与 field output 报告、ply stack plot。

**定制选项三类**：
- **Plot state–dependent**：只影响对应图状态（如 contour 间隔/限值/色谱、material orientation 轴颜色），经各图类型自己的 options 对话框或 toolbox 工具设置。
- **Plot state–independent**：影响所有图（如 view triad 显隐、Common Plot Options 中的 render style）。
- **Superimpose options**：变形+未变形叠加时未变形图的外观（render style、边显示、填充色、偏移）。
File→Save Options（主菜单保存选项）可保存定制供后续会话使用。多 viewport 各自独立 plot state；改选项只影响 current viewport；可 link viewports 同步显示。

**Toolsets 清单**：Color Code（单元边/填色）、Coordinate System（后处理局部坐标系）、Create Set（节点/单元集）、Display Group（子集显示）、Field Output（对场输出做运算）、Free Body（free body cut）、Job Diagnostics、Path（路径 X–Y）、Query、Stream（流线）、View Cut、XY Data。

**性能建议**：缓存结果（results caching）；尽量用 texture-mapped contour 方法（line contour、contour edges、CAXA/SAXA 单元、质心收缩等会强制退回较慢的 tessellated 方法）；少显示标签/符号/单元边；提高 averaging threshold；动画时用 status field output variable 而非 result-based display group（后者逐帧重算）；不要用 remote display；大模型 element-based 绘图受物理内存限制。

**Job Diagnostics（Visualization → Tools→Job Diagnostics 或主菜单相应项）**：读取 ODB 中的诊断信息（是 .msg/.sta 文件的子集）。Standard：job/step/increment/attempt/iteration 级；Explicit：job/step 级 + summary（heartbeat）增量。anneal 步无诊断。默认写 ODB；可用 Keywords Editor 加 `*OUTPUT, DIAGNOSTICS=NO` 关闭或 `*DIAGNOSTICS` 改 Explicit 参数。对话框不自动刷新——分析运行中查看需关闭并重开 ODB。各 tabbed page：
- **Summary**：job 名/状态/代码版本（Explicit 还显示精度与并行域数）；step 摘要含步时间、增量数、时间增量方式、Nlgeom、外推类型；attempt 摘要含 SDI/平衡迭代数与 cutback 原因。
- **Incrementation**：Standard 显示每增量的 attempt/SDI/平衡迭代数、步时间、增量大小；Explicit 显示 critical element、稳定时间增量、动能等；选列点 Plot selected column 生成 X–Y 图（不能画 critical element 号）。
- **Warnings/Errors**：按树中选中的级别过滤；Summary 表可按 Category 过滤；Details 含节点/单元时可 **Highlight selections in viewport** 定位。
- **Residuals**：内外力差；不收敛时从最终迭代最大残差节点查起；Equations/Variables 字段控制表内容。
- **Contact**：Standard 显示 SDI 迭代后的接触问题；Explicit 显示 initial overclosures/unresolved/adjustments，可高亮过闭合节点单元。
- **Elements**：Standard 显示阻碍收敛的单元/材料点计算问题；Explicit 显示稳定时间增量最小的 critical elements。
- **Other**（仅 Standard step）：求解器、特征单元长度、模型总质量/质心（质量不对→查 Property module 材料/截面）。

**选择 step/frame**：**Step/Frame 对话框**（Result→Step/Frame）选具体步帧；context bar 的帧控制按钮步进（仅 active 帧）。**Active Steps/Frames 对话框**（Result→Active Steps/Frames）：Selection Aids 按时间范围/频率/帧号+上下界+增量筛选；`Unselect base state frames`（线性扰动步）、`Unselect duplicate first frames`；手动点行切换激活；绿勾=全激活、灰勾=部分、无勾=不激活；右键 Expand/Collapse/Select/Deselect All、Reset Selection/Reset Periods。Results Tree 中不激活帧标红 X；session step 标红叹号（不可停用，不出现在对话框）。改 **Period**（time-based=总时长、Riks=总弧长；为 0 不可改；modal/frequency 无 period 显示 `-`）影响动画时长与多模型同步，仅会话内有效。

**选择 field output 变量**（Field Output 对话框）：primary/deformed/symbol/status/stream 五种角色；contour 与 symbol 图可选画在未变形或变形形状上；session 中新建的 field output 选 `Session step`，参数化形状变化选相应项。

**MDB（当前模型数据库）显示**：可显示部分载荷（concentrated force/moment/heat flux、surface heat/concentration flux、pressure 等，排除 total flux/total force 与 user-defined 分布；不反映 amplitude；expression field 分布可显示、mapped field 不支持）、预定义场（标 (P)）、边界条件（标 (B)，displacement/velocity/acceleration、temperature、pore pressure、connector material flow 等，可选单个自由度分量）、相互作用（标 (I)，仅 surface film condition）；仅当状态为 Created/Propagated/Modified 时显示。

## 常见误区
- **以为诊断信息是完整的 .msg 内容**：ODB 中只是子集；其余看 message/status 文件。
- **用 result-based display group 做动画**：逐帧重算，性能差；改用 status 变量。
- **改 plot state–dependent 选项却看不到效果**：当前 viewport 不是该图状态。
- **期望 Period 修改写入 ODB**：仅会话有效。

## 要点速记
1. 先看 plot state 再改对应选项；通用外观改 Common Plot Options。
2. 动画前用 Active Steps/Frames 裁掉不需要的帧和重复首帧。
3. 不收敛先查 Job Diagnostics 的 Residuals 最大残差节点。
4. Explicit 看 critical element 与稳定时间增量。
5. 变形图形状由 deformed variable 决定，云图值由 primary variable 决定，两者独立。

## 关联
- **ch062**：field output toolbar、变量运算、坐标变换
- **ch063**：contour 图定制
- **外部概念**：*OUTPUT, DIAGNOSTICS、SDI、heartbeat 增量
