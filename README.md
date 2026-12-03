# Abaqus 2026 官方文档蒸馏技能包

> 20 个技能 · 605 个文件 · 约 3.5 MB · 提炼自 Abaqus 2026 官方文档（2026-09-27 生成）

本包**不绑定任何 agent 工具**。目录结构遵循 Agent Skills 通用约定（每个技能一个目录，内含 `SKILL.md` 入口 + 附属章节），DSH、Claude Code 等支持 skills 的工具可直接装入；不支持 skills 的工具也能通过项目指令文件或直接读取的方式使用。

> **如果你是 AI agent**，被要求安装这个包：请直接跳到 **第四节「把包丢给 agent 即可安装」**，按那里的步骤与验收标准执行，不要自行猜测或改动目录结构。

---

## 一、这是什么

把 Abaqus 2026 官方文档的 20 本分册，逐章蒸馏成一套**中文可检索知识库**，供 AI agent 在写 inp、选单元、定义接触、配材料、查理论、排查报错时按需查阅。

- 每本分册 = 一个技能目录；入口 `SKILL.md` 给出章节索引与使用提示，正文按官方章节切分为 `chapters/chNNN-*.md`
- 内容不是标题清单，而是**带参数名、默认值、取值范围、互斥条件、适用分析类型**的条目
- 全部为纯 Markdown：不调用 Abaqus、不依赖模型文件、无图片与二进制、可完全离线
- 对照：官方原文 20 本分册约 4.34 GB / 10 855 个 HTML 页面，本包为其中文浓缩索引（约 1/1200 体积）

### 内容清单（20 个分册）

| 技能目录 | 对应官方文档 | 文件数 | 体积 | 典型用途 |
|---|---|---|---|---|
| `abaqus-2026-analysis` | 分析用户指南 | 15 | 86 KB | 分析步、求解控制、收敛 |
| `abaqus-2026-benchmarks` | 基准算例 | 38 | 223 KB | NAFEMS 考核算例与误差水平 |
| `abaqus-2026-cae-scripting` | Scripting / GUI Toolkit 用户指南 | 74 | 324 KB | 脚本接口、界面定制 |
| `abaqus-2026-cae-users-guide` | CAE 用户指南 | 89 | 645 KB | 各模块操作路径、工具集、后处理 |
| `abaqus-2026-configuration` | 配置指南 | 8 | 36 KB | 环境文件、内存磁盘、locale |
| `abaqus-2026-constraints` | 约束指南 | 5 | 26 KB | MPC、tie、coupling、嵌入 |
| `abaqus-2026-elements` | 单元参考 | 42 | 200 KB | 单元库、选型、积分规则 |
| `abaqus-2026-example-problems` | 例题指南 | 31 | 205 KB | 各行业完整例题设置 |
| `abaqus-2026-execution` | 执行指南 | 8 | 47 KB | 命令行、job 提交 |
| `abaqus-2026-getting-started` | 入门指南 | 25 | 142 KB | 全流程教程、非线性基础 |
| `abaqus-2026-interactions` | 相互作用指南 | 18 | 95 KB | 接触、连接器 |
| `abaqus-2026-intro-modeling` | 入门与空间建模 | 5 | 32 KB | inp 语法、节点单元面定义 |
| `abaqus-2026-keywords` | Keyword 参考 | 39 | 268 KB | `*KEYWORD` 卡片速查 |
| `abaqus-2026-materials` | 材料指南 | 30 | 149 KB | 本构模型、参数、标定 |
| `abaqus-2026-output` | 输出指南 | 8 | 49 KB | 输出请求、变量标识符 |
| `abaqus-2026-prescribed-conditions` | 指定条件指南 | 3 | 17 KB | 幅值、初始条件、边界载荷 |
| `abaqus-2026-scripting-reference` | 脚本命令参考 | 88 | 508 KB | Python/C++ 命令对象签名 |
| `abaqus-2026-theory` | 理论手册 | 13 | 91 KB | 单元/本构/界面理论假设 |
| `abaqus-2026-user-subroutines` | 用户子程序指南 | 17 | 158 KB | UMAT/VUMAT/DLOAD 接口 |
| `abaqus-2026-verification` | 验证手册 | 49 | 266 KB | 功能验证算例与结论 |

### 目录结构

```
<解压目录>/
├── README.md                  ← 本文件
├── abaqus-2026-analysis/
│   ├── SKILL.md               ← 入口：name + description + 章节索引
│   └── chapters/
│       ├── ch001-preface-whats-new.md
│       └── ...（共 582 个章节文件）
├── abaqus-2026-benchmarks/
│   └── ...
└── ...                        ← 共 20 个技能目录
```

