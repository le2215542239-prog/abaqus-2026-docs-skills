# Chapter scr-31: Accessing an Output Database / Object model for the output database（C++）

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Model data（C++）/ Results data（C++）/ Compiling and linking your C++ source code

## 核心要点
C++ API 视角的 ODB 对象模型：model data 的各组成（parts/root assembly/instances/materials/sections/section assignments/section categories/解析刚面/刚体/预紧截面/interactions）与 results data（steps/frames/field/history）的概念定义；并给出 C++ 后处理程序的编译链接规则。

## 关键概念
- **Part**：ODB 中是节点/单元/面/集合的集合，是实例的"蓝图"，可多次实例化；可为刚体或可变形体。
- **Root assembly**：定位后的实例集合，ODB 中只有一个；分析即在其上定义边界/约束/相互作用/载荷史。
- **Part instance**：part 在装配中的一次使用，继承 part 的网格与截面定义，各自独立定位。
- **Materials / Sections**：只有装配中**实际用到**的材料与截面才复制进 ODB。
- **Section assignments**：把截面关联到实例区域，随实例化传播。
- **Section categories / Section points**：按相同截面定义分组区域；截面点标识结果位置（如壳的顶/底面）。
- **Interactions**：只有 contact pair 定义的接触相互作用写入 ODB；interaction properties 只写切向摩擦行为。
- **载荷不可访问**：ODB 不含 loads。
- **Results data**：step（关联分析 procedure）→ frame（每个输出增量一帧；特征模态/频率各占一帧）→ field output（大范围、完整变量组）/ history output（单点小范围、可请求单变量，汇聚于 HistoryRegion：node/integration point/region/whole model）。

## 命令与 API
- 编译链接：C++ 后处理程序必须用 Abaqus 执行过程的 `make` 参数编译链接（见 Making User-Defined Executables and Subroutines）。
- **入口**：程序不能含 C++ `main`，必须从 `ABQmain` 开始：

```cpp
#include <odb_API.h>
int ABQmain(int argc, char **argv) {
    // Insert user code here
    return 0;
}
```
- 命令行参数按标准 main 语义传入 `ABQmain`。
- 编译/链接命令由 Abaqus 环境文件中的 `compile_cpp` 与 `link` 参数决定。

## 常见误区
- **自己写 main()**：链接会失败；入口必须是 `ABQmain`。
- **假设 ODB 含全部模型数据**：载荷不可用；只有用过的材料/截面才在库里；接触只限 contact pair、属性只限切向摩擦。
- **绕过 abaqus make**：直接用系统编译器常因链接库/选项不对失败；编译参数以环境文件 `compile_cpp`/`link` 为准。

## 要点速记
1. 用 `ABQmain` 代替 `main`，并用 `abaqus make` 编译链接。
2. 包含头文件 `#include <odb_API.h>`。
3. 记住 ODB 模型数据子集：无载荷、材料/截面仅取装配所用。
4. 场输出按帧读、历史输出按 HistoryRegion 读。

## 关联
- **scr-ch24**：Python 版同一对象模型，概念一致。
- **scr-ch32**：在既有应用中初始化 C++ 接口的细节。
- **scr-ch35/36**：C++ 读写 ODB 的具体代码。
- **外部概念**：C++ 编译链接流程；共享库入口约定。
