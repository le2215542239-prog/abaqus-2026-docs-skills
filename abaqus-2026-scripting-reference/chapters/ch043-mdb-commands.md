# Chapter 043: Python commands / Mdb commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Mdb object、Mdb commands（upgradeMdb）

## 核心要点
Mdb 是 Abaqus/CAE 模型数据库对象，负责打开/保存 .cae、导入 CAD 几何、辅助 Mdb 模型复制与版本升级。写批量建模脚本的第一步几乎都是 `openMdb` 或新建 `Mdb`。

## 关键概念
- **Mdb(pathName=)**：构造空模型数据库；pathName 为保存路径（无扩展名时自动加 .cae），默认空串。
- **openMdb(pathName)**：打开现有 .cae；异常包括 `MdbError: invalid model database`、`MdbError: incompatible release number`、`MdbError: cannot open file`（占用等）。
- **CAD 导入系列**：`openAcis`、`openCatia`、`openEnf`、`openIges`、`openParasolid`、`openStep`、`openVda`、`openSolidworks` 均返回 AcisFile 对象，供 `PartFromGeometryFile` 使用。
- **openAuxMdb / copyAuxMdbModel**：打开辅助 Mdb 并把其中模型复制进当前 Mdb。
- **upgradeMdb(existingMdbPath, upgradedMdbPath)**：模块级命令，把旧版本 Mdb 升级到当前版本并写日志（upgradedMdbPath.log）。

## 命令与 API
| 方法 | 关键参数 | 说明 |
|---|---|---|
| `Mdb(pathName='')` | pathName | 新建空 Mdb |
| `openMdb(pathName)` | pathName | 打开现有 .cae |
| `save()` | — | 保存到 pathName 成员指定位置；pathName 为空报 `MdbError: cannot save file: pathname member is empty`；`abaqus.cae` 为非法文件名 |
| `saveAs(pathName)` | pathName | 另存为 |
| `close()` | — | 关闭并新建空 Mdb（不保存） |
| `openAcis(fileName, scaleFromFile=OFF)` | — | 导入 ACIS |
| `openCatia(fileName, topology=SOLID, convertUnits=OFF, combineBodies=...)` | topology=SOLID/SHELL/WIRE | 导入 CATIA V5 |
| `openEnf(fileName, fileType, topology=SOLID, convertUnits=OFF)` | fileType="ideas"/"proe"/"catiav5" | 导入 Elysium 中性文件 |
| `openIges(fileName, trimCurve=DEFAULT, scaleFromFile=OFF, msbo=False, includedLayers=..., topology=SOLID, uniteWires=ON)` | trimCurve=DEFAULT/PARAMETRIC_DATA/THREED_DATA | 导入 IGES |
| `openParasolid(fileName, topology=SOLID)` | — | 导入 Parasolid |
| `openStep(fileName, scale=1.0)` | scale | 导入 STEP |
| `openVda(fileName)` / `openSolidworks(fileName, topology=SOLID)` | — | 导入 VDA-FS / Solidworks |
| `openAuxMdb(pathName)` / `closeAuxMdb()` / `getAuxMdbModelNames()` / `copyAuxMdbModel(fromName, toName=...)` | — | 辅助 Mdb 操作；未开辅助库报 `MdbError: The auxiliary Mdb was not opened.`；模型不存在报 KeyError |
| `upgradeMdb(existingMdbPath, upgradedMdbPath)` | — | 升级旧 Mdb；失败报 `MdbError: cannot convert file` |
| `importDxf(fileName)` | — | 由 DXF 建 ConstrainedSketch（仅有限实体支持） |

**Mdb 成员**：`version`（版本号 Int）、`lastChangedCount`（变更计数 Float）、`jobs`、`adaptivityProcesses`、`coexecutions`、`optimizationProcesses`、`meshEditOptions`、`models`（Model 仓库）、`customData`、`annotations`。

## 代码示例
```python
from abaqus import *
mdb = openMdb(pathName='myModel.cae')
print(mdb.models.keys())
mdb.saveAs(pathName='myModel_v2.cae')
# 从辅助库复制模型
mdb.openAuxMdb(pathName='library.cae')
for name in mdb.getAuxMdbModelNames():
    mdb.copyAuxMdbModel(fromName=name)
mdb.closeAuxMdb()
# 命令行升级
# abaqus cae -upgradeMdb old.cae new.cae
upgradeMdb(existingMdbPath='old.cae', upgradedMdbPath='new.cae')
```
- **说明**：演示打开、另存、辅助 Mdb 模型复制与版本升级的典型流程。

## 常见误区
- **跨版本直接打开**：旧版本 .cae 用 openMdb 会报 incompatible release，需先 upgradeMdb。
- **close() 不保存**：close 直接丢弃未保存修改并新建空库；保存须先 save/saveAs。
- **占用冲突**：.cae 已被另一 CAE 会话以写模式打开时 openMdb 报 cannot open file。

## 要点速记
1. 批处理脚本入口：`openMdb(pathName=...)`，保存用 `saveAs`。
2. CAD 几何导入统一返回 AcisFile，再经 Part 的 `PartFromGeometryFile` 落成部件。
3. 复用模型库用 openAuxMdb + copyAuxMdbModel。
4. 版本升级用 upgradeMdb，日志写到 <upgradedMdbPath>.log。
5. 模型、作业、优化进程都在 mdb.models / mdb.jobs 等仓库成员下。

## 关联
- **ch046**：Model 命令（mdb.models 仓库的成员对象）。
- **ch053**：PartFromGeometryFile 消费 AcisFile。
- **外部概念**：.cae 文件格式、abaqus cae 命令行、*upgrade 工具。