---

## 二、格式与兼容性

**一个技能 = 一个目录**，目录名即技能名，目录内必须有 `SKILL.md`：

```markdown
---
name: abaqus-2026-keywords
description: 'Abaqus 2026 keyword 语法参考（inp 文件 *KEYWORD 卡片速查），写/改 inp 输入文件时用'
---
```

frontmatter 只依赖 `name` 与 `description` 两个字段，这是各家 agent 工具共同支持的约定，不含厂商私有字段。正文与 `chapters/` 均为纯 Markdown，因此：

| 目标环境 | 能否直接用 | 方式 |
|---|---|---|
| 支持 Agent Skills 的工具（DSH、Claude Code 等） | 能 | 复制目录到该工具的技能目录，见 **A 档** |
| 有项目级指令文件的工具（Cursor、Cline、Copilot、Codex 等） | 能 | 解压保留 + 在指令文件里加索引，见 **B 档** |
| 只提供文件读写能力的任何 agent | 能 | 直接让它按路径读 `SKILL.md`，见 **C 档** |

---

## 三、安装

三种方式按目标环境任选其一。**A 档是首选；不确定时用 A 档，失败再退 B/C。**

### A 档 · 复制到技能目录（推荐）

已确认可用的位置：

| 工具 | 技能目录（Windows / macOS·Linux 同构） |
|---|---|
| DSH | `%USERPROFILE%\.dsh\skills\` 或 `~/.dsh/skills/` |
| Claude Code（用户级） | `%USERPROFILE%\.claude\skills\` 或 `~/.claude/skills/` |
| Claude Code（项目级） | `<项目根>/.claude/skills/` |
| 其他支持 skills 的工具 | 见该工具文档的 skills 目录；认 `SKILL.md + name/description` 即可 |

手动安装（把 20 个目录整体复制到目标技能目录）：

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.dsh\skills" | Out-Null
Copy-Item ".\abaqus-2026-*" "$env:USERPROFILE\.dsh\skills\" -Recurse -Force
(Get-ChildItem "$env:USERPROFILE\.dsh\skills" -Directory -Filter "abaqus-2026-*").Count   # 应为 20
```

**装完必须重启 agent 会话**（技能列表在会话启动时加载）。

### B 档 · 没有技能目录，但有项目指令文件

适用：Cursor（`.cursor/rules/`）、Cline（`.clinerules`）、GitHub Copilot（`.github/copilot-instructions.md`）、Codex 等以指令文件驱动的工具。

1. 把本包解压到一个**固定且稳定的路径**，例如：
   - Windows：`%USERPROFILE%\abaqus-skills\`
   - macOS/Linux：`~/abaqus-skills/`
2. 在该工具的指令文件（`AGENTS.md` / `CLAUDE.md` / `.cursor/rules/abaqus.mdc` / `.clinerules` / `copilot-instructions.md`）末尾追加：

```markdown
## Abaqus 2026 官方文档知识库

