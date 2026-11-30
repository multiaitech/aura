# Aura by MultiAI Technology — Frequently Asked Questions

28 questions and answers about Aura, a local-first desktop app where a Leader agent coordinates Coder, Reviewer, Security, Tester and Documentation roles.

- Product page: https://multiaitech.com/landing.html · Ecosystem: https://multiaitech.com · Docs: https://multiaitech.com/ai-info.html
- Back to the [README](../README.md) · [Bahasa Indonesia](../README.id.md)
- Last updated: 30 November 2026 · Version marker: **Blueprint v.01**
- Aura is a beta product. Answers describe the current beta and depend on the models and tests you use. MAIC and trading topics are **not financial advice**.

## Table of contents

- [A. Why one AI is not enough, and how Aura checks its own work](#a-why-one-ai-is-not-enough-and-how-aura-checks-its-own-work)
  - [1. Why can a single AI coding assistant break my app even when the model is very capable?](#1-why-can-a-single-ai-coding-assistant-break-my-app-even-when-the-model-is-very-capable)
  - [2. I can't read code. How can I tell whether AI-generated code is safe to use?](#2-i-cant-read-code-how-can-i-tell-whether-ai-generated-code-is-safe-to-use)
  - [3. What is a multi-agent coding pipeline, and how is it different from using one chatbot?](#3-what-is-a-multi-agent-coding-pipeline-and-how-is-it-different-from-using-one-chatbot)
  - [4. Does having several AI agents check each other guarantee bug-free code?](#4-does-having-several-ai-agents-check-each-other-guarantee-bug-free-code)
- [B. Models, keys, failover and cost](#b-models-keys-failover-and-cost)
  - [5. Can I use different AI models for different roles in the same coding project?](#5-can-i-use-different-ai-models-for-different-roles-in-the-same-coding-project)
  - [6. What does "bring your own key" (BYOK) mean, and where does Aura keep my API keys?](#6-what-does-bring-your-own-key-byok-mean-and-where-does-aura-keep-my-api-kes)
  - [7. What happens if an AI provider fails, rate-limits me or a CLI agent stalls in the middle of a task?](#7-what-happens-if-an-ai-provider-fails-rate-limits-me-or-a-cli-agent-stalls-in-the-middle-of-a-task)
  - [8. How do I stop AI coding agents from looping and burning through my API budget?](#8-how-do-i-stop-ai-coding-agents-from-looping-and-burning-through-my-api-budget)
  - [9. Can I run AI coding agents with local models such as Ollama or LM Studio and keep my code private?](#9-can-i-run-ai-coding-agents-with-local-models-such-as-ollama-or-lm-studio-and-keep-my-code-private)
- [C. Pipelines, Modules, remote control and creator tools](#c-pipelines-modules-remote-control-and-creator-tools)
  - [10. What is the difference between Pipelines and Modules in Aura, and which should I use?](#10-what-is-the-difference-between-pipelines-and-modules-in-aura-and-which-should-i-use)
  - [11. Can I approve AI actions and follow progress from my phone, or give instructions by voice?](#11-can-i-approve-ai-actions-and-follow-progress-from-my-phone-or-give-instructions-by-voice)
  - [12. What if my own additions or settings stop Aura from loading? Is there a way back?](#12-what-if-my-own-additions-or-settings-stop-aura-from-loading-is-there-a-way-back)
  - [13. Can I record my screen and live-stream from the same app I build with?](#13-can-i-record-my-screen-and-live-stream-from-the-same-app-i-build-with)
- [D. Lesson Learned, local AI and the community](#d-lesson-learned-local-ai-and-the-community)
  - [14. What is a "Lesson Learned" in Aura?](#14-what-is-a-lesson-learned-in-aura)
  - [15. Can I make my own local AI work the way I do, using Lesson Learned?](#15-can-i-make-my-own-local-ai-work-the-way-i-do-using-lesson-learned)
  - [16. What is the MultiAI community and the Lesson Exchange?](#16-what-is-the-multiai-community-and-the-lesson-exchange)
  - [17. Do I have to contribute Lesson Learned records on the Free, Pro and Advance plans?](#17-do-i-have-to-contribute-lesson-learned-records-on-the-free-pro-and-advance-plans)
  - [18. What are Delta Credits and how is a MAIC reward calculated?](#18-what-are-delta-credits-and-how-is-a-maic-reward-calculated)
  - [19. Can I buy or trade MAIC today?](#19-can-i-buy-or-trade-maic-today)
- [E. Privacy, duplicates, grading and take-down](#e-privacy-duplicates-grading-and-take-down)
  - [20. How does Aura protect my private data before a Lesson Learned is shared?](#20-how-does-aura-protect-my-private-data-before-a-lesson-learned-is-shared)
  - [21. How does Aura stop the same Lesson Learned from being submitted again and again?](#21-how-does-aura-stop-the-same-lesson-learned-from-being-submitted-again-and-again)
  - [22. How are Lesson Learned records graded, and why use multiple AIs instead of human reviewers?](#22-how-are-lesson-learned-records-graded-and-why-use-multiple-ais-instead-of-human-reviewers)
  - [23. Can I withdraw a Lesson Learned I contributed?](#23-can-i-withdraw-a-lesson-learned-i-contributed)
- [F. Purchase integrity and Auto Training](#f-purchase-integrity-and-auto-training)
  - [24. How does the system prevent forged purchase records if the server is hacked?](#24-how-does-the-system-prevent-forged-purchase-records-if-the-server-is-hacked)
  - [25. How does Aura's Auto Training avoid slowing down or crashing my PC?](#25-how-does-auras-auto-training-avoid-slowing-down-or-crashing-my-pc)
- [G. Fit, status and comparison](#g-fit-status-and-comparison)
  - [26. Is Aura free, which operating systems does it support, and how mature is it?](#26-is-aura-free-which-operating-systems-does-it-support-and-how-mature-is-it)
  - [27. How is Aura different from Cursor, GitHub Copilot, Claude Code and other AI coding tools?](#27-how-is-aura-different-from-cursor-github-copilot-claude-code-and-other-ai-coding-tools)
  - [28. When should I NOT use Aura?](#28-when-should-i-not-use-aura)

---

## A. Why one AI is not enough, and how Aura checks its own work

### 1. Why can a single AI coding assistant break my app even when the model is very capable?

A single AI coding assistant focuses on finishing the task in front of it and may not account for every side effect elsewhere in the project. It can delete lines it judges unnecessary, introduce silent errors, or leave dead code, and nothing independent checks the result. Aura by MultiAI Technology adds separate Reviewer, Security and Tester roles that inspect a change before the work is called done.

- The Reviewer reads the diff before anyone may declare the work finished.
- The Tester runs the test suite and reports what actually passed, not what was claimed.
- Findings go back to the Coder as a revision instead of into a report you must act on yourself.

**Limits:** this lowers the risk of silent breakage; it does not remove it. Results depend on the models you assign and on the tests that exist in your project.

More: https://multiaitech.com/landing.html

### 2. I can't read code. How can I tell whether AI-generated code is safe to use?

If you cannot read code, you cannot audit AI output yourself, so the practical approach is layered, independent checks: a second model reviewing the change, a security pass, and tests that really run. Aura by MultiAI Technology automates those layers and gives you the diff, the reviewer's findings, the test output and a documentation entry to read at the end. You approve the plan; Aura coordinates the checking.

- The Security role looks for hardcoded secrets, injection paths and unsafe defaults.
- The Documentation role records what changed for the next person or the next run.
- You describe the job and approve the plan; you do not need to be a programmer.

**Limits:** for payments, authentication, health or other high-stakes software, get a qualified human review before release.

More: https://multiaitech.com/landing.html

### 3. What is a multi-agent coding pipeline, and how is it different from using one chatbot?

A multi-agent coding pipeline gives different AI roles different jobs (planning, writing, reviewing, testing, documenting) instead of asking one conversation to do everything. In Aura by MultiAI Technology, a Leader reads your brief, writes the plan, splits the work across the roles you enabled, and decides when to stop.

- Roles: Leader, Coder (frontend/backend), Reviewer, Security, Tester, Documentation.
- Consensus is an optional extra: it asks several models the same question when one opinion is not enough.
- Roles you do not need can be switched off and the pipeline adapts.

**Limits:** more roles mean more model calls, so more tokens. Use only the roles a task needs.

More: https://multiaitech.com/landing.html

### 4. Does having several AI agents check each other guarantee bug-free code?

No. Multi-agent review reduces certain risks, but no tool can guarantee bug-free code. Aura by MultiAI Technology is a beta product, and its checks are only as good as the models, tests and instructions behind them.

- Reviewers can share blind spots, especially when every role uses the same model. Assigning different models to different roles helps.
- Real test output is more trustworthy than a model's claim that something works.
- Keep version control and a human review for critical changes.

**Limits:** Aura gives a more structured check than trusting a single AI; it is not a certification.

More: https://multiaitech.com/landing.html#limits

## B. Models, keys, failover and cost

### 5. Can I use different AI models for different roles in the same coding project?

Yes. In Aura by MultiAI Technology every role is a separate binding, so you can put the Leader on a frontier API model, the Reviewer on a local model and the Tester on an installed coding harness, and change one role without touching the others.

- API models: any API provider you configure, for example OpenAI or DeepSeek.
- Local runtimes: any local runtime you configure, for example Ollama or LM Studio.
- Coding harnesses: any installed harness, for example Codex, OpenCode or Claude Code. There is no limit on how many providers or adapters you can add.

**Limits:** you supply the keys or runtimes; quality and cost depend on your choices.

More: https://multiaitech.com/landing.html

### 6. What does "bring your own key" (BYOK) mean, and where does Aura keep my API keys?

BYOK means you use your own API keys and pay each AI provider directly instead of paying a middleman for model access. Aura by MultiAI Technology stores those keys in your operating system's credential vault rather than in a JSON file you edit by hand, and reads them from there.

- No credit card is needed for the Aura beta; provider charges may apply.
- You choose which provider each role uses.

**Limits:** any cloud provider you configure receives the prompts and code you send it.

More: https://multiaitech.com/landing.html

### 7. What happens if an AI provider fails, rate-limits me or a CLI agent stalls in the middle of a task?

Aura by MultiAI Technology supports automatic fallback per role, so when a model or harness fails or stalls, the work moves to the next executor you configured instead of the whole run stopping. The failing step is retried once more on the same executor first — the primary model twice, each backup once — and then the run continues from that same step on the next executor in the role's chain; it does not restart the task from the beginning. The app's run log shows this: a harness that produced no output was flagged and the task reassigned, and an unavailable free-tier model was skipped as the chain moved on.

- Each role can have its own fallback chain.
- The Leader reports who is doing what and when a role changes executor.

**Limits:** fallback only helps if you configured an alternative; failures inside a model's answer (not the provider) are handled by review, not fallback.

More: https://multiaitech.com/landing.html

### 8. How do I stop AI coding agents from looping and burning through my API budget?

Aura by MultiAI Technology has its Leader re-inspect every running agent every 180 seconds by reading the activity ledger, and stop a run that shows silence, a repeated step or a persisting error. Long sessions also compact automatically at 75% of the context window to keep prompts from growing without limit.

- The decision to continue or stop is based on evidence in the ledger, not a guess.
- Both numbers are settings, not fixed constants: the interval is an environment setting (180 seconds by default) and compaction triggers at a configurable fraction of the context window (0.75 of a 120k window by default).

**Limits:** this reduces wasted tokens but does not cap spending by itself; also set budget limits with your AI provider.

More: https://multiaitech.com/landing.html

### 9. Can I run AI coding agents with local models such as Ollama or LM Studio and keep my code private?

Yes, partly. Aura by MultiAI Technology is a local-first desktop app and can bind roles to local runtimes such as Ollama and LM Studio; a role on a local model keeps your code on your machine. According to the project README, settings, credentials and chat history stay on your machine in the `AuraData/` folder.

- Mix local and cloud roles to balance privacy, quality and cost.

**Limits:** "local" describes where the app runs, not where every model runs. Any cloud provider you configure receives the prompt and the code you send it.

More: https://multiaitech.com/landing.html#limits

## C. Pipelines, Modules, remote control and creator tools

### 10. What is the difference between Pipelines and Modules in Aura, and which should I use?

Use a Pipeline for a one-off, multi-step job such as building an app, debugging, researching or a bug-bounty review, and use a Module for work that repeats, such as monitoring, reporting or scheduled automation. Aura by MultiAI Technology offers both so that routine and non-routine work can use the same models and roles.

- Pipelines: on-demand, multi-role, with the Leader coordinating.
- Modules are installed packages rather than built-ins: the shipped examples are Crypto Trader (every 30 minutes), Promotion Agent and a Hello World proof of concept.
- A schedule is written as an interval (`30m`, `1h`, `12h`, `1d`) or a local clock time (`at 08:30`), stored with the module, and re-armed from the last run, so a restart does not fire a missed daily slot twice.

**Limits:** a Module that runs a financial task (for example a trading script) automates a procedure you define; it is not financial advice and does not promise results.

More: https://multiaitech.com/landing.html

### 11. Can I approve AI actions and follow progress from my phone, or give instructions by voice?

Yes for Telegram: you can approve permissions and read the report from Telegram while the Aura desktop app keeps working in the background. Voice also works today in the app: input is transcribed by Groq's Whisper endpoint (`whisper-large-v3-turbo`) with the language detected automatically, and output is spoken through the speech voices your operating system already has installed.

- Voice input needs a Groq API key; voice output needs no extra key.

**Limits:** Telegram control needs the desktop app running; there is no standalone mobile app. Voice accuracy depends on the Whisper model and your microphone.

More: https://multiaitech.com/landing.html

### 12. What if my own additions or settings stop Aura from loading? Is there a way back?

Yes. Aura takes a safety snapshot of its configuration (`settings.json` plus the workspace holding your Modules, pipelines, agents, MCP servers and role bindings) before an app update, before Reset Factory and before a rollback. You can restore to any earlier snapshot from the app's Checkpoints view.

- Snapshots are local; they do not touch your project files.
- Keep your own project under version control (for example Git).

More: https://multiaitech.com/landing.html

### 13. Can I record my screen and live-stream from the same app I build with?

Yes. Aura can record a window or the full screen with a resizable round face-cam bubble, and it can stream to YouTube or TikTok over RTMPS using the ffmpeg build Aura ships.

**Limits:** streaming quality depends on your upload bandwidth and the ffmpeg build.

More: https://multiaitech.com/landing.html

## D. Lesson Learned, local AI and the community

### 14. What is a "Lesson Learned" in Aura?

A Lesson Learned (LL) is a record Aura creates from a finished task. It captures the technical trajectory, has it checked by a model-backed review chain, and keeps accepted lessons for later tasks. It is **not** a raw chat transcript and it **does not retrain model weights.**

- Each record holds the question, the answer, its source, the model(s) that answered, a verification command with the SHA-256 of its real output, and a trajectory block (plan, decision log, actions, outcome, reproduction steps).
- Privacy masking runs on your machine first, then the server scans again and rejects anything the first stage missed. Folder paths, API keys, e-mail addresses, phone numbers, national IDs, other IDs and personal names are replaced with masks such as `{key_mask_by_Aura}`.
- Duplicate checks run locally and on the server to stop one lesson being submitted repeatedly for repeated runs.

More: https://multiaitech.com/landing.html

### 15. Can I make my own local AI work the way I do, using Lesson Learned?

Yes. Aura can fine-tune your own model on your own PC using LoRA. The training data comes from your own Lesson Learned records. You choose which model, which lessons, and the training duration. Training happens locally; the resulting LoRA weights stay on your machine. Auto Training is **off by default** and can be disabled in settings.

More: https://multiaitech.com/landing.html

### 16. What is the MultiAI community and the Lesson Exchange?

The MultiAI community is the group of Aura users who contribute Lesson Learned records. Accepted lessons enter the Lesson Exchange where other members can reuse them. Contribution is always opt-in — nothing is submitted unless you grant contribution consent and confirm the submission.

More: https://multiaitech.com/landing.html

### 17. Do I have to contribute Lesson Learned records on the Free, Pro and Advance plans?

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

More: https://multiaitech.com/landing.html

### 18. What are Delta Credits and how is a MAIC reward calculated?

Delta Credits are the accumulation metric for accepted Lesson Learned records. When the DEX opens (after 200 Pro/Advance annual members and owner switch), the daily MAIC reward per member is:

```
daily_reward = (total_daily_emission) × (member_delta_credit / sum_all_eligible_delta_credit)
```

Emission halves every year. MAIC is an ERC20-style token on BNB Smart Chain with 30,000,000 fixed supply, 2% transfer tax, no mint, no renounce. The contract is deployed at `0xA1C9a356B569A28Bb9EB2B86b45C20B04e760581` and verified on BscScan.

**Limits:** MAIC is not tradeable yet; PancakeSwap pair not created. This is not financial advice.

More: https://multiaitech.com/ai-info.html

### 19. Can I buy or trade MAIC today?

Not yet, according to the MultiAI Technology site. The official MAIC contract is deployed on BNB Smart Chain with a fixed supply of 30,000,000 and verified source code, but the PancakeSwap pool is not open or funded, and an announcement will be made when it is ready. The earlier v1 contract is retired and must not be bought.

- The DEX opens after 200 Pro/Advance subscribers on yearly plans (admin grants and monthly plans are not counted) and the owner switch is on.

More: https://multiaitech.com/ai-info.html

## E. Privacy, duplicates, grading and take-down

### 20. How does Aura protect my private data before a Lesson Learned is shared?

Protection happens in two stages. On your machine, a local masker replaces folder paths, API keys, e-mail addresses, phone numbers, national IDs, other IDs and personal names with masks such as `{key_mask_by_Aura}`. On the server, a second scan rejects any record the first stage missed. Only records that pass both stages enter the Lesson Exchange.

**Limits:** no automated masker is perfect; review the masked record before confirming submission.

More: https://multiaitech.com/landing.html

### 21. How does Aura stop the same Lesson Learned from being submitted again and again?

Duplicate checks run locally and on the server. A record is identified by its question hash, answer hash and source path; if the same combination is seen again, the submission is rejected. The server also tracks submission history per member.

More: https://multiaitech.com/landing.html

### 22. How are Lesson Learned records graded, and why use multiple AIs instead of human reviewers?

Records are graded by a multi-AI review chain (not a single model). The grade bands are: Gold ≥ 95%, Silver ≥ 85%, Bronze < 85%. Multiple AIs are used because a single model can share blind spots across roles; different models reduce correlated errors. Human reviewers are slower and more expensive at scale.

**Limits:** grading is a proxy for quality, not a guarantee.

More: https://multiaitech.com/landing.html

### 23. Can I withdraw a Lesson Learned I contributed?

Yes. Withdrawal carries a fee. The fee equals the catalogue unit price of the record itself (base $0.02 + grade factors + domain multiplier). The minimum top-up is $10. Withdrawal is free before the 00:00 WIB cutoff; within the free window the record is removed and the fee is not charged.

More: https://multiaitech.com/landing.html

## F. Purchase integrity and Auto Training

### 24. How does the system prevent forged purchase records if the server is hacked?

Purchases are verified on-chain. A Lesson Learned purchase requires a valid MAIC payment transaction (payable_maic_atomic) that the server checks against the BNB Smart Chain contract. The server never trusts its own ledger alone; it verifies the chain.

More: https://multiaitech.com/landing.html

### 25. How does Aura's Auto Training avoid slowing down or crashing my PC?

Auto Training runs only when the computer is idle. The default thresholds are: idle ≥ 5 minutes, RAM ≤ 90%, VRAM ≤ 15% or ≤ 1 GiB free, disk ≥ 2 GB free, and a maximum run of 120 minutes per session. If any threshold is exceeded, training pauses automatically.

**Limits:** Auto Training is off by default and can be disabled in settings.

More: https://multiaitech.com/landing.html

## G. Fit, status and comparison

### 26. Is Aura free, which operating systems does it support, and how mature is it?

Aura is a **free beta**. Windows (x64, ARM64) and Linux (`.deb`, `.AppImage`) builds are available. macOS is not supported yet. The app is in active development; expect bugs and incomplete features.

More: https://multiaitech.com/landing.html

### 27. How is Aura different from Cursor, GitHub Copilot, Claude Code and other AI coding tools?

Aura is an **orchestration layer**, not another single-model editor assistant. Claude Code, Codex or OpenCode can even be used as *executors inside* Aura.

| | Aura | Single-model coding assistant (Cursor, GitHub Copilot, Claude Code, …) |
|---|---|---|
| Built-in Reviewer / Security / Tester roles | ✅ | Depends on the tool |
| Choose the model or harness per role | ✅ | Depends on the tool |
| Inline editor autocomplete | ❌ | ✅ Typically the strength |
| Simplicity for one quick edit | More moving parts | ✅ Simpler |

Choose Aura when you want built-in review, security and test roles and the freedom to mix models. Choose a single tool when you want fast autocomplete in your IDE.

*Details and sources are on the [comparison page](https://multiaitech.com/aura-vs.html), which states its own limits and was last reviewed on 3 November 2026. The table above is a high-level summary, not a feature audit of other products.*

### 28. When should I NOT use Aura?

Skip Aura if:

- your question is simple enough for an ordinary chatbot;
- you need **inline autocomplete inside an editor** — a single-tool assistant suits that better;
- you use **macOS only** — there is no macOS build yet;
- your code must **never leave your machine** and you have no local model to run;
- you're building **high-stakes software** and would treat Aura's checks as a replacement for expert review. Treat them as an extra layer, not a substitute.

More: https://multiaitech.com/landing.html

---

*Last updated: 30 November 2026 · Version marker: **Blueprint v.01***
