# Chapter 003: Interacting with Abaqus/CAE（2/7）—— 对话框进阶、表格数据、manager 与 step-dependent 对象

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Disabling warning dialogs；OK/Apply/Defaults/Continue/Cancel/Dismiss；tabbed dialogs；tabular data；fonts/colors 定制；file selection dialogs；multiple selection；keyboard shortcuts；toolboxes/toolbars；basic managers；step-dependent managers；suppress/resume；object status terms；modifying history；modified objects；deleted objects references；manager 菜单/对话框操作；copy step-dependent objects；Model Tree 概览

## 核心要点
本章讲对话框按钮语义、表格（spreadsheet）数据录入技巧、文件选择对话框，以及 manager 体系——尤其 step-dependent manager 中对象在各分析步的 Created/Propagated/Modified/Deactivated 状态规则；做多步分析载荷/边界条件管理时必查。

## 关键概念
- **Basic manager**：左侧对象列表 + 右侧按钮（Create/Edit/Copy/Rename/Delete/Dismiss）的对话框，如 Material Manager、Job Manager（含 Write Input/Submit/Monitor/Results）。同一功能也可走主菜单或 Model Tree 右键。
- **Step-dependent manager**：行=对象、列=分析步，单元格显示对象在该步的 status（如 Load Manager、BC Manager、Interaction Manager、Predefined Field Manager）；左列绿色对勾/红 X 控制 suppress/resume。
- **Suppress/Resume**：suppressed 对象不写入 input file、等同删除，不能 edit（可 copy/rename/delete），viewport 不显示其符号；feature 无 manager，用 Model Tree 右键 Suppress/Resume。
- **Hidden icons**：toolbox 中带小三角的图标藏有相关工具组，长按展开；toolbox 不可移动/隐藏，toolbar 可以。

## 对话框按钮语义
| 按钮 | 行为 |
| --- | --- |
| OK | 提交并关闭对话框 |
| Apply | 生效但不关闭（便于预览效果） |
| Defaults | 恢复默认值（不提交、不关闭，需再点 Apply/OK） |
| Cancel | 放弃更改并关闭；procedure 中途出现时常取消整个 procedure |
| Continue | procedure 中途对话框：保存数据并进入下一步 |
| Dismiss | 关闭不可修改数据的对话框 |

Esc 可关闭活动对话框/toolbox。警告对话框可勾选 "Show this warning next time" 关闭（仅当前会话有效）。带 tab 的对话框组中，OK/Cancel 作用于整组而非当前 tab。

## 表格数据（spreadsheet）操作
- Enter 提交单元格并右移；Tab/Shift+Tab 左右移，方向键上下移；数值表不接受字符（科学计数法 `12.E6` 的 E 除外）。
- mouse button 3 弹菜单：行前/后插入、Delete Rows、Clear Table、Cut/Copy/Paste、Sort（选列+升/降序）、Read Data from ASCII File（空格/tab/逗号分隔，可指定起始行/列）、Create XY Data（指定 X、Y 列，可在 Visualization module 绘制校验）。
- 末行末列按 Enter 追加空行；拖列标题分隔线调列宽。
- 固定尺寸矩阵/张量表（如 orthotropic/anisotropic 弹性数据）不能删行。

## 文件选择对话框
- File Filter 按扩展名过滤；File Name 支持通配符：`?` 单字符、`*` 任意、`[abc]` 集合、`[^abc]` 或 `[!abc]` 排除、`[a-zA-Z]` 范围、`pat1|pat2` 或 `pat1,pat2` 多模式（可嵌套括号）。例：`[abc]*.(cae,odb)`。
- 顶部图标：上一级（Backspace）、Home（Ctrl+H）、Work 目录（Ctrl+W）、Bookmarks、新建目录（Ctrl+N）；显示方式 List（Ctrl+S）/Icons（Ctrl+B）/Details（Ctrl+L），可显示隐藏文件。
- Directory 含 Network connectors 项，可经 network ODB connector 打开远程 .odb。

## Step-dependent 对象的状态与历史规则
状态术语：**Created**（本步创建并激活）、**Computed**（由分析计算取值）、**Modified**（本步修改）、**Propagated**（延续自前步）、**Deactivated**（本步或前步停用，后续步保持直到 Activate）、**N/A**；linear perturbation 步专用：**Built into base state**（不可改）、**Propagated from base state**（可改/可停用）、**Deactivated from base state**（仅本步停用，不传播）；modal dynamics 专用：**Built into modes**。

管理器中的操作规则（点击单元格选状态，按钮只对合法操作可用）：
- **Move Left / Move Right**：把 Created/Modified 状态移到前/后一个 general 步（目标步须为 Propagated）；linear perturbation 步中创建的对象 Created 不可移动。
- **Deactivate**：对 Propagated/Modified 状态可用，后续步全部停用；不能在创建步停用。predefined field 不能用 Predefined Field Manager 停用，须在编辑器中选 Reset to initial。
- **Activate**：只在首次停用的那一步可用，恢复后该步及后续为 Propagated。
- 编辑效果：Created 步修改即本步生效并向后传播、状态不变；Propagated 步修改则该步变 Modified 并向后传播；某些字段（如载荷的作用区域）只允许在创建步修改。除 Interaction editor 外，编辑器会标出被改过的数据。
- **Copy**：可复制到任意合法步；跨步类型时 Abaqus/CAE 自动转换（如 static→steady-state dynamics 加虚部，反向去除）；忽略源对象在传播态中的修改；不能复制 suppressed 对象或复制到 suppressed 步。

## 删除对象的引用一致性
删除被引用对象会导致引用不一致。常见引用：Material←Section；Profile←Section、skin；Section←Section assignment；Amplitude←Load、predefined field、BC、interaction；Region (set/surface)←BC、load、interaction、constraint、output request 等；Part←Part instance。特例：删除已实例化的 part 时装配中的 part instance 被 suppress；重建同名 part 后可 resume；重命名 part/datum 时引用自动跟随新名。

## Model Tree 与键盘
- Model Tree 与 Results Tree（及 Property module 的 material library）共用左侧面板，点击 Model/Results/Material Library tab 切换；容器项带括号数字，+/- 或左右方向键展开/折叠。
- 快捷键：F1 上下文帮助；Alt+下划线字母访问菜单；树内 Home/End/方向键导航、Del 删除、F2 对容器应用过滤器。

## 常见误区
- **试图 deactivate predefined field**：必须用编辑器中的 Reset to initial。
- **在创建步 deactivate 对象**：不允许；只能先传播到后续步再停用。
- **在非创建步改作用区域**：区域等一致性字段只在创建步可编辑。
- **以为 suppressed 只是隐藏**：suppressed 对象不写入 input file，等同删除，需检查引用。

## 要点速记
1. 先看单元格状态再点按钮——管理器只放行合法状态变更。
2. 改载荷历史用 Move Left/Right；停用用 Deactivate，恢复只能在首停用步。
3. 大批量数据用 Read Data from ASCII File 导入表格。
4. 表格数据可先 Create XY Data 再到 Visualization 校验曲线。
5. suppressed ≠ deactivated：前者全模型剔除，后者按步停用。
6. 删对象前先查引用表（本章），避免悬空引用。

## 关联
- **ch002**：对话框基础、表达式输入、主窗口布局。
- **ch004**：Model Tree/Results Tree 详细操作与 viewport。
- **ch016–ch018**：Property module 中 material/section manager 的实际使用。
- **外部概念**：amplitude 与 prescribed condition 的步内变化规则（Defining an Analysis）。
