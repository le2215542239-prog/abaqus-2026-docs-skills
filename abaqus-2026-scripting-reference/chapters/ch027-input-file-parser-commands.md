# Chapter 027: Python commands / Input File Parser commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：InputFile object / Keyword object / AbaqusNDarray object

## 核心要点
本章覆盖 inpParser 模块：读取并解析 Abaqus input 文件为 InputFile / Keyword 对象树，供脚本检查或修改 inp 内容。需要在 CAE 外部批量处理 input 文件时查本章。

## 关键概念
- **InputFile**：存储 input 文件定义的对象；成员 `file`、`directory`、`includes`、`missingIncludes`。
- **Keyword**：单个 keyword 的对象表示；成员 `name`（keyword 名）、`parameter`（参数字典）、`data`（数据行）。
- **KeywordSequence**：`parse()` 的返回类型，keyword 序列。
- **AbaqusNDarray**：派生自 numpy.ndarray 的数值数据容器，但元素以标准 Python 类型返回；当首列是整数时 `colZeroIsInt=True`（其余两种数值情形为 False）。

## 命令与 API

### inpParser.InputFile
`inpParser.InputFile(file, directory=...)`
- `file`：input 文件路径字符串。
- `directory`：可选，input 文件所在目录。

### InputFile.parse
`parse(organize=False, verbose=False, bulk=True, usePyArray=False)` → KeywordSequence
- `organize`：Boolean，是否把 keyword 组织为子选项结构。
- `verbose`：Boolean，True 时打印致命错误信息；无错则无输出。
- `bulk`：Boolean，是否解析 bulk 数据（节点/单元等），默认 True。
- `usePyArray`：Boolean，True 时 keyword 数据值可返回 AbaqusNDarray；大节点数组建议开启。默认 False。
- 异常：重复解析同一 InputFile 时第二次起抛 ValueError。

### Keyword 成员
| 成员 | 类型 | 说明 |
|---|---|---|
| name | String | keyword 名 |
| parameter | Dict[str, str] | keyword 参数 |
| data | — | keyword 数据行（usePyArray 时可为 AbaqusNDarray） |

## 代码示例
```python
import inpParser
inp = inpParser.InputFile(file='Job-1.inp')
kws = inp.parse(usePyArray=True, verbose=True)
for kw in kws:
    print(kw.name, kw.parameter)
    if kw.name == 'NODE':
        arr = kw.data[0]          # AbaqusNDarray
        print(arr.colZeroIsInt)   # True：首列为节点号
print(inp.missingIncludes)        # 找不到的 *INCLUDE 文件
```
- **说明**：演示读取 inp、解析 keyword 序列并遍历；大模型用 `usePyArray=True` 获得数组化数据。

## 常见误区
- **重复 parse**：同一 InputFile 对象只能解析一次，再次调用抛 ValueError；需要重新解析就新建对象。
- **漏看 missingIncludes**：*INCLUDE 文件缺失时解析不报错，要查 `missingIncludes` 成员。
- **bulk=False 丢数据**：关闭 bulk 后节点/单元等 bulk 数据不解析，只留 keyword 骨架。
- **混淆 numpy 类型**：AbaqusNDarray 返回标准 Python 数值，不是 numpy 标量类型。

## 要点速记
1. 入口是 `inpParser.InputFile(file=...)`，再调 `parse()`。
2. 大数值数组开 `usePyArray=True`。
3. 每个 InputFile 只 parse 一次。
4. 解析后检查 `includes` / `missingIncludes`。
5. Keyword 三要素：name、parameter、data。

## 关联
- **ch032**：Job 命令（JobFromInputFile 直接由 inp 建 job）。
- **ch043**：Mdb 命令（由 inp 生成模型）。
- **外部概念**：Abaqus input 文件语法（keyword、parameter、data line）。
