# Chapter 017: Python commands / Datum commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Datum object、DatumAxis object、DatumCsys object、DatumPlane object、DatumPoint object

## 核心要点
本章定义基准（Datum）对象：DatumPoint、DatumAxis、DatumPlane、DatumCsys 及其公共基类。基准几何用于定位草图、切分部件、定义局部坐标系（供 BC/约束的 `localCsys` 引用）。

## 关键概念
- **Datum**：抽象基类，无显式构造器，无成员；各类 Datum 派生自它。访问路径：`mdb.models[name].parts[name].datums[i]`、`mdb.models[name].rootAssembly[.allInstances[name]|.instances[name]|.modelInstances[i]].datums[i]`。
- **无直接构造器**：DatumPoint/Axis/Plane/Csys 都随 Feature 创建而产生——例如 `DatumPointByCoordinate` 方法创建 Feature 对象，进而创建 DatumPoint 对象；创建方法在 Part/Assembly 的 Feature 命令中。
- **DatumCsys**：局部坐标系基准，被 BC、约束、耦合等的 `localCsys`/`csys` 参数引用；提供坐标变换方法。

## 命令与 API

### DatumCsys 方法
- `globalToLocal(coordinates)`：把全局坐标（三元 Float 元组）变换到该局部坐标系，返回三元 Float 元组。（反向 localToGlobal 等方法详见原页面；本段提取文本仅含此项。）

### 各 Datum 成员
| 对象 | 成员 | 含义 |
|---|---|---|
| DatumPoint | `pointOn` | 点的 X/Y/Z 坐标元组 |
| DatumAxis | `pointOn`、`direction` | 轴上一点 + 轴方向向量 |
| DatumPlane | `pointOn`、`normal` | 面上一点 + 法向向量 |

## 代码示例
```python
p = mdb.models['Model-1'].parts['Part-1']
d = p.datums  # 仓库：键为 datum id
for did, datum in d.items():
    if hasattr(datum, 'pointOn'):
        print(did, datum.pointOn)
# 坐标变换（DatumCsys）
# csys = p.datums[3]
# local = csys.globalToLocal((10.0, 0.0, 5.0))
```
- **说明**：遍历 part 的 datums 仓库读取基准位置，并示意 DatumCsys 的全局→局部坐标变换。

## 常见误区
- **直接调用 DatumXxx() 构造**：Datum 对象没有直接构造器，必须用 `DatumPointByCoordinate`、`DatumPlaneByPrincipalPlane` 等 Feature 创建方法生成。
- **用索引当稳定键**：datums 仓库以整数 id 为键，特征重建后 id 可能变化；长期脚本应记录 Feature 名称而非 datum id。

## 要点速记
1. Datum 经 Feature 创建方法生成，对象存入 `datums` 仓库。
2. 需要局部坐标系的参数（localCsys/csys）都引用 DatumCsys 对象。
3. 用 `pointOn/direction/normal` 成员做几何计算与校验。
4. 全局↔局部换算用 DatumCsys 的坐标变换方法，不要手写旋转矩阵。

## 关联
- **ch007**：ParallelCsys 等装配定位特征使用 DatumCsys。
- **ch008**：InterestingPoint/ReferencePoint 等其他定位辅助对象。
- **ch010/ch011/ch015**：BC 与约束的 `localCsys` 参数。
- **外部概念**：Feature 命令（Part/Assembly 的 Datum*By* 创建方法）。
