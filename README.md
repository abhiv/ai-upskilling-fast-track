# AI Upskilling Fast Track — 7-Day Engineer's Cut

**~56-hour accelerator · 7 days × 8 hrs/day · best-effort mode (not calendar-locked).**

The goal isn't to "become an AI generalist" — by background you already are one. The goal of this week is narrower and sharper: **learn every tool in the Outskill roadmap hands-on, skip what you already own, go deep on what's genuinely new, and end the week informed enough to decide what to build for real later.** This is pure learning. A week from now you make those calls from having *touched* everything — not from reading.

This is the self-paced, bullet-train version of Outskill's 14-day Accelerator (which is ~10 hrs/weekend for a non-technical cohort). At 8 focused hrs/day for an engineer who can skip half their curriculum, one week covers it — **technically a ~56-hour accelerator: "7 days" only holds if you run a consistent 8 hours a day.**

In practice this runs in **best-effort mode**, not on a fixed calendar. Real days slip — a Claude limit hit mid-task (so Codex + CoWork both assist), a solid 6-hour day, or a day that becomes a 100GB desktop cleanup (itself a real dev win). So **"Day N" is a milestone you finish when you finish it, not a date.** Done when the ~56 hours of learning are done, not when a particular week ends.

## Operating ethos: learn it to give it away

Malcolm (Hunyuan Tai Chi): *"Abhi, you only learn Tai Chi to give it away."* That's the rule for this week. **Every assignment is throwaway by design** — you learn the move, not the artifact. This isn't waste; it's exactly what kills the perfectionism that stalls real builds. Two consequences:

- **Throwaway doesn't mean deleted.** An assignment can be live and shareable — a Lovable/Bolt app sitting at `xyz.lovable.dev`, an n8n workflow that actually runs — that you never touch again but can send to anyone who asks what you're up to. *"I built this AI workflow to clean up my email — decluttered my inbox and my head."* The artifact is the story you give away, not a product you maintain.
- **No building for keeps this week.** No salvaging real code into assignments, no "this becomes production Agastya." Your existing code is reference to study, nothing more. Building anything for real comes later, decided from what you learn now.

So each day ends with two things: a **shareable artifact** (a link, a running thing, a transcript) and **the one-line story** you'd tell a friend about it.

## The deliverable per tool: a runbook

Beyond the shareable artifact, every tool you actually spend time on should leave behind a **runbook** in `labs/` — a short, reusable how-to distilled from your fumbling: setup/install, the commands or steps that actually worked, gotchas, and how you'd use it next time. The scratch pads and command logs you make while getting familiar are the *working notes*; the **runbook is the deliverable** you distil from them — the thing you can hand to a friend, a future you, or another assistant (Codex/CoWork). It's the same "give it away" principle: you learned the tool, so you write down how to give it away.

Example: poking at **Ollama** starts as a log of initial commands — it ends as `labs/ollama_runbook.md`. Ollama earns real time here: local models are a core piece of building your own personal assistant, so this is one to go deep on, not skim.

## How to use this folder

- `README.md` (this file) — the map: keep/skip audit, tool inventory, scorecard.
- `day1.md` … `day7.md` — each day is a self-contained module: focus, why-it-matters-for-you, tools to set up, an 8-hour schedule, hands-on exercises with acceptance criteria, and a "done when" gate.
- `labs/` — your actual work: scratch pads, command logs, exported configs, and a **runbook per tool** distilled from them. Self-contained so you can hand the whole folder to another assistant (or a friend) later.

Work the days in order — they build on each other. Days 1–4 explore breadth (safe labs across the tool stack). Days 5–6 go deeper — build a *disposable* personal-agent to feel how a chassis, memory, skills, and decision-making fit together, then give it away. Day 7 consolidates. Check the boxes as you go.

> **Privacy rule (standing):** assume nothing pasted into a free-tier account is private. This week uses practice/public data only. Real client data (Sheela Foam) never goes into a tool you're just exploring.

## Collaboration model

This folder may be worked on by several parties: Abhi, Codex, Claude CoWork, Claude Code, and other AI tools Abhi chooses to bring in. Coordination should stay lightweight:

- The day files and `README.md` are the source of truth for the bootcamp plan.
- `labs/` is the source of truth for actual work produced during the week.
- Avoid assistant-owned planning folders unless Abhi explicitly asks for them. No `codex/`, `cowork/`, or `shared/` folders are needed for now.
- Before making a substantial edit, check git status and read the files you will touch.
- Commit coherent chunks of work so the history shows what changed and why.

Git/GitHub is the coordination layer. Commits can all use Abhi's git identity, with the tool or person named in the commit message:

```bash
git commit -m "Abhi: add Day 1 reflection"
git commit -m "Codex: fill routing cheat sheet"
git commit -m "Claude: refine model bakeoff prompt"
git commit -m "Claude Code: scaffold narrow agent lab"
```

