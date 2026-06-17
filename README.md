# Better AI-PM · AIPM 面试复盘 Skill 组

[中文](README.md) | [English](README.en.md)

![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-6B46C1)
![Codex Compatible](https://img.shields.io/badge/Codex-Compatible-111827)
![Loop Engineering](https://img.shields.io/badge/Design-Loop%20Engineering-7B61FF)
![Language](https://img.shields.io/badge/Language-ZH-blue)
![License](https://img.shields.io/github/license/VioletScar-Hui/Better_AI-PM)
![Status](https://img.shields.io/badge/Status-Active-success)

`Better_AI-PM` 是一套同时支持 Claude Code 和 Codex 的 **AIPM（AI 产品经理）面试备战 Skill 组**。它面向正在求职、换岗或冲刺 AI 产品经理岗位的人，把"面完一场 → 复盘 → 沉淀 → 针对性补强 → 下一场更强"做成一个**跨面试持续累积、越用越准**的闭环。

它不是一次性的面试问答工具，而是基于 **loop engineering（循环工程）** 设计的系统：每一场面试复盘都是一次"换班的工人"——上一班的记忆只存在文件里。所有经验都沉淀进 `aipm-coach/` 知识库（薄弱点台账、题库、STAR 故事、话术），下一场自动接力。它会**诚实诊断**你回答里的问题、给出**基于你真实简历**的优质答案范例、并**面向 AIPM 改写简历与话术**，绝不编造经历。

仓库已包含 [`LICENSE`](LICENSE)，重要版本变化见 [`CHANGELOG.md`](CHANGELOG.md)。

---

## 核心闭环

```
        ┌─────────────────────────────────────────────┐
        │   aipm-coach/  （跨面试累积的知识库 = 记忆）    │
        │   _rubric · profile · weak-spots ·           │
        │   question-bank · star-stories · resume      │
        └───────▲───────────────▲──────────────▲───────┘
                │ 写             │ 读写          │ 读
        ┌───────┴─────┐  ┌──────┴──────┐  ┌─────┴──────┐
   面完→│ /aipm-retro │→ │ /aipm-resume│  │ /aipm-prep │→面前
        │  逐题复盘    │  │  简历&话术   │  │  冲刺简报   │
        └─────────────┘  └─────────────┘  └────────────┘
```

每复盘一场，`weak-spots.md`（薄弱点台账）就累积你**反复栽倒**的点；`/aipm-prep` 永远先把这些点拎出来给你练。这就是"为后续面试持续加分"的机制。

---

## 三个 Skill（用斜杠命令或自然语言触发）

| 命令 | 干什么 | 什么时候用 | 触发说法 |
|------|--------|-----------|----------|
| **/aipm-retro** | 输入面试逐字稿，按十维标准逐题诊断你的回答问题 + 给基于你真实简历的优质答案（电梯版 + 完整版），并把题目/薄弱点/答案沉淀进知识库 | **面完一场就用** | 复盘面试 / 面完了 / 帮我看看我答得怎么样 |
| **/aipm-resume** | 基于简历 + 累积薄弱点，面向 AIPM 改写简历 bullet（XYZ 句式）+ 提炼自我介绍/项目电梯话术/AI 含量句 | 投递前、或复盘发现表达问题后 | 改简历 / 优化简历 / 帮我提炼话术 / 自我介绍怎么说 |
| **/aipm-prep** | 读知识库，为某场面试出定制简报：必练薄弱点 + 高命中题 + 可复用故事 + 开场话术 + 模拟追问 | **面试前一天冲刺** | 我明天要面 X / 帮我准备面试 / 面前冲刺 |

---

## 适用场景

适合的请求示例：

```text
我刚面完字节的 AIPM 二面，帮我复盘一下，这是逐字稿……
```

```text
我明天要面某独角兽的 AI 产品岗，帮我做个面前冲刺简报
```

```text
帮我针对这个 AIPM JD 改简历，并提炼自我介绍话术
```

不适合触发的场景：

- 只想随便聊聊 AI 产品概念（RAG / Agent / LLM 是什么）。
- 与"面试备战"无关的简历润色（这是通用文书需求，不需要本 Skill 的薄弱点闭环）。
- 一次性问答，不打算累积复盘。

---

## 一个前提：知识库在你的工作目录

本 Skill 组的"记忆"是 `aipm-coach/` 目录里的几个 Markdown 文件——它们存着**你个人的、会不断增长的**面试数据（薄弱点、题库、简历、话术）。

因此无论你把三个 skill 装在哪里，**`aipm-coach/` 必须放在你做面试备战的那个工作目录的根部**，并且每次都从该目录启动 Claude Code / Codex。换个目录就读不到你累积的数据了。

---

## 安装

### 方式 A：项目内安装（推荐，自带知识库）

在你准备用来做面试备战的项目目录下，运行（Claude Code）：

```powershell
$repo = "$env:USERPROFILE\.claude\skill-repos\Better_AI-PM"
if (Test-Path "$repo\.git") { git -C $repo pull --ff-only }
else { git clone https://github.com/VioletScar-Hui/Better_AI-PM.git $repo }

# 1) 安装三个 skill 到当前项目
New-Item -ItemType Directory -Force -Path ".\.claude\skills" | Out-Null
Copy-Item "$repo\skills\*" ".\.claude\skills\" -Recurse -Force

# 2) 初始化知识库（幂等：已存在就保留你的累积数据，不覆盖）
if (-not (Test-Path ".\aipm-coach")) {
  Copy-Item "$repo\aipm-coach" ".\aipm-coach" -Recurse
  Write-Host "知识库已初始化到 .\aipm-coach"
} else {
  Write-Host "已存在 .\aipm-coach，保留你的累积数据，未覆盖"
}
```

Codex 用户把上面的 `.claude\skills` 换成你的项目级/全局 Codex skills 目录即可，知识库步骤完全相同。

### 方式 B：全局安装 skill + 每个项目放知识库

让三个 skill 在任何项目都可用，但知识库仍按项目隔离：

```powershell
$repo = "$env:USERPROFILE\.claude\skill-repos\Better_AI-PM"
if (Test-Path "$repo\.git") { git -C $repo pull --ff-only }
else { git clone https://github.com/VioletScar-Hui/Better_AI-PM.git $repo }

# 全局安装三个 skill
Copy-Item "$repo\skills\*" "$env:USERPROFILE\.claude\skills\" -Recurse -Force

# 在每个面试备战项目目录下，仍需放一份知识库：
# Copy-Item "$repo\aipm-coach" ".\aipm-coach" -Recurse
```

安装后重启 Claude Code 或 Codex，让 Skill 索引重新加载。

### 方式 C：让 AI Agent 按 URL 安装

如果你正在使用 Claude Code 或 Codex，可以直接把这句话发给 Agent：

```text
帮我安装这个 skill：https://github.com/VioletScar-Hui/Better_AI-PM
```

Agent 应解析仓库，把 `skills/` 下的三个子目录安装到对应 skills 目录，并把 `aipm-coach/` 初始化到当前工作目录（已存在则不覆盖）。

---

## 安装后验证

```powershell
Test-Path ".\.claude\skills\aipm-retro\SKILL.md"   # 或全局：$env:USERPROFILE\.claude\skills\...
Test-Path ".\aipm-coach\_rubric.md"
Get-ChildItem ".\.claude\skills" -Filter "aipm-*" | Select-Object Name
```

三个 skill 目录存在、`aipm-coach\` 六个文件齐备即安装成功。

---

## 第一次使用（3 步）

1. 打开 `aipm-coach/profile.md`，填目标岗位类型、目标公司段位、主攻方向——这是所有"优质答案"的校准基准。
2. 把你的简历原文整段贴进 `aipm-coach/resume-current.md`——这是"禁止编造"的真实素材来源。
3. 面完一场后说「复盘面试」并粘贴逐字稿，触发 `/aipm-retro`，系统开始累积。复盘过 1–2 场后，`/aipm-prep` 的简报才真正有针对性。

---

## 它如何保证质量（设计要点）

本 Skill 组的每个 skill 都是一个设计良好的循环，刻意防住智能体长任务的两大失效：

- **机器可核对的完成判据**：每道题都有诊断、每条薄弱点都有具体改进动作、产物都已落盘——不靠"感觉答得不错"。
- **防虚假完成**：移动到下一题前强制自检——答案是否答非所问？是否真实？是否给了可执行改进而非"再练练"？
- **防编造**：优质答案只用你简历 / STAR 里的真实经历，缺的数字标 `[需你补充：xxx]`，绝不虚构项目或数据。
- **崩溃安全 + 幂等**：逐题即时落盘，中断不丢；同一道题再次出现是"合并更新 + 薄弱点计数"，不产生重复条目。
- **越用越准**：`weak-spots.md` 累积每场暴露的问题并计数，`/aipm-prep` 永远先攻你最常错的点。
- **诚实不奉承**：诚实点出真问题，但对答得好的点也明确肯定，让你知道哪些要保持。

---

## AIPM 十维评估标准（`_rubric.md`）

三个 skill 共用同一套度量衡，你可随时修改它来按公司校准：

| 类别 | 维度 |
|---|---|
| 通用 PM（5 维） | 结构性 · 量化结果/impact · 用户/场景洞察 · 决策与权衡 · 表达 |
| AI 特有（5 维） | 模型能力与边界 · AI 产品评估体系 · 数据飞轮与迭代 · AI 风险与边界 · AI 商业判断 |

AI 特有的 5 维是 AIPM 与普通 PM 的分水岭——优质答案至少要体现其中一个。

---

## 生成器元提示词（`aipm-coach-builder.prompt.md`）

仓库根部附带一份**生成器元提示词**：它是这整套 Skill 组的"可复用蓝图"。把它整篇丢给一个构建 Agent，就能在任意项目里重新生成 / 迁移 / 升级这套系统。它写成幂等、非破坏式——**不会覆盖你已累积的真实面试数据**（`weak-spots.md`、`question-bank.md`、`sessions/` 等）。

---

## 仓库结构

```text
Better_AI-PM/
  README.md                      # 中文默认首页
  README.en.md                   # English README
  CHANGELOG.md                   # 版本变更记录
  LICENSE                        # 开源协议（MIT）
  aipm-coach-builder.prompt.md   # 生成器元提示词（可重建整套系统）
  skills/
    aipm-retro/SKILL.md          # 面试复盘（核心循环）
    aipm-resume/SKILL.md         # 简历修改 & 话术提炼
    aipm-prep/SKILL.md           # 面前冲刺简报
  aipm-coach/                    # 知识库模板（你的累积数据的起点）
    _rubric.md                   # AIPM 十维评估标准（度量衡）
    profile.md                   # 求职画像
    resume-current.md            # 简历原文
    star-stories.md              # 可复用 STAR 项目故事
    weak-spots.md                # 薄弱点台账（系统进步的核心）
    question-bank.md             # 题库 + 优质答案
    # sessions/                  # 每场复盘存档（首次复盘时自动创建）
```

---

## 更新方式

```powershell
$repo = "$env:USERPROFILE\.claude\skill-repos\Better_AI-PM"
if (-not (Test-Path "$repo\.git")) { Write-Error "未安装本仓库，请先执行安装命令"; exit 1 }
git -C $repo pull --ff-only
Copy-Item "$repo\skills\*" ".\.claude\skills\" -Recurse -Force   # 全局则换成 $env:USERPROFILE\.claude\skills\
# 注意：只更新 skill 程序逻辑；你的 aipm-coach\ 累积数据保持不动
```

更新后重启 Claude Code 或 Codex。

---

## 常见问题

### Skill 没有触发

确认你的请求带了明确意图（"复盘 / 面前冲刺 / 改简历"），或直接用斜杠命令 `/aipm-retro`、`/aipm-prep`、`/aipm-resume`。并确认是从含 `aipm-coach/` 的工作目录启动的。

### 优质答案里都是 `[需你补充]`

说明 `resume-current.md` 还没填、或某段经历缺真实数字。把简历贴进去、把占位数字补全即可——本系统**刻意不编造**你的经历。

### `/aipm-prep` 说"先去复盘几场"

这是预期行为：知识库还空时简报没有针对性。先用 `/aipm-retro` 复盘 1–2 场已面过的场次，积累薄弱点和题库后再用。

### 我的累积数据会被更新覆盖吗

不会。更新只覆盖 `skills/` 里的程序逻辑；`aipm-coach/` 是你的数据，安装/更新脚本对它幂等保留。

---

## License

本仓库采用 MIT 协议，详见 [`LICENSE`](LICENSE)。
