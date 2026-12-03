# Chapter 052: Python commands / Optimization commands（3/3）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：BeadPointSymmetry、BeadRotationalSymmetry

## 核心要点
优化命令第 3 块（收尾），覆盖 Bead（加强筋）任务的两个对称几何限制：点对称与旋转对称。本分块页面较少，内容从简。

## 关键概念
- **BeadPointSymmetry(name, region, csys=None)**：加强筋点对称限制；`region` 为 Region 对象（必填）；`csys` 为 DatumCsys 或 None（默认全局坐标系，其原点定义对称点）；查询该成员时返回 Int（内部 id）。
- **BeadRotationalSymmetry(name, angle, region, axis=AXIS_1, csys=None)**：加强筋旋转对称限制；`angle` 为重复扇段角度（度，Float，必填）；`axis`=AXIS_1（默认）/AXIS_2/AXIS_3 为对称轴。

## 命令与 API
| 方法 | 路径 | 必填参数 | 可选参数 |
|---|---|---|---|
| `BeadPointSymmetry` | `mdb.models[name].optimizationTasks[name].BeadPointSymmetry` | name、region | csys |
| `BeadRotationalSymmetry` | `mdb.models[name].optimizationTasks[name].BeadRotationalSymmetry` | name、angle、region | axis、csys |

两者均无异常声明，返回对应几何限制对象，存入任务的 `geometricRestrictions` 仓库。

## 代码示例
```python
task = mdb.models['Model-1'].optimizationTasks['Bead-Task']
task.BeadPointSymmetry(name='ptSym', region=region1)
task.BeadRotationalSymmetry(name='rotSym', angle=90.0, region=region1,
                            axis=AXIS_3)
```
- **说明**：在加强筋任务上挂 90 度四重旋转对称与点对称限制。

## 常见误区
- **csys 查询返回 Int**：与 ch050 中 DesignResponse 相同，csys 成员被查询时返回内部标识而非 DatumCsys 对象。
- **angle 单位是度**：不是弧度。

## 要点速记
1. Bead 对称限制与同族 Shape/Sizing/Topology 对称限制签名同构。
2. 对称轴/对称点默认用全局坐标系，自定义方向传 DatumCsys。
3. 几何限制建在任务上，不进 region 定义本身。

## 关联
- **ch050**：OptimizationTask、BeadTask 与其余 Bead 几何限制（BeadFilter、BeadFixedRegion、BeadGrowth、BeadPenetrationCheck、BeadPlanarSymmetry）。
- **外部概念**：Tosca 加强筋优化对称约束。