When published to GitHub, the repository can be shared with anyone who wants to follow or reuse the fast-track. Abhi remains the coordinator and decides what gets committed.

**Working with Claude CoWork specifically:** CoWork can read and edit files in this folder, but it *cannot run git from its sandbox* — the sandbox blocks writes to `.git` (it leaves a stale `.git/index.lock`). So the division is: **CoWork makes the file changes and hands over the exact commit command; Abhi or Codex runs the commit + push.** Codex, running in a real terminal with git auth, is the natural "git hands" for CoWork's edits. If a commit ever fails with a lock error, run `rm -f .git/index.lock` first.

---

## The engineer's keep/skip audit

Outskill teaches all 14 Accelerator days (and all 5 roadmap levels) in order because the cohort starts near zero. You don't. Here's the whole curriculum re-sorted by leverage for you — what to skip outright, what to compress to an hour, and what's worth real time. This is the spine of the 7-day plan: the "deep dive" rows are where your hours actually go.

### By the Accelerator's own 14 days

| Their day | Topic | Your verdict | Where it lands this week |
|---|---|---|---|
| 1 | Params, 300+ models, local models, prompting 101 | **Compress** — you know prompting; the new bit is the current model map + local models | Day 1 (half day) |
| 2 | Face/voice/video cloning, AI personas | **Skip** — content-creator track, wrong goal | — (explore video/voice tools lightly on Day 4) |
| 3 | n8n cloud automation (24/7 agents) | **Deep dive** — genuinely new: unattended cloud runtime | Day 4 |
| 4 | Agentic frameworks (Lyzr, Relevance, n8n) | **Light** — know if they beat hand-rolling, don't adopt | Day 3 (landscape tour) |
| 5 | MCP / Connectors level 1 | **Hands-on** — watched, never built one yourself | Day 2 |
| 6 | Voice agents (Vapi) + ship first product | **Compress** — Vapi mechanics only; you already ship | Day 4 |
| 7 | Build basic Jerry (calendar/email/second-brain) | **Deep dive** — the gap between watching and building | Days 5–6 |
| 8–9 | Claude deep dive (Cowork, Code, skills, agents) | **Skip** — you're running Cowork as Chief of Staff right now | — (you're past it) |
| 10 | Advanced MCP (MCP in the decision loop) | **Deep dive** — the real architecture question for Agastya | Day 6 |
| 11 | Advanced backend (DB, GitHub, Railway, deploy) | **Skip** — your stack is already more advanced (their own caveat) | — |
| 12 | Codex + Cursor deep dive | **Light** — Codex known; Cursor a quick compare | Day 3 (tooling note) |
| 13 | "Jerry 2.0" via OpenClaw | **Deep dive — the centerpiece** | Day 5 |
| 14 | Monetization + graduation | **Skip** — real pipeline already ahead of this | Day 7 (your own decision memo instead) |

### By the 5-level roadmap (PDF)

| Level | Focus | Your status | This week |
|---|---|---|---|
| L1 | Foundations / PRD / prompting | Owned | Skim → aim spec discipline at agents (Day 1) |
| L2 | Context & Connections (RAG + MCP) | Half-owned; the moat | **Real time — Day 2** |
| L3 | Multimodal (image/video/voice/doc) | Defer; Whisper is load-bearing | Light explore + Whisper (Day 4) |
| L4 | Agents & Automation | The genuinely-new core | **Most time — Days 3, 4, 5, 6** |
| L5 | Vibe Coding | Owned | ~0 on skill; you use it to build all week |

**Net:** roughly half the curriculum is skip-or-compress. The saved time concentrates on L2's RAG/MCP half and all of L4 — which is exactly the path to Agastya.

---

## Tool inventory — explore all of these

The week's actual point: **touch every tool the bootcamp demoed.** Each line notes what it was used *for* across the five sessions, so you remember why it's worth a try. Check it off once you've actually run something with it — not just read about it. Most have free tiers; you already pay for the core ones.

**Reasoning / chat models (Day 1)**

- [ ] Claude — Opus 4.8 / Sonnet 4.6 / Haiku 4.5 (your hub; Artifacts & Canvas for in-chat builds)
- [ ] ChatGPT — GPT-5.5
- [ ] Gemini — 3.5 Flash
- [ ] Perplexity — research + Deep Research (the DRA "Researcher" step, S3)
- [ ] DeepSeek V4 — cheap frontier reasoning; the coding / GDP-val comparison (S4)
- [ ] Open-weight to know: GLM 5.2, MiniMax M3 (compared in S4)

**Local + routing (Day 1)**

- [ ] Ollama — run models locally (S4)
- [ ] LM Studio / Jan — local model runners
- [ ] OpenRouter / NVIDIA NIM — route across 300+ models via one API (S4)
- [ ] BoltAI — one desktop client over all your keys (S4)
- [ ] AnythingLLM — local docs + chat app (S4)

