# Chapter 002: Python commands / Abaqus/CAE Display Preferences commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：caePrefsAccess module、CaeGuiPrefs object、CaeKerPrefs object

## 核心要点
`caePrefsAccess` 模块用于读写 Abaqus/CAE 首选项文件 `abaqus_2026.gpr`——包括 GUI 显示首选项（guiPreferences）与会话选项（sessionOptions）。需要批量修改 CAE 默认行为、自动部署团队统一配置时使用。

## 关键概念
- **caePrefsAccess**：Python 模块，提供打开、查询、打印首选项文件的函数；`import caePrefsAccess` 后使用。
- **abaqus_2026.gpr**：Abaqus/CAE 首选项文件；每个显示器（display）对应一个独立的 guiPreferences 节；会话默认选项存于 sessionOptions 节。
- **CaeGuiPrefs**：`openGuiPreferences` 返回的对象，可查看/修改 GUI 图形界面默认行为。
- **CaeKerPrefs**：`openSessionOptions` 返回的对象，对应 File→Save Display Options 等可保存的会话选项。
- **backupFile**：`save` 时的可选参数，保存前自动生成编号备份副本，默认 True。

## 命令与 API

### caePrefsAccess 模块函数
| 函数 | 作用 | 返回值 |
|---|---|---|
| `caePrefsAccess.getGuiPrefsFileName()` | 返回 `abaqus_2026.gpr` 的默认文件位置 | String |
| `caePrefsAccess.getDisplayNamesInGuiPreferences(...)` | 返回首选项文件中所有 displayName 的列表 | list[String] |
| `caePrefsAccess.printValuesList(...)` | 打印一组 guiPreferences/sessionOptions 的所有选项及值（path、name、value） | String |
| `caePrefsAccess.openGuiPreferences(...)` | 打开 GUI 首选项以便查看/修改 | `CaeGuiPrefs` 对象 |
| `caePrefsAccess.openSessionOptions()` | 打开会话选项以便查看/修改 | `CaeKerPrefs` 对象 |

注：`getDisplayNamesInGuiPreferences`、`printValuesList`、`openGuiPreferences` 的可选参数在提取文本中缺失（该处参数表未完整提取）。

### CaeGuiPrefs / CaeKerPrefs 方法
```
save(backupFile=True)
```
保存当前对象到 fileName 指定的首选项文件。`backupFile`（Boolean）：是否保存编号备份副本，默认 True。返回 None，无异常。

## 代码示例
```python
import caePrefsAccess

# 定位首选项文件
print(caePrefsAccess.getGuiPrefsFileName())

# 打开会话选项并保存（自动生成备份）
kerPrefs = caePrefsAccess.openSessionOptions()
# ... 修改 kerPrefs 中的选项 ...
kerPrefs.save(backupFile=True)
```
- **说明**：演示打开 `abaqus_2026.gpr` 的 sessionOptions 节并保存修改；GUI 首选项用法相同，改用 `openGuiPreferences`。

## 常见误区
- **直接手工编辑 .gpr 文件**：应通过 `caePrefsAccess` 对象读写，否则格式/版本错误可能损坏首选项。
- **保存前关闭备份**：`backupFile=False` 会丢失回滚手段，除非另有备份策略，保持默认 True。

## 要点速记
1. 用 `caePrefsAccess.getGuiPrefsFileName()` 获取首选项文件实际路径。
2. GUI 行为改 `openGuiPreferences()`（CaeGuiPrefs）；会话选项改 `openSessionOptions()`（CaeKerPrefs）。
3. 修改后必须调用 `save()` 才写入文件。
4. 保留 `backupFile=True` 默认，避免配置损坏无法回滚。
5. 先用 `printValuesList` 打印现有选项名与路径，再做修改。

## 关联
- **ch013**：Canvas 显示相关的 session 选项。
- **ch020**：Display Options 各显示选项对象。
- **外部概念**：Abaqus/CAE 环境文件 `abaqus_v6.env` 与首选项文件的分工。
