# Better AI-PM · AIPM Interview Retro Skill Group

[中文](README.md) | [English](README.en.md)

![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-6B46C1)
![Codex Compatible](https://img.shields.io/badge/Codex-Compatible-111827)
![Loop Engineering](https://img.shields.io/badge/Design-Loop%20Engineering-7B61FF)
![Language](https://img.shields.io/badge/Language-ZH-blue)
![License](https://img.shields.io/github/license/VioletScar-Hui/Better_AI-PM)
![Status](https://img.shields.io/badge/Status-Active-success)

`Better_AI-PM` is a Claude Code and Codex compatible **skill group for AI Product Manager (AIPM) interview preparation**. It is built for people who are job-hunting, switching tracks, or pushing for an AI PM role, and it turns "finish an interview → retro → accumulate → targeted reinforcement → do better next time" into a **cross-interview, compounding** loop that gets sharper the more you use it.

It is not a one-shot Q&A tool. It is designed around **loop engineering**: every retro session is a fresh "shift worker" whose only memory lives in files. All experience is persisted into the `aipm-coach/` knowledge base (a weak-spot ledger, a question bank, STAR stories, talking points), and the next session picks up automatically. It will **diagnose your answers honestly**, produce **model answers grounded in your real resume**, and **rewrite your resume and talking points for AIPM roles** — never fabricating experience.

This repository includes a [`LICENSE`](LICENSE) file. See [`CHANGELOG.md`](CHANGELOG.md) for version history.

---

## The Core Loop

```
        ┌─────────────────────────────────────────────┐
        │   aipm-coach/  (cross-interview KB = memory)  │
        │   _rubric · profile · weak-spots ·           │
        │   question-bank · star-stories · resume      │
        └───────▲───────────────▲──────────────▲───────┘
                │ write          │ read/write    │ read
        ┌───────┴─────┐  ┌──────┴──────┐  ┌─────┴──────┐
 after →│ /aipm-retro │→ │ /aipm-resume│  │ /aipm-prep │→ before
        │  per-Q retro │  │ resume&pitch │  │  sprint brief│
        └─────────────┘  └─────────────┘  └────────────┘
```

Every retro appends to `weak-spots.md` (the weak-spot ledger), which tracks the issues you **keep tripping over**; `/aipm-prep` always surfaces those first. That is the mechanism behind "keep adding value to your future interviews."

---

## The Three Skills (trigger by slash command or natural language)

| Command | What it does | When to use | Trigger phrases |
|------|--------|-----------|----------|
| **/aipm-retro** | Take an interview transcript, diagnose each answer against a 10-dimension rubric, and produce model answers (elevator + full) grounded in your real resume — then persist questions / weak spots / answers into the KB | **Right after an interview** | retro this interview / I just finished / how did I do |
| **/aipm-resume** | Using your resume + accumulated weak spots, rewrite resume bullets for AIPM roles (XYZ style) and distill self-intro / project elevator pitches / AI-value lines | Before applying, or after a retro reveals delivery issues | fix my resume / polish my resume / help me with talking points |
| **/aipm-prep** | Read the KB and produce a tailored brief for a specific interview: must-drill weak spots + likely questions + reusable stories + opening pitch + mock follow-ups | **The day before an interview** | I'm interviewing at X tomorrow / help me prep / pre-interview sprint |

---

## When to Use

Good requests:

```text
I just finished ByteDance's AIPM second round. Help me run a retro — here's the transcript...
```

```text
I'm interviewing for an AI product role at a unicorn tomorrow. Build me a pre-interview sprint brief.
```

```text
Tailor my resume to this AIPM JD and distill a self-intro pitch.
```

Not a fit:

- Just chatting about AI concepts (what is RAG / Agent / LLM).
- Generic resume polishing unrelated to interview prep (no weak-spot loop needed).
- One-off Q&A with no intent to accumulate retros.

---

## One Prerequisite: the KB Lives in Your Working Directory

This skill group's "memory" is the set of Markdown files under `aipm-coach/` — they hold **your personal, ever-growing** interview data (weak spots, question bank, resume, talking points).

So no matter where you install the three skills, **`aipm-coach/` must sit at the root of the working directory where you do interview prep**, and you must launch Claude Code / Codex from that directory. Switch directories and it can no longer see your accumulated data.

---

## Installation

### Option A: Project-local install (recommended, ships the KB)

Run this inside the project directory you'll use for interview prep (Claude Code):

```powershell
$repo = "$env:USERPROFILE\.claude\skill-repos\Better_AI-PM"
if (Test-Path "$repo\.git") { git -C $repo pull --ff-only }
else { git clone https://github.com/VioletScar-Hui/Better_AI-PM.git $repo }

# 1) Install the three skills into the current project
New-Item -ItemType Directory -Force -Path ".\.claude\skills" | Out-Null
Copy-Item "$repo\skills\*" ".\.claude\skills\" -Recurse -Force

# 2) Initialize the KB (idempotent: if it exists, keep your data, don't overwrite)
if (-not (Test-Path ".\aipm-coach")) {
  Copy-Item "$repo\aipm-coach" ".\aipm-coach" -Recurse
  Write-Host "KB initialized at .\aipm-coach"
} else {
  Write-Host "Found existing .\aipm-coach, kept your data, did not overwrite"
}
```

Codex users: replace `.claude\skills` with your project-level/global Codex skills directory; the KB step is identical.

### Option B: Global skills + per-project KB

Make the three skills available in any project, while keeping the KB isolated per project:

```powershell
$repo = "$env:USERPROFILE\.claude\skill-repos\Better_AI-PM"
if (Test-Path "$repo\.git") { git -C $repo pull --ff-only }
else { git clone https://github.com/VioletScar-Hui/Better_AI-PM.git $repo }

# Install the three skills globally
Copy-Item "$repo\skills\*" "$env:USERPROFILE\.claude\skills\" -Recurse -Force

# In each interview-prep project, still drop a copy of the KB:
# Copy-Item "$repo\aipm-coach" ".\aipm-coach" -Recurse
```

Restart Claude Code or Codex afterward to reload the skill index.

### Option C: Let the AI agent install by URL

If you're on Claude Code or Codex, just tell the agent:

```text
Install this skill: https://github.com/VioletScar-Hui/Better_AI-PM
```

The agent should parse the repo, install the three subdirectories under `skills/` into the right skills directory, and initialize `aipm-coach/` into the current working directory (without overwriting if it already exists).

---

## Verify the Install

```powershell
Test-Path ".\.claude\skills\aipm-retro\SKILL.md"   # or global: $env:USERPROFILE\.claude\skills\...
Test-Path ".\aipm-coach\_rubric.md"
Get-ChildItem ".\.claude\skills" -Filter "aipm-*" | Select-Object Name
```

If the three skill folders exist and `aipm-coach\` has its six files, you're set.

---

## First Run (3 steps)

1. Open `aipm-coach/profile.md` and fill in target role type, target company tier, and focus area — this calibrates every "model answer."
2. Paste your full resume into `aipm-coach/resume-current.md` — the no-fabrication source of truth.
3. After an interview, say "retro this interview" and paste the transcript to trigger `/aipm-retro`. The system starts accumulating. After 1–2 retros, `/aipm-prep` briefs become genuinely targeted.

---

## How It Keeps Quality High (design notes)

Each skill is a well-engineered loop that deliberately guards against the two big failure modes of long-running agents:

- **Machine-checkable completion criteria**: every question has a diagnosis, every weak spot has a concrete improvement action, every artifact is persisted — not "feels good enough."
- **Guards against false completion**: before moving to the next question, it self-checks — did it actually answer the question? is it truthful? is the improvement actionable rather than "practice more"?
- **Guards against fabrication**: model answers only use real experience from your resume / STAR; missing numbers are marked `[fill in: xxx]`, never invented.
- **Crash-safe + idempotent**: each question is persisted immediately; an interruption loses nothing; a repeated question is "merge-update + weak-spot count," never a duplicate entry.
- **Sharper over time**: `weak-spots.md` accumulates and counts the issues each interview exposes; `/aipm-prep` always drills your most frequent misses first.
- **Honest, not flattering**: it names the real problems, but also affirms what you did well so you know what to keep.

---

## The 10-Dimension AIPM Rubric (`_rubric.md`)

The three skills share one measuring stick, which you can edit to recalibrate per company:

| Category | Dimensions |
|---|---|
| Generic PM (5) | Structure · Quantified impact · User/scenario insight · Decisions & trade-offs · Communication |
| AI-specific (5) | Model capability & limits · AI evaluation system · Data flywheel & iteration · AI risk & boundaries · AI business judgment |

The five AI-specific dimensions are what separate an AIPM from a generic PM — a strong answer must hit at least one of them.

---

## Generator Meta-Prompt (`aipm-coach-builder.prompt.md`)

The repo root ships a **generator meta-prompt**: a reusable blueprint for this entire skill group. Hand the whole file to a build agent and it can regenerate / migrate / upgrade the system in any project. It is written to be idempotent and non-destructive — it **will not overwrite your accumulated interview data** (`weak-spots.md`, `question-bank.md`, `sessions/`, etc.).

---

## Repository Structure

```text
Better_AI-PM/
  README.md                      # Chinese default homepage
  README.en.md                   # English README
  CHANGELOG.md                   # version history
  LICENSE                        # MIT
  aipm-coach-builder.prompt.md   # generator meta-prompt (can rebuild the whole system)
  skills/
    aipm-retro/SKILL.md          # interview retro (the core loop)
    aipm-resume/SKILL.md         # resume rewrite & talking points
    aipm-prep/SKILL.md           # pre-interview sprint brief
  aipm-coach/                    # KB templates (starting point for your data)
    _rubric.md                   # 10-dimension AIPM rubric (the measuring stick)
    profile.md                   # job-search profile
    resume-current.md            # raw resume
    star-stories.md              # reusable STAR stories
    weak-spots.md                # weak-spot ledger (core of system progress)
    question-bank.md             # question bank + model answers
    # sessions/                  # per-interview retro archive (auto-created on first retro)
```

---

## Updating

```powershell
$repo = "$env:USERPROFILE\.claude\skill-repos\Better_AI-PM"
if (-not (Test-Path "$repo\.git")) { Write-Error "Not installed; run the install command first"; exit 1 }
git -C $repo pull --ff-only
Copy-Item "$repo\skills\*" ".\.claude\skills\" -Recurse -Force   # global: $env:USERPROFILE\.claude\skills\
# Note: this only updates skill logic; your aipm-coach\ data is left untouched
```

Restart Claude Code or Codex afterward.

---

## FAQ

### The skill didn't trigger

Make sure your request carries clear intent ("retro / pre-interview sprint / fix resume"), or use the slash commands `/aipm-retro`, `/aipm-prep`, `/aipm-resume` directly. Also confirm you launched from the working directory that contains `aipm-coach/`.

### Model answers are full of `[fill in]`

That means `resume-current.md` isn't filled in yet, or an experience lacks real numbers. Paste your resume and fill the placeholders — the system **deliberately won't fabricate** your experience.

### `/aipm-prep` says "go run a few retros first"

Expected: with an empty KB a brief has no targeting. Run `/aipm-retro` on 1–2 past interviews to accumulate weak spots and questions, then come back.

### Will an update overwrite my accumulated data?

No. Updates only overwrite the logic under `skills/`; `aipm-coach/` is your data, and the install/update scripts preserve it idempotently.

---

## License

This repository is released under the MIT License. See [`LICENSE`](LICENSE).
