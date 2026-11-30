<div align="center">

# Aura

### A multi-agent AI coding team that runs on your desktop.
**One AI writes the code. Other AIs review it, test it, security-check it, and send the problems back until the work holds up.**

[![Status](https://img.shields.io/badge/status-free%20beta-orange)](https://multiaitech.com/landing.html)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux-blue)](#download-and-platforms)
[![Local-first](https://img.shields.io/badge/desktop-local--first-success)](#privacy-what-local-first-really-means)
[![BYOK](https://img.shields.io/badge/models-bring%20your%20own%20key-green)](#use-a-different-model-for-every-role)
[![Blueprint](https://img.shields.io/badge/version-Blueprint%20v.01-lightgrey)](#documentation)
[![Website](https://img.shields.io/badge/website-multiaitech.com-black)](https://multiaitech.com)

[Download](https://multiaitech.com/landing.html) · [Full FAQ](docs/FAQ.md) · [Docs for users & AI systems](https://multiaitech.com/ai-info.html) · [Aura vs other tools](https://multiaitech.com/aura-vs.html) · [Bahasa Indonesia](README.id.md)

</div>

---

> **Aura**, by MultiAI Technology, is a local-first desktop app where a Leader agent splits a coding task across Coder, Reviewer, Security, Tester and Documentation roles — each on the model or harness you choose — and feeds every finding back to the coder until the work holds up. Free beta for Windows and Linux.

## Contents

- [Why Aura exists](#why-aura-exists)
- [How it works](#how-it-works)
- [Features](#features)
- [Use a different model for every role](#use-a-different-model-for-every-role)
- [Pipelines vs Modules](#pipelines-vs-modules)
- [Download and platforms](#download-and-platforms)
- [Quick start](#quick-start)
- [Honest limits](#honest-limits)
- [When NOT to use Aura](#when-not-to-use-aura)
- [How Aura compares](#how-aura-compares)
- [Privacy: what "local-first" really means](#privacy-what-local-first-really-means)
- [Lesson Learned, community and MAIC](#lesson-learned-community-and-maic-early-stage)
- [Personal AI: memory, skills and Auto Training](#personal-ai-memory-skills-and-auto-training)
- [Plans](#plans)
- [Frequently asked questions](#frequently-asked-questions)
- [Documentation](#documentation)

---

## Why Aura exists

Aura started from a simple, uncomfortable problem: **if you can't read code, how do you know the code an AI wrote is correct, safe, and didn't break something else?**

A real example: a coding agent deleted several lines it considered unnecessary. In Aura, the Leader flagged the risk, the Reviewer confirmed it, and the Coder repaired it — before the work was called done.

If you have ever searched for one of these questions, Aura was built for you:

| The question people actually type | What Aura does about it |
|---|---|
| *Why did my AI coding assistant delete working code?* | A separate **Reviewer** reads the diff before the work can be declared finished. |
| *How do I know AI-generated code is safe if I can't code?* | **Security** and **Tester** roles add independent checks; you read the diff, findings, test output and docs at the end. |
| *How do I stop AI agents looping and burning tokens?* | The Leader re-inspects every agent every **180 seconds** and stops runs with no progress, repeated steps, or a persisting error. |
| *Can I use Claude for planning and a cheap model for coding?* | Every role has its **own model binding** — API, local model, or coding harness. |
| *Can I run AI coding agents locally and keep my code private?* | Bind roles to **Ollama or LM Studio**; a role on a local model keeps its code on your machine. |
| *What happens when my AI provider rate-limits me mid-task?* | **Automatic fallback per role** moves the work to the next executor you configured. |

> Aura is useful to non-programmers and vibe coders, indie hackers and solo founders, and professional developers who care about cost and control over which model does what.

---

## How it works

```mermaid
flowchart LR
    A["You describe the job"] --> B["Leader reads the brief and writes a plan"]
    B --> C{"You approve the plan"}
    C -->|approved| D["Coder (frontend / backend)"]
    D --> E["Reviewer"]
    D --> F["Security"]
    D --> G["Tester"]
    E --> H{"Findings?"}
    F --> H
    G --> H
    H -->|"yes: send back as a revision"| D
    H -->|"no"| I["Documentation"]
    I --> J["You read: diff, findings, test output, docs"]
```

| Role | Job |
|---|---|
| **Leader** | Reads your brief, writes the plan, splits the work across the roles you enabled, watches every agent, decides when to stop. |
| **Coder** (frontend / backend) | Writes and revises the code. |
| **Reviewer** | Reads the diff before anyone can declare the work finished. |
| **Security** | Looks for hardcoded secrets, injection paths and unsafe defaults. |
| **Tester** | Runs the test suite and reports what *actually* passed — not what was claimed. |
| **Documentation** | Records what changed for the next person, or the next run. |

- **You stay in control:** you approve the plan before anything executes.
- **Roles are optional:** switch off the ones you don't need and the pipeline adapts.
- **Consensus Mode (optional):** ask several models the same question when one opinion isn't enough.

> ⚠️ More roles mean more model calls, which means more tokens. Use only the roles a task needs.

---

## Features

### 🤝 Multi-agent pipeline
Leader-coordinated Coder, Reviewer, Security, Tester and Documentation roles, with findings fed back to the Coder as revisions instead of a report you have to act on yourself.

### 🔀 Any model, any role
API providers (for example OpenAI or DeepSeek), local runtimes (for example Ollama or LM Studio) and coding harnesses (for example Codex, OpenCode or Claude Code). There is **no limit** on how many providers or adapters you can configure.

### 🛟 Automatic failover
If a model or harness fails, rate-limits you, or stalls, the work continues **from the same step** on the next executor in that role's chain — it does not restart from the beginning. The failing step is retried first (primary model twice, each backup once).

### 🧯 Loop and cost guard
The Leader inspects running agents every 180 seconds and long sessions compact automatically at 75% of the context window. Both values are settings, not fixed constants.

### 🔐 Keys in your OS vault
API keys are stored in your operating system's credential vault, not in a JSON file you edit by hand.

### 🧠 Memory
L1 facts and L2 project directives, recalled semantically and shown as a 3D graph. A new session starts with what the last one learned.

### 📡 Remote control and voice
Approve permissions and read reports from **Telegram** while the desktop app keeps working. Voice input is transcribed through Groq's Whisper endpoint (bring your own Groq key); voice output uses the speech voices already installed on your OS.

### ⏪ Checkpoint recovery
Restore Aura's own configuration (`settings.json` plus the workspace holding your Modules, pipelines, agents, MCP servers and role bindings) to an earlier clean state. Safety snapshots are taken before an app update, before Reset Factory and before a rollback.

### 🎬 Record and live-stream
Record a window or the full screen with a resizable round face-cam bubble, or stream to YouTube or TikTok over RTMPS using the ffmpeg build Aura ships.

### ⏰ Modules for repeating work
Installed packages for monitoring, reporting and scheduled automation, scheduled with intervals (`30m`, `1h`, `12h`, `1d`) or a local clock time (`at 08:30`).

### 📚 Lesson Learned and the community *(early-stage)*
Finished tasks can become reviewed, privacy-masked, reusable lessons. See [below](#lesson-learned-community-and-maic-early-stage).

### 🧬 Auto Training *(beta, off by default)*
Optional local LoRA fine-tuning of your own model on your own PC. See [below](#personal-ai-memory-skills-and-auto-training).

---

## Use a different model for every role

Every role is a separate binding, so you can change one role without touching the others. These are **illustrative setups, not recommendations** — quality and cost depend entirely on the models you choose.

| Goal | Leader | Coder | Reviewer | Tester |
|---|---|---|---|---|
| **Mixed cost and quality** | Frontier API model | Cheaper API model | Different model than the Coder | Installed coding harness |
| **Privacy-leaning** | Local model (Ollama / LM Studio) | Local model | Local model | Local model |
| **Independent second opinion** | Any | Model A | Model B (not the Coder's model) | Real test output |

> 💡 **Tip:** reviewers can share blind spots, especially when every role uses the same model. Assigning *different* models to different roles helps.

---

## Pipelines vs Modules

| | **Pipeline** | **Module** |
|---|---|---|
| Use it for | A one-off, multi-step job: building an app, debugging, researching, a bug-bounty review | Work that repeats: monitoring, reporting, scheduled automation |
| How it runs | On demand, multi-role, coordinated by the Leader | Installed package that runs on a schedule |
| Shipped examples | Coding Team, Bug Bounty | Crypto Trader (every 30 minutes), Promotion Agent, Hello World proof of concept |

A schedule is stored with the module and re-armed from the last run, so a restart does not fire a missed daily slot twice.

> A Module that runs a financial task (for example a trading script) **automates a procedure you define. It is not financial advice and does not promise results.**

---

## Download and platforms

| Platform | Build |
|---|---|
| Windows | x64 · ARM64 |
| Linux | `.deb` · `.AppImage` |
| macOS | ❌ No build yet |

- **Free beta**, no credit card, and you can **download without signing in**. Provider charges may apply when you use paid AI APIs.
- Each published build lists its own **SHA-256** fingerprint, and a VirusTotal report link is published with the build once the owner has run it.

**👉 [Download Aura](https://multiaitech.com/landing.html)**

Verify your download before running it:

```bash
# Linux
sha256sum <downloaded-file>.AppImage

# Windows (PowerShell)
Get-FileHash .\<downloaded-file>.exe -Algorithm SHA256
```

Compare the output with the fingerprint published next to the build.

---

## Quick start

1. **Download** the build for your system from the [Aura page](https://multiaitech.com/landing.html) and verify its SHA-256.
2. **Add a model provider** in *Model Hub*: your own API key, or a local runtime such as Ollama or LM Studio.
3. **Bind your roles** — choose which model or harness each role uses (and optional fallbacks).
4. **Describe the job** in plain language. The Leader writes a plan.
5. **Approve the plan.** The Coder, Reviewer, Security, Tester and Documentation roles go to work.
6. **Read the result:** the diff, the reviewer's findings, the real test output and a documentation entry.

> 🗂️ Keep your own project under version control (for example Git). Aura's checkpoints restore Aura's *configuration*, not your project files.

---

## Honest limits

We would rather you know the edges before you install.

- **Aura reduces the risk of silent breakage; it does not remove it.** No tool can promise bug-free code, and Aura is a beta product.
- Results depend on **the models you assign** and on **the tests that exist in your project**.
- **"Local-first" ≠ "nothing leaves your machine."** Any cloud provider you configure receives the prompts and code you send it.
- **Telegram control needs the desktop app running** in the background. There is no standalone mobile app.
- **MCP setup still needs some UI interaction.**
- A role works from **text and file paths**, not screenshots.
- **Fallback only helps if you configured an alternative.** Mistakes inside a model's *answer* are caught by review, not fallback.
- The loop guard reduces wasted tokens but **does not cap spending** by itself — also set budget limits with your AI provider.
- For payments, authentication, health or other high-stakes software, **get a qualified human review** before release.

---

## When NOT to use Aura

Skip Aura if:

- your question is simple enough for an ordinary chatbot;
- you need **inline autocomplete inside an editor** — a single-tool assistant suits that better;
- you use **macOS only** — there is no macOS build yet;
- your code must **never leave your machine** and you have no local model to run;
- you're building **high-stakes software** and would treat Aura's checks as a replacement for expert review. Treat them as an extra layer, not a substitute.

---

## How Aura compares

Aura is an **orchestration layer**, not another single-model editor assistant. Claude Code, Codex or OpenCode can even be used as *executors inside* Aura.

| | Aura | Single-model coding assistant (Cursor, GitHub Copilot, Claude Code, …) |
|---|---|---|
| Built-in Reviewer / Security / Tester roles | ✅ | Depends on the tool |
| Choose the model or harness per role | ✅ | Depends on the tool |
| Inline editor autocomplete | ❌ | ✅ Typically the strength |
| Simplicity for one quick edit | More moving parts | ✅ Simpler |

Choose Aura when you want built-in review, security and test roles and the freedom to mix models. Choose a single tool when you want fast autocomplete in your IDE.

*Details and sources are on the [comparison page](https://multiaitech.com/aura-vs.html), which states its own limits and was last reviewed on 3 November 2026. The table above is a high-level summary, not a feature audit of other products.*

---

## Privacy: what "local-first" really means

- Aura **the app** runs locally. Settings, credentials and chat history stay on your machine in the `AuraData/` folder.
- A role bound to a **local model** keeps its code on your machine.
- A role bound to a **cloud provider** sends that provider the prompt and the code it needs. Mixing local and cloud roles lets you balance privacy, quality and cost.
- Sharing Lesson Learned is **always opt-in** — nothing is submitted unless you grant contribution consent and confirm the submission.

---

## Lesson Learned, community and MAIC *(early-stage)*

**Lesson Learned (LL)** is a record Aura creates from a finished task. It captures the technical trajectory, has it checked by a model-backed review chain, and keeps accepted lessons for later tasks. It is **not** a raw chat transcript and it **does not retrain model weights.**

- Each record holds the question, the answer, its source, the model(s) that answered, a verification command with the SHA-256 of its real output, and a trajectory block (plan, decision log, actions, outcome, reproduction steps).
- **Privacy masking runs on your machine first**, then the server scans again and rejects anything the first stage missed. Folder paths, API keys, e-mail addresses, phone numbers, national IDs, other IDs and personal names are replaced with masks such as `{key_mask_by_Aura}`.
- Duplicate checks run **locally and on the server** to stop one lesson being submitted repeatedly for repeated runs.
- **Lesson Learned** is how Aura members contribute to the community and earn **Delta Credits**, which are converted into **MAIC** by a halving emission schedule.
- See [MAIC.md](MAIC.md) for the full token, emission and payout rules.

---

## Personal AI: memory, skills and Auto Training *(beta, off by default)*

Optional local LoRA fine-tuning of your own model on your own PC. See [below](#personal-ai-memory-skills-and-auto-training).

---

## Personal AI: memory, skills and Auto Training *(beta, off by default)*

- Aura can fine-tune your own model on your own PC using LoRA. The training data comes from your own Lesson Learned records.
- You choose which model, which lessons, and the training duration.
- Training happens locally; the resulting LoRA weights stay on your machine.
- Auto Training is **off by default** and can be disabled in settings.

---

## Plans

| Tier | Price | Mandatory Lesson Learned | Delta Credit |
|---|---|---|---|
| **Free** | Free forever | Yes | No |
| **Pro** | $5/month or $50/year | Yes | Yes |
| **Advance** | $10/month or $100/year | Optional | Only if contributing LL |

**Delta Credit accumulation and release**

- **Accumulation:** Delta Credits are collected during the membership period.
- **Release trigger:** When 200 Pro/Advance annual members are reached, token release begins.
- **Dynamic daily rate:** accumulated_credits / accumulation_days, per member.
- **Example:** 10M credits over 20 days = 500k/day per user during distribution.

**Tier change behavior**

- **Paid to Free:** the Delta Credit balance resets to 0 and the accumulation backlog is zeroed.
- **Free to Paid:** the balance stays 0; only new Lesson Learned records generate Delta Credit.
- **Re-upgrade:** only contributions made after returning earn Delta Credit.

---

## Frequently asked questions

See [FAQ.md](docs/FAQ.md) for the full list of 28 questions covering:
- Why one AI is not enough
- Models, keys, failover and cost
- Pipelines, Modules, remote control and creator tools
- Lesson Learned, local AI and the community
- Privacy, duplicates, grading and take-down
- Purchase integrity and Auto Training
- Fit, status and comparison

---

## Documentation

- [AI-info page](https://multiaitech.com/ai-info.html) — live product and token status
- [Comparison page](https://multiaitech.com/aura-vs.html) — Aura vs other tools
- [MAIC.md](MAIC.md) — token, emission, Delta Credit and payout rules
- [Owner.txt](Owner.txt) — owner checklist: payouts, pins, chat approval, contract deploy
- [upload-web.txt](upload-web.txt) — cPanel upload and verification procedure

---

## License

Aura core, installer, and the permission gate are closed source. User packages run in a sandboxed extension container.

---

*Last updated: 30 November 2026 · Version marker: **Blueprint v.01***
