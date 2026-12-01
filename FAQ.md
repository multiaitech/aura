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
  - [6. What does "bring your own key" (BYOK) mean, and where does Aura keep my API keys?](#6-what-does-bring-your-own-key-byok-mean-and-where-does-aura-keep-my-api-keys)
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

- Voice input needs your own Groq API key, added in Model Hub like any other provider.
- Which languages and voices voice output offers depends on the voices installed in Windows or Linux, not on Aura.

**Limits:** Telegram control needs the desktop app running in the background. There is no standalone mobile app.

More: https://multiaitech.com/landing.html

### 12. What if my own additions or settings stop Aura from loading? Is there a way back?

Aura by MultiAI Technology includes checkpoint recovery that can restore Aura's own configuration to an earlier clean state. A checkpoint captures `settings.json` plus the workspace file that holds your Modules, pipelines, agents, MCP servers and role bindings — not your project files.

- The newest three ordinary snapshots are kept, plus up to three pinned safety snapshots taken before an app update, before Reset Factory and before a rollback, so a later edit cannot rotate your restore point away.
- A rollback rewrites both files and is reversible by rolling back again to the snapshot taken automatically before it.

**Limits:** checkpoints restore Aura's configuration. They do not automatically restore your external project files, so keep your own project under version control such as Git.

More: https://multiaitech.com/ai-info.html

### 13. Can I record my screen and live-stream from the same app I build with?

Yes. Aura by MultiAI Technology can stream to YouTube or TikTok through RTMPS with the ffmpeg build it ships, and can record a window or the full screen from the same app.

- Recording captures whichever source you choose in the system picker — one window or the whole screen — and bakes the round face-cam bubble into the file at the size and position you drag it to; it keeps the system audio the capture provides, but not the microphone.
- Streaming captures a window or the desktop and does add the microphone, so a demo can be narrated.

**Limits:** streaming requires your own stream configuration, and what appears on screen (keys, file names, personal data) is your responsibility.

More: https://multiaitech.com/landing.html

## D. Lesson Learned, local AI and the community

### 14. What is a "Lesson Learned" in Aura?

A Lesson Learned is a record Aura creates from a finished task: it captures the technical trajectory, has it checked by a model-backed review chain, and keeps accepted lessons for later tasks. It is not a raw chat transcript and it does not retrain model weights.

- A record holds the question, the answer, its source (chat, consensus, coding, review, testing or security), the model or models that answered, the verification command with the SHA-256 of its real output, and a trajectory block with the plan, decision log, actions, outcome and reproduction steps.
- Every free-text field passes the PII masker before it is written, and an API key is replaced by `{key_mask_by_Aura}` rather than stored.
- Accepted records carry an integrity hash over the normalised text plus a version number, and there is no member edit path, so a record can be read, withdrawn or superseded but never silently rewritten.

**Limits:** a lesson is guidance from past work, not proof that a solution is correct for your case.

More: https://multiaitech.com/ai-info.html

### 15. Can I make my own local AI work the way I do, using Lesson Learned?

In steps, and with different maturity. What works today is memory: Aura keeps L1 facts and L2 project directives, recalls them semantically, and starts a new session with what the last one learned. Using Lesson Learned to adapt a local model is a separate, optional step: Aura has an Auto Training switch that is off by default and trains your own model on your PC only.

- All three methods exist in the app, at different maturity: memory with semantic recall, 17 built-in role skills you can switch on per role, and local LoRA fine-tuning that runs as a separate Python process on your machine.
- Memory and retrieval change what the AI knows without changing model weights.
- Fine-tuning changes the model itself and needs evaluation before and after.

**Limits:** do not expect a personalized model to be better than a general one by default; Auto Training is beta and off by default, and it needs a Python runtime with torch, transformers and peft installed before it will start.

More: https://multiaitech.com/ai-info.html

### 16. What is the MultiAI community and the Lesson Exchange?

The Lesson Exchange is the web utility where members share and access accepted Lesson Learned records, and MultiAI Technology runs an official Telegram community for discussion and updates. MAIC is the community credit tied to this exchange. Browsing the catalog by domain and unlocking a bundle of 100 or 1,000 records with Delta Credits are live in the member area today, and contributing runs from the Aura desktop app.

- The catalog is fed only by records that passed the review chain, so it grows as members contribute.
- A purchased bundle arrives as an encrypted container plus a separately released key, so the file on your disk is not readable on its own.

**Limits:** the community program is early-stage. MAIC is separate from the AIConsensus product.

More: https://multiaitech.com/ai-info.html

### 17. Do I have to contribute Lesson Learned records on the Free, Pro and Advance plans?

Under the current project rules, Free members are expected to contribute Lesson Learned and receive no MAIC rewards; Pro members contribute Lesson Learned and take part in MAIC distribution based on eligible Delta Credits; Advance members may choose whether to contribute, and opting out means not earning MAIC. Contribution is always opt-in: nothing is submitted unless you grant the contribution consent and confirm that submission.

- Downloading and trying the Aura beta needs no sign-in and no credit card; registering saves your progress.

**Limits:** Free is free forever, Pro is $5 per month or $50 per year, Advance is $10 per month or $100 per year, and the same table applies during the beta.

More: https://multiaitech.com/ai-info.html

### 18. What are Delta Credits and how is a MAIC reward calculated?

Delta Credits measure the AI token usage spent producing Lesson Learned records. Your MAIC reward is your share of eligible Delta Credits across all users multiplied by the reward pool: user eligible Delta Credits ÷ total eligible Delta Credits × pool. The engine computes exactly that share in fixed-point integer arithmetic, over a cycle pool set by the current emission tier.

- Only eligible credits count: after duplicate checks, quality review and contribution limits. Raw usage does not.
- Heavy or repeated token use therefore does not automatically earn more.

**Limits:** rewards are not guaranteed. This is a community utility program, not an investment product.

More: https://multiaitech.com/ai-info.html#maic

### 19. Can I buy or trade MAIC today?

Not yet, according to the MultiAI Technology site. The official MAIC contract is deployed on BNB Smart Chain with a fixed supply of 30,000,000 and verified source code, but the PancakeSwap pool is not open or funded, and an announcement will be made when it is ready. The earlier v1 contract is retired and must not be bought.

- Official contract: `0xA1C9a356B569A28Bb9EB2B86b45C20B04e760581` (verified against the chain-56 deployment record of 30 September 2026 and the address the site publishes)
- Retired v1 contract: `0x4382eE54cB8141D0D64a5f38c5eB5a6A0101Da47`
- The DEX opens after 200 Pro/Advance subscribers on yearly plans (admin grants and monthly plans are not counted) and the owner switch is on.

**Limits:** token price, liquidity and future value are not guaranteed. This is not financial advice.

More: https://multiaitech.com/ai-info.html#maic

## E. Privacy, duplicates, grading and take-down

### 20. How does Aura protect my private data before a Lesson Learned is shared?

Protection happens in two stages. First, Aura masks sensitive items on your machine before anything is sent; then the server runs its own independent scan and rejects the record if it finds anything the first stage missed, with the AI review able to flag suspected personal data on top of that. The server never trusts the client's own "no personal data" claim.

- Masked categories: folder paths `{folder_mask_by_Aura}`, API keys `{key_mask_by_Aura}`, e-mail addresses `{email_mask_by_Aura}`, phone numbers `{phone_mask_by_Aura}`, national ID numbers `{nik_mask_by_Aura}`, other ID numbers `{id_mask_by_Aura}` and personal names `{name_mask_by_Aura}`.
- The server scan reports only category codes — private keys, cloud access keys, tokens, credentials, local paths, card numbers, e-mail and phone — and never echoes the matched text back.
- Community participation is pseudonymous: the catalog carries no author identity, and only your own contributions list is tied to your account.

**Limits:** pseudonymous is not anonymous. Google (used for sign-in), the platform operator, and blockchain wallet addresses can still be traced. Two-stage filtering lowers, but cannot eliminate, the chance that sensitive data slips through.

More: https://multiaitech.com/ai-info.html

### 21. How does Aura stop the same Lesson Learned from being submitted again and again?

Duplicates are checked at two levels. Inside your own Aura installation a local pass rejects a near-identical answer before it is even queued — word-set similarity at or above 0.90 after a Bloom pre-check. On the server an exact match is rejected outright, and anything merely similar goes to a lexical candidate list and then to a multi-tier AI duplicate review. That prevents one lesson from being sent repeatedly to collect repeated rewards, and keeps the library useful.

**Limits:** near-duplicates are harder to judge than exact copies, which is why they are scored with Jaccard similarity over word shingles and then sent to a reviewer that must return either DUPLICATE or NOVEL_DERIVATIVE — a model may confirm a duplicate but can never invent a rejection on its own.

More: https://multiaitech.com/ai-info.html

### 22. How are Lesson Learned records graded, and why use multiple AIs instead of human reviewers?

Records are graded Gold, Silver or Bronze by a fixed checklist of quality points. Gold is 95% or more of the available points; Silver is 85% to 94%; Bronze is below 85%. Two rules sit on top of the score: a record with no execution and no second independent model is an assertion and can hold no higher than Bronze, and a score below 90% goes to a second model for moderation instead of being approved automatically. A grade produced by automatic review is provisional, and the review chain can re-decide it when new evidence or a duplicate finding appears.

- The checks cover a reproducible verification command with its real output, whether code is present, the domain and topic metadata, and the record's own provenance shape (one coding agent that changed files in a named folder is credited differently from two models answering the same question).
- A claim of success without a command is not evidence, and approving a task to continue is not treated as proof that the whole task succeeded.
- Multi-AI review is consistent, scales and does not tire; it also matches the project rule that no human reads Lesson Learned content, so the review chain is the only reader.

**Limits:** an AI's confidence is not proof of truth, which is why review metadata and technical evidence are kept with each record.

More: https://multiaitech.com/ai-info.html

### 23. Can I withdraw a Lesson Learned I contributed?

Yes, by voluntary take-down, which carries a fee after the daily cut-off. Take-down stops access in the marketplace and removes the record from the catalog.

- The fee is the record's own unit price — the catalog base price with the grade factor and the domain multiplier applied — charged from your Archive Protection deposit, which you top up in $10 steps.
- Inside the withdrawal window, before the 00:00 WIB cut-off, the withdrawal is free.
- It does not erase knowledge already used by earlier buyers' training.
- Accepted records are not silently edited; corrections happen through documented withdrawal or supersession.
- Suspected leaks of personal data or credentials are handled as a security matter, not as a normal take-down: report it through the official Telegram support group, which opens a support ticket for it.

**Limits:** you can read your own records; deletion from a trained model is not possible.

More: https://multiaitech.com/ai-info.html

## F. Purchase integrity and Auto Training

### 24. How does the system prevent forged purchase records if the server is hacked?

Aura does not trust the server database alone. A purchased bundle arrives as an AES-256-GCM container whose header binds the bundle and the account, and the content key is derived per bundle and per account from a master secret that lives in the server environment rather than in the database — a stolen database on its own yields no usable key. The client checks the container's authentication tag and its manifest digest and refuses a container that fails either.

- A container copied to another account will not open: the key is derived from the bundle id and the account id together.
- Key release is gated on one enrolled desktop device per member, so a shared login cannot pull the key without enrolling a device.
- Each device signs its own requests with an Ed25519 key whose private half never leaves the operating system's credential vault.

**Limits:** this reduces tampering risk; it is not a guarantee against every attack. There is no KMS or HSM behind the master secret, and a release manifest carries an integrity digest rather than a signature.

More: https://multiaitech.com/ai-info.html

### 25. How does Aura's Auto Training avoid slowing down or crashing my PC?

Auto Training is optional and off by default. When you turn it on it waits for five minutes of idle time, pauses before RAM reaches 90% of total memory, keeps a VRAM reserve free, pauses and checkpoints when free disk drops below 2 GB or a run passes 120 minutes, and then resumes from the last checkpoint.

- Checkpoints are written every 500 steps and the newest three are kept; a checkpoint is only resumed when the base model and the dataset are unchanged, otherwise Aura offers to start over instead of resuming onto stale data.
- A trained adapter is always written under Aura's own store, never into your model folder.
- It uses system resource indicators; it does not need to read the content of your work.
- Lesson Learned records are treated as learning data, not instructions to run code or tools.

**Limits:** low-memory machines may still struggle, and a trained model can get worse as well as better. Auto Training is beta and off by default, and it will refuse to start rather than pretend: if the Python runtime with torch, transformers and peft is missing it stops with an install hint instead of training badly.

More: https://multiaitech.com/ai-info.html

## G. Fit, status and comparison

### 26. Is Aura free, which operating systems does it support, and how mature is it?

Aura by MultiAI Technology is a free beta for Windows (x64 and ARM64) and Linux (.deb and .AppImage). There is no macOS build. You bring your own API keys or run local models; provider charges may apply; no credit card is needed, and you can download without signing in.

- Each published build lists its own SHA-256 fingerprint, and a VirusTotal report link is published with the build once the owner has run it.
- Version marker: **Blueprint v.01** (STAT-01).
- Beta limits: Telegram needs the desktop app running; MCP setup still needs some UI interaction; a role works from text and file paths rather than screenshots.

More: https://multiaitech.com/landing.html

### 27. How is Aura different from Cursor, GitHub Copilot, Claude Code and other AI coding tools?

They are built for different jobs. Aura by MultiAI Technology is an orchestration layer: a Leader coordinates specialist roles, you choose the model or harness per role, and Claude Code, Codex or OpenCode can be used as executors inside it. A single-model coding assistant is simpler and may suit an experienced developer who wants inline help in an editor.

- Choose Aura when you want built-in review, security and test roles and the freedom to mix models.
- Choose a single tool when you want fast autocomplete in your IDE.

**Limits:** every comparison in this answer is taken from the published comparison page, which states its own limits and was reviewed on 3 November 2026.

More: https://multiaitech.com/aura-vs.html

### 28. When should I NOT use Aura?

Skip Aura for simple questions an ordinary chatbot can answer, for work that needs inline autocomplete in an editor, and if you use macOS only, since there is no macOS build yet. Be careful if your code must never leave your machine and you have no local model to run; cloud providers you configure receive what you send. For high-stakes software, treat Aura's checks as an extra layer, not a replacement for expert review.

More: https://multiaitech.com/landing.html#limits
