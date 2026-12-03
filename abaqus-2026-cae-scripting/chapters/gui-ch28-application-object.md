# Chapter gui-28: Creating a customized application / The application object

> 来源：Abaqus GUI Toolkit User’s Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：The application object；Common methods

## 核心要点
本章讲应用对象 `AFXApp`：每个应用有一个，管理消息队列、定时器、chores、GUI 更新等系统设施；介绍其构造参数（注册表键占位）与最常用方法（取主窗口、产品名、版本号等）。

## 关键概念
- **AFXApp**：应用对象，通常在 startup 文件中创建；管理 message queue、timers、chores、GUI updating 等系统设施。
- **构造签名**：`AFXApp(appName, vendorName, productName, majorNumber, minorNumber, updateNumber, prerelease)`。
- **registry 键**：application name 与 vendor name 用作注册表键；注册表保存会话间持久的设置（如应用在桌面上的大小和位置）。目前 Abaqus 未使用注册表，这些键是为未来能力预留的占位；注册表将有分区以区分"厂商全部产品"与"厂商某产品"级设置。
- **标题栏默认显示**：默认主窗口标题栏显示 product name 与版本号（见 gui-ch29 标题栏）。
- **getAFXApp()**：任意代码处获取应用对象句柄：`app = getAFXApp()`。

## 命令与 API
| 方法 | 说明 |
| --- | --- |
| `getAFXApp()` | 获取应用对象 |
| `app.getAFXMainWindow()` | 返回主窗口对象句柄 |
| `app.getProductName()` | 返回产品名 |
| `app.getVersionNumbers()` | 返回 `(majorNumber, minorNumber, updateNumber)` 元组 |
| `app.getPrerelease()` | 是 prerelease 则返回 True |
| `app.ringBell()` | 响系统铃 |

## 代码示例
```python
app = getAFXApp()
mw = app.getAFXMainWindow()
product = app.getProductName()
major, minor, update = app.getVersionNumbers()
if app.getPrerelease():
    release = '%s %s.%s-PRE%s' % (product, major, minor, update)
else:
    release = '%s %s.%s-%s' % (product, major, minor, update)
```
- **说明**：取应用对象、主窗口与版本信息的惯用法（Help toolset 定制 About 对话框时即用此模式，见 gui-ch26）。

## 常见误区
- **误以为注册表已生效**：appName/vendorName 目前只是占位，Abaqus 并未用注册表存设置；不要依赖它做持久化。
- **随处新建 AFXApp**：应用对象每应用一个，在 startup 文件创建；其余代码一律用 `getAFXApp()` 获取。

## 要点速记
1. 用 `getAFXApp()` 在任意位置取应用对象。
2. 用 `getAFXMainWindow()` 拿主窗口再做菜单/工具栏/toolset 操作。
3. 用 `getProductName()/getVersionNumbers()/getPrerelease()` 拼版本字符串。
4. 需要提醒用户时调 `ringBell()`。

## 关联
- **gui-ch27**：startup 脚本中 AFXApp 的创建与 init/create/run 流程。
- **gui-ch29**：主窗口各区域；标题栏默认显示产品名与版本。
- **gui-ch26**：Help toolset 用版本方法定制 About 对话框。
- **外部概念**：单例模式（应用级全局对象）。
