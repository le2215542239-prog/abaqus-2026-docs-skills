# Chapter 009: Python commands / Beam Section profile commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Profile object、ArbitraryProfile、BoxProfile、ChannelProfile、CircularProfile、GeneralizedProfile、HatProfile、HexagonalProfile、IProfile、LProfile、PipeProfile、RectangularProfile、TProfile、TrapezoidalProfile

## 核心要点
本章定义梁截面形状（profile）对象，供 BeamSection 引用。创建梁/桁架截面时先按结构形状选 profile 类型，再查对应构造器参数（各尺寸字母的含义见官方 Beam Cross-Section Library）。

## 关键概念
- **Profile**：梁截面形状的仓库对象；创建路径统一为 `mdb.models[name].XxxProfile` 或 `session.odbs[name].XxxProfile`；构造器异常均为 RangeError。
- **beamProfilesFromOdb**：`mdb.models[name].beamProfilesFromOdb(fileName)` 从 ODB 读取并生成 Profile 对象列表，放入 profiles 仓库。
- **尺寸字母约定**：`a/b/c/d` 为外形尺寸；`t/t1..t4/tf/tw` 为壁厚/翼缘厚/腹板厚；`r` 为外半径；`h` 为高；`l` 为 1 轴偏移；`o` 为 2 轴偏移。字母含义必须对照 Beam Cross-Section Library 图示，切勿凭直觉猜。

## 命令与 API（按类型）

| Profile | 必填参数 | 备注 |
|---|---|---|
| CircularProfile | name, r | r=外半径 |
| PipeProfile | name, r, t | r=外半径, t=壁厚 |
| RectangularProfile | name, a, b | 实心矩形 |
| HexagonalProfile | name, r, t | 约束 t < (√3/2)·r |
| BoxProfile | name, a, b, uniformThickness, t1；可选 t2, t3, t4 | uniformThickness=OFF 时 t2–t4 必填（各段壁厚） |
| LProfile | name, a, b, t1, t2 | 约束 t1 < b、t2 < a（翼缘长/厚） |
| TProfile | name, b, h, l, tf, tw | tf < h、tw < b；l=1 轴距腹板边缘偏移 |
| IProfile | name, l, h, b1, b2, t1, t2, t3 | b1/b2 底/顶翼缘宽，t1/t2 底/顶翼缘厚，t3 腹板厚，l=1 轴偏移 |
| ChannelProfile | name, l, h, b1, b2, t1, t2, t3, o | b1/b2 下/上翼缘宽，t1/t2 下/上翼缘厚，t3 腹板厚，o=2 轴偏移（均为正值） |
| HatProfile | name, l, h, b, b1, b2, t1, t2, t3 | b=底宽，b1/b2 上/下翼缘宽，t1/t2 上/下翼缘厚，t3 腹板厚 |
| TrapezoidalProfile | name, a, b, c, d | a,b,c 为正值，d 可为任意 Float |
| GeneralizedProfile | name, area, i11, i12, i22, j, gammaO, gammaW | 直接给定截面特性：面积、绕 1/2 轴弯曲惯量、交叉弯曲惯量 i12、扭转常数 J、扇性矩 Γ₀、翘曲常数 Γw |
| ArbitraryProfile | name, table | table：首行 (x₁, y₁) 首点坐标；后续每行 (x, y, 厚度) 下一点坐标与该段厚度 |

## 代码示例
```python
mdb.models['Model-1'].IProfile(name='I-200', l=100.0, h=200.0,
    b1=100.0, b2=100.0, t1=12.0, t2=12.0, t3=8.0)
mdb.models['Model-1'].BoxProfile(name='Box-1', a=100.0, b=60.0,
    uniformThickness=ON, t1=5.0)
mdb.models['Model-1'].ArbitraryProfile(name='Arb-1',
    table=((0.0, 0.0), (50.0, 0.0, 5.0), (50.0, 40.0, 4.0)))
```
- **说明**：创建工字钢、均匀壁厚箱形与任意折线三种 profile；ArbitraryProfile 首行无厚度列。

## 参考表（选型）
- 实心圆杆 → CircularProfile；圆管 → PipeProfile；矩形 → RectangularProfile
- 标准型钢：I（工字）/L（角钢）/T（T 形）/Channel（槽钢）/Hat（帽形）
- 非标准薄壁 → BoxProfile（uniformThickness=OFF）或 ArbitraryProfile
- 已知截面特性、不关心形状 → GeneralizedProfile
- 从既有结果复用 → `beamProfilesFromOdb`

## 常见误区
- **BoxProfile 设 uniformThickness=OFF 只给 t1**：此时 t2–t4 必填，缺省 0.0 会导致非法截面。
- **违反几何约束**：HexagonalProfile 的 t < (√3/2)r、LProfile 的 t1<b/t2<a、TProfile 的 tf<h/tw<b；违反抛 RangeError。
- **ArbitraryProfile 首行也写厚度**：第一段序列只有坐标两项，厚度从第二行开始出现。
- **把 profile 当 section**：profile 只是形状，必须与 BeamSection 关联并赋予部件才生效。

## 要点速记
1. 先选 profile 类型，再按 Beam Cross-Section Library 图逐一确认尺寸字母含义。
2. 非等厚薄壁箱形务必给全 t1–t4。
3. 只需截面特性时用 GeneralizedProfile，省去几何参数。
4. 复用旧模型截面用 `beamProfilesFromOdb('xxx.odb')`。
5. ChannelProfile/HatProfile 为 2024 GA 新增，旧版本脚本不可移植使用。

## 关联
- **ch001**：Channel/HatProfile 的引入版本记录。
- **ch007**：`getMassProperties` 的 UNSUPPORTED_BEAM_PROFILES 警告列出受支持的 profile 类型。
- **外部概念**：BeamSection、Beam Cross-Section Library、梁截面方向（n1 向量）。