本机装有 Abaqus 2026 官方文档蒸馏技能包，路径：<上一步的绝对路径>。
涉及 Abaqus 的 inp 语法、关键字参数、单元选型、接触、材料、约束、输出、理论依据、报错排查时：
1. 先读 <路径>/abaqus-2026-<主题>/SKILL.md，按其中的章节索引定位；
2. 再读命中的 chapters/chNNN-*.md 取细节；
3. 只在确有需要时读取章节，不要一次性加载整个知识库。
```

### C 档 · 什么都没有

解压到固定路径（同上），然后在对话里直接告诉 agent 路径与用法，例如：

> 我的 Abaqus 知识库在 `C:\Users\me\abaqus-skills\`，查关键字时先读 `abaqus-2026-keywords\SKILL.md`，再按索引读对应 chapters 文件。

agent 具备文件读取能力即可使用，无需任何安装。

---

## 四、把包丢给 agent 即可安装（自包含指令）

把本包（目录或 zip）交给任意一台新机器上的任意 agent，并把下面这段原样发给它：

```text
你收到的是「Abaqus 2026 官方文档蒸馏技能包」：20 个目录，每个含 SKILL.md（YAML frontmatter: name/description）与 chapters/*.md。请把本包安装到本机，按以下顺序执行，不要凭猜测改动结构。

1) 探测目标位置，按优先级：
   - 若存在 <用户目录>/.dsh   → 目标 = <用户目录>/.dsh/skills
   - 否则若存在 <用户目录>/.claude → 目标 = <用户目录>/.claude/skills
   - 否则若本机有该 agent 自己的技能/rules 目录 → 用它的 skills 目录
   - 都没有 → 落到 B 档（见第 4 步），目标 = <用户目录>/abaqus-skills

2) A 档安装（有技能目录时）：
   - 把 20 个 abaqus-2026-* 目录整体复制到目标目录下（本包不附带安装脚本，目标目录由你按本机实际情况判断）；
   - 硬性要求：必须整目录复制（SKILL.md + chapters/ 一起），不得只复制 SKILL.md，不得把 20 个目录拆散或改名，不得多套一层同名父目录。

3) 验收（必须实际执行，不得口头声称）：
   - 目标目录下 abaqus-2026-* 目录数 = 20
   - 文件总数 = 605（不含根目录的 README.md）
   - SKILL.md 数 = 20
   - 随机挑 1 个 chapters 文件读前 5 行，确认是中文技术内容且非空

4) B 档安装（无技能目录时）：
   - 把包解压到 <用户目录>/abaqus-skills；
   - 在本机 agent 的指令文件（AGENTS.md / CLAUDE.md / .cursor/rules / .clinerules / copilot-instructions.md，取实际存在的一个）末尾追加索引段，内容为：知识库路径 + 「先读 <路径>/<技能>/SKILL.md，再按索引读 chapters」；
   - 同样执行第 3 步验收。

5) 完成后向用户报告：安装方式（A/B/C）、实际安装路径、四项验收结果。若任一项不符，报告差异并停止，不要自行修补内容。
```

---

## 五、使用

### 触发方式

| 场景 | 做法 |
|---|---|
| 工具支持技能自动匹配 | 直接提任务，如「查 `*CAP PLASTICITY` 有哪些参数」，agent 会自动选中 `abaqus-2026-keywords` |
| 想指定某个分册 | 「用 abaqus-2026-elements 看 C3D10M 适用场景」 |
| 想按章节定位 | 「按 ch012 加载」（读该技能的 `ch012-*.md`） |
| C 档（无技能机制） | 「读 <路径>/abaqus-2026-keywords/SKILL.md，按索引回答问题」 |

### 任务 → 分册对照

| 你要做的事 | 用哪个 |
|---|---|
| 写/改 inp，查某个 `*KEYWORD` 的语法与参数 | `keywords` |
| 选单元类型、查积分规则/附加变量 | `elements` |
| 选接触类型、调接触收敛参数 | `interactions` |
| 定义 MPC / tie / 嵌入 / 耦合 / 周期约束 | `constraints` |
| 选本构模型、标定材料参数 | `materials` |
| 配输出变量与 `*OUTPUT` 请求 | `output` |
| 施加边界条件、载荷、幅值 | `prescribed-conditions` |
| 设计分析步、收敛控制 | `analysis` |
| 写 Python 脚本、ODB 后处理、插件 GUI | `cae-scripting` + `scripting-reference` |
| 写 UMAT/VUMAT 等 Fortran 子程序 | `user-subroutines` |
| 查理论假设（论文引用官方口径） | `theory` |
| 判断「模型错」还是「功能本来如此」 | `verification` + `benchmarks` |
| CAE 界面操作路径 | `cae-users-guide` |
| 命令行提交 job、环境钩子 | `execution` |
| 环境文件、内存/磁盘配置 | `configuration` |
| 找同类问题的完整建模范例 | `example-problems` |

### 三条使用约定

1. **这是提炼，不是原文。** 精确语法/签名/默认值以官方文档为准；关键设置用 `abaqus datacheck` 实测确认。
2. **章节按需加载。** 先读 `SKILL.md` 的章节索引，再读命中章节，避免一次性占满上下文。
3. **脚本示例是 Python 2 旧语法。** 章节按官方原文保留，而 Abaqus 2026 实际是 Python 3，照抄会报错；写脚本以 `scripting-reference` 的签名 + 实跑结果为准。

---

## 六、迁移与版本适配

### 换机器、Abaqus 安装目录不同：不影响使用

技能是纯文本，不含可执行调用、无图片附件。迁移只需把 20 个目录拷到新机器的技能目录（或 B/C 档的固定路径）。

唯一会「过时」的是各 `SKILL.md` 顶部的**原文路径提示**（如 `D:\Program Files\Dassault Systemes\SIMULIA2026doc\English`）。它只用于回查英文原文，不影响加载与正文。本机该路径已不存在，实际为 `D:\ABAQUS2026\document\English`。

批量改写（可选）：

```powershell
cd "$env:USERPROFILE\.dsh\skills"
$newPath = "D:\ABAQUS2026\document\English"    # 换成目标机真实文档路径
Get-ChildItem -Directory -Filter "abaqus-2026-*" | ForEach-Object {
  $f = Join-Path $_.FullName "SKILL.md"
  (Get-Content $f -Raw) -replace 'D:\\Program Files\\Dassault Systemes\\SIMULIA2026doc', $newPath | Set-Content $f -Encoding UTF8
}
```

### Abaqus 版本不同：能用，但分三档对待

内容基于 **2026 版**提炼。偏差不均匀：

**A. 跨版本安全（绝大多数）**
`*STEP`、`*STATIC`、`*EQUATION`、`*CONTACT PAIR`、`*COHESIVE` 等长期稳定语法，以及 `C3D8R / C3D10 / C3D10M` 等单元基本特性，2021/2024 同样适用。

**B. 有版本风险，用前核对**

| 风险类型 | 例子 | 旧版后果 |
|---|---|---|
| 2026 新增功能 | `*ADAPTIVE REMESH`、`*ADAPTIVE REMESH RETAIN`（章节明标「2026 新增」） | 报 unknown keyword |
| 被取代的选项 | `*CAP CREEP` 的 `LAW=STRAIN/TIME` 已被 POWER LAW / TIME POWER LAW 取代 | 旧版可能只认老写法 |
| 求解器支持度差异 | 标注「仅 Standard」「Explicit 不支持」的条目 | 换求解器即报错 |

**C. 判据**
章节中带「2026 新增 / 仅 Standard / Explicit 不支持 / 已被取代」标记的条目，先对照目标版本；无标记的常规语法可直接用。

建议把目标机 `SKILL.md` 的「来源」行改为「内容提炼自 Abaqus 2026；本机为 Abaqus <版本>，文档路径 <路径>」，让后来者知道偏差方向。

---

## 七、常见问题

**Q1. 安装后技能列表里不出现？**
①没重启会话；②目录层级错（应为 `<技能目录>/abaqus-2026-xxx/SKILL.md`）；③`SKILL.md` 的 frontmatter（`name`/`description`）被改坏。

**Q2. 技能能加载但回答笼统？**
只复制了 `SKILL.md`。确认同名目录下存在非空 `chapters/`。

**Q3. 与机器上已有的其他 abaqus 技能冲突吗？**
不冲突。本包只新增 20 个 `abaqus-2026-*` 目录，与 `abaqus-python-automation`、`abaqus-umat-subroutines` 等同名以外的技能互不覆盖；只有同名目录才会被覆盖。

**Q4. 旧版 Abaqus 报 unknown keyword？**
见第六节 B 档，该条目很可能是 2026 新增或被改写，请换目标版本的写法。

**Q5. 照抄章节里的 Python 脚本报语法错误？**
章节保留官方 Python 2 写法，Abaqus 2026 是 Python 3。按 `scripting-reference` 改写或以实跑为准。

**Q6. 如何在 Claude Code / Cursor 等工具里生效？**
Claude Code 走 A 档（`~/.claude/skills/`）；Cursor/Cline/Copilot 等以规则文件驱动的工具走 B 档，把索引段写进各自的指令文件即可。

**Q7. 卸载？**
删除技能目录下 20 个 `abaqus-2026-*` 目录（B/C 档则删除解压目录与指令文件里的索引段），重启会话。本包不写注册表、不动系统目录。

---

## 八、校验与维护

- **来源**：Abaqus 2026 官方文档 20 本分册，2026-09-27 蒸馏
- **统计**：20 个技能目录 / 605 个文件 / 3567 KB / 582 个章节文件，其余为 20 个 `SKILL.md`
- **更新**：拿到新版文档按同样方式重新蒸馏，覆盖同名目录；建议先把旧版改名备份

完整性校验：

```powershell
$d = Get-ChildItem "$env:USERPROFILE\.dsh\skills" -Directory -Filter "abaqus-2026-*"
"目录数: " + $d.Count                                       # 20
"文件数: " + ($d | Get-ChildItem -Recurse -File).Count      # 605
"SKILL.md: " + ($d | Get-ChildItem -Recurse -File -Filter "SKILL.md").Count   # 20
```

```bash
ls -d ~/.dsh/skills/abaqus-2026-* | wc -l                  # 20
find ~/.dsh/skills/abaqus-2026-* -type f | wc -l           # 605
find ~/.dsh/skills/abaqus-2026-* -name SKILL.md | wc -l    # 20
```