**Vibe coding (Day 1)**

- [ ] Lovable — build a full app from a prompt, then export the React code (S2)
- [ ] Bolt.new / v0 — fast app builders (S2)
- [ ] Vercel — deploy the exported React app to a live URL (S2)
- [ ] Supabase — managed DB/auth when an app needs a backend (S2)
- [ ] Claude Code — brainstorm-then-build in your own repo (S2)
- [ ] Cursor (Composer 2.5) — IDE agent; quick compare vs Claude Code

**RAG / research (Day 2)**

- [ ] Claude Projects — a knowledge-grounded chat (the Q&A-bot brain, S4)
- [ ] NotebookLM — research notebook + the "convert to source" aggregation trick (S3) ⭐
- [ ] Perplexity Deep Research — sourced research runs (S3)
- [ ] Genspark — AI Sheets / Documents for sourcing + deep research (S3)
- [ ] Gamma — generate decks/docs from a prompt (S3)
- [ ] Supabase + pgvector — when you outgrow long-context-first

**MCP / connectors (Day 2)**

- [ ] Claude connectors (OAuth) — e.g. driving Lovable or an Indeed search from chat (S3)
- [ ] MCP servers — filesystem, Gmail, Slack, GitHub (wire 2–3 by hand)
- [ ] Goose — open agent host; demoed with Zomato MCP & Zerodha Kite MCP (S4)

**Agent frameworks / harness (Day 3)**

- [ ] Codex — the harness "Jerry" runs on; agent swarms; builds its own tools (S4)
- [ ] Claude Agent SDK + Claude Code — agent building + Dynamic Workflows / subagents
- [ ] Lyzr AI — managed agent backend (the Q&A-bot layer, S4)
- [ ] Relevance AI / CrewAI / LangGraph — agent orchestration (one of)
- [ ] n8n — node-based agent automation (full day on Day 4; S5)
- [ ] Manus — consumer agent (quick look, S2)

**Voice / audio (Day 4)**

- [ ] Vapi — voice agent; the "agent builds its own calling tool" trick (S4)
- [ ] Wispr Flow — voice-to-text dictation (S3)
- [ ] Fireflies.ai — auto meeting notes / transcripts (S3–4)
- [ ] ElevenLabs — voice generation
- [ ] Whisper — transcription (you already have `~/work/whisper_env`)

**Productivity / data tools (Day 4)**

- [ ] Superjoin — AI agent sidebar in Google Sheets; the ACR data-analysis demo (S3)
- [ ] Superprompts — saved/tagged prompt library, Chrome sidebar (S3)
- [ ] Happenstance AI — people / referral search across your network (S3)
- [ ] Apify — scraping (e.g. LinkedIn posts for the content agent, S4)
- [ ] Comet Assistant — Perplexity's agentic browser (S3–4)

**Multimodal — light, awareness only (Day 4)**

- [ ] Video: Veo 3.1 / Kling v3 / Runway Gen-4.5 (try one)
- [ ] Image: Midjourney / Flux 2 / Imagen / GPT Image (try one)
- [ ] Audio: Suno (try one)

**Chassis (Days 5–6)**

- [ ] OpenClaw — the open-source "Jerry 2.0" chassis
- [ ] Claude Agent SDK — chassis comparison
- [ ] Codex — third harness option (what Jerry actually runs on)
- [ ] A throwaway multi-model router built fresh (old code = reference only, don't salvage)
- [ ] Hosting: Railway / Fly — a quick look at always-on

*(S2–S5 = which bootcamp session demoed it. ⭐ = a demo you flagged as a favorite.)*

---

## The Fast-Track scorecard

Checked Sunday (Day 7). Concrete artifacts, not vibes.

- [ ] **Tools touched hands-on:** ≥ 25 of the ~40 in the inventory above (the week's actual point — breadth).
- [ ] **MCP servers wired by your own hands:** ≥ 2.
- [ ] **Throwaway agents built:** ≥ 2 (one narrow agent on Day 3, one disposable chassis-based one on Days 5–6).
- [ ] **Shareable artifacts produced:** ≥ 4 — live links / running workflows / demos you could send someone, each with its one-line story.
- [ ] **A real chassis stood up once** (OpenClaw or Agent SDK) — learned, not kept.
- [ ] **A written learning memo** (`labs/decisions.md`): what each tool is for, what you'd reach for when you build for real, what to skip for good.
- [ ] **The honest one:** can you now make the build-for-real decisions from experience instead of speculation? That's the whole week.

---

## What happens after this week

This is a 7-day-and-done plan — when it ends, it ends. What you learn here informs whatever you choose to build for real next, but that's a separate decision for later, not part of this week. Log it, give it away, move on.
