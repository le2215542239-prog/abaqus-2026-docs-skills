# 决策速查（cheatsheet）

> Abaqus 2026 CAE Scripting 知识库配套速查。只给决策，不给定义（→ glossary.md）和长文（→ chapters/）。

## 1. 定制形态选择

| 当… | 选… | 来源 |
|---|---|---|
| 在标准 CAE 上叠加功能、不改 CAE 标准特性 | plug-in（挂 Plug-ins 菜单） | gui-ch02 |
| 要改 CAE 标准特性、完全自控入口 | 自定义应用（AFXApp + startup script） | gui-ch02/27 |
| 快速试验对话框设计 | prototype 应用（`abaqus cae -custom prototypeApp -noStartup`） | gui-ch02 |
| 要 Print 对话框 | 必须自定义应用（plug-in 拿不到 print form） | gui-ch15 |

## 2. Mode 选择

- 只弹对话框收集输入 → **form mode**（AFXForm）。
- 需要在当前视口绘制/高亮/拾取 → **procedure mode**（AFXProcedure），form mode 不承担视口交互。
- procedure 里穿插弹对话框 → 用 AFXDialogStep 步骤。（gui-ch19/22）

## 3. 对话框基类选择

| 需求 | 基类 | 来源 |
|---|---|---|
| 只弹 error/warning/info 提示 | 消息对话框（预置） | gui-ch12 |
| 收集数据交给 mode/命令处理（绝大多数） | **AFXDataDialog** | gui-ch14 |
| 收集数据但 module/非持久 toolset 管理需求不适用 | AFXDataDialog（仍然） | gui-ch14 |
| 完全自定义界面、自己管行为基础设施 | AFXDialog | gui-ch13 |
| 文件/打印/颜色选择 | 通用对话框（AFXFileSelectorDialog 等） | gui-ch15 |

## 4. ODB 路线选择

| 当… | 选… | 来源 |
|---|---|---|
| 读结果做提取/计算/批处理 | Python `openOdb`（odbAccess） | scr-ch25 |
| 写派生结果/外部数据成 ODB | Python `Odb()` 建库写回 | scr-ch26 |
| 大模型批量处理、Python 太慢 | C++ 接口（`odb_initializeAPI`、ABQodb、bulk data） | scr-ch29/32/35 |
| 只要渲染云图/动画成 PNG | `import visualization` + 视口 + `session.printToFile` | scr-ch21/03 |
| 场间加减/包络/坐标变换 | FieldOutput 级运算（maxEnvelope 等），勿逐 FieldValue 循环 | scr-ch27 |
| C++ 程序提速 | 循环外缓存 size()/values()；用 `&` 引用接收返回值 | scr-ch38 |

## 5. 控件选型速查

| 需求 | 控件 | 来源 |
|---|---|---|
| 单值输入（带类型校验） | AFXTextField（连 keyword 自动校验） | gui-ch04 |
| 多行文本 | FXText | gui-ch04 |
| 列表多选 | AFXList（自身不画边框，包进 FRAME_SUNKEN 框架） | gui-ch05 |
| 下拉单选 | AFXComboBox；条目带图标用 AFXListBox | gui-ch05 |
| 数值范围/计数 | Slider / Spinner | gui-ch06 |
| 层级结构 | FXTreeList；可勾选选项树用 AFXOptionTreeList | gui-ch07 |
| 二维表格（表头/类型/排序/右键菜单） | AFXTable | gui-ch08 |
| 长任务反馈 | AFXProgressBar（scanner/iterator 模式） | gui-ch09 |
| 多选一 radio | option mode（ID>0）；SymConstKeyword 用 `.getId()`，不可接 FXCheckButton | gui-ch17 |
| 布尔开关 | FXCheckButton 接 AFXBoolKeyword（ID=0） | gui-ch17 |

## 6. 常见陷阱速查

| 陷阱 | 正确做法 | 来源 |
|---|---|---|
| 对话框 unpost 后状态全丢 | 想保留状态（如表格列宽）用 `DIALOG_UNPOST_DESTROY`（destroy≠delete） | gui-ch14 |
| processUpdates 里做耗时操作 | 只放 enable/disable、show/hide；耗时逻辑移到按钮 handler | gui-ch11/14 |
| `repo.keys()[i]` 按下标取对象 | 多数 Repository 无序，用键名访问 | scr-ch09 |
| `if member == OFF:` 判布尔 | 布尔打印有歧义，用 `if (member):` 真假测试 | scr-ch09 |
| 忘记导入常量 | 用 `ON/THREE_D/INTEGRATION_POINT` 前 `from abaqusConstants import *` | scr-ch09/25 |
| `del myMaterial` 以为删了对象 | 删对象用完整路径 `del mdb.models[...].materials['x']`；删变量不删对象 | scr-ch14 |
| 用 `faces[3]` 整数 id 选几何 | 改用 `findAt` 坐标定位 | scr-ch14 |
| 构造器里指定对话框尺寸/位置 | 交给 toolkit 自动布局；要可变尺寸用 DECOR_RESIZE | gui-ch13 |
| `create()` 之后新建 widget 不显示 | 手动调该 widget 的 `create()`（手动 post 对话框先 create 再 show） | gui-ch09 |
| toolset 组件建好了却不显示 | registerToolset 补对应 `GUI_IN_*` 位置标志；组件 parent 用 toolset | gui-ch24/25 |
| 插件 toolset 用 registerToolset | 用 `registerPluginToolset()` | gui-ch26/31 |
| 等完 job 直接后处理 | `waitForCompletion` 后先查作业状态是否成功 | scr-ch16 |
| ODB 里找载荷/照搬 `mdb.models[...]` 路径 | ODB model data 无载荷，且无 models 层，用 `odb.rootAssembly...` | scr-ch24 |
| 官方旧示例直接运行报错 | 章节保留 Python 2 语法（execfile、print 语句、has_key）；2026 内核为 Python 3，须改写 | SKILL.md |

## 7. 命令层归属一行判定

- 写进 .jnl/.rpy、操作模型/结果数据 → kernel 命令（ASI）。
- 仅在 GUI 进程收集输入、拼命令串 → GUI 命令（abaqusGui）。
- GUI 侧查内核数据：要快用 `from abaqusGui import mdb, session`（代理，可能滞后）；要最新用 `from kernelAccess import mdb, session`（IPC，慢；startup 完成前不得查询）。（gui-ch16/17）
