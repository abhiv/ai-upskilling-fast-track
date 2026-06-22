# Day 1 — Mon 22 Jun · Model Landscape & Multi-Model Workbench

**Theme:** get current, get set up, build routing intuition. *Explore + practice.*

You're skipping prompting 101. What you're not skipping: knowing exactly which of the June-2026 frontier models to reach for, having every tool installed so the rest of the week has zero setup friction, and building the first-hand routing intuition you'll reuse whenever you build a real agent. Treat today as laying clean track.

## Why this matters for you specifically

The one genuinely new thing in L1 isn't how to prompt — it's that the model map changed under you. Opus 4.8, Sonnet 4.6, Gemini 3.5 Flash, GPT-5.5, and DeepSeek V4-Pro all have different price/quality/speed envelopes now, and your existing `AgastyaTaskManager` already routes across providers. Today you build the human version of that routing table so Day 6's service encodes a judgment you actually hold, not a guess.

## Tools to set up today

Reasoning: Claude (Opus 4.8), ChatGPT (GPT-5.5), Gemini (3.5 Flash), Perplexity, DeepSeek V4 (via OpenRouter). Local + routing: Ollama, LM Studio, Jan, OpenRouter / NVIDIA NIM, BoltAI, AnythingLLM. Vibe coding: Lovable (or Bolt.new / v0), Vercel. Quick personal-productivity installs: Wispr Flow (voice typing), Superprompts (prompt library).

## The 8-hour shape

- **Hour 1 — Landscape.** Read the roadmap's "May 2026 Landscape," "Key Model Releases," and "Model Selection Framework" pages. Don't take notes — you'll make your own cheat sheet in the lab.
- **Hours 2–3 — Workbench setup.** Accounts + API keys for the reasoning tools. Install BoltAI (one multi-model client over your keys). Install Ollama + LM Studio; pull one small + one mid local model. Sign up for OpenRouter; confirm you can hit DeepSeek through it. Install Wispr Flow + Superprompts while you're at it.
- **Hours 4–5 — Lab A: model bakeoff (+ extended thinking).**
- **Hour 6 — Lab B: routing cheat sheet + a future-agent spec.**
- **Hours 7–8 — Lab C: vibe-code a live throwaway app.**

## Lab A — Model bakeoff + extended thinking (practice)

Pick one **real, hard** task from your own world (not a toy). Run the *same* prompt across Opus 4.8, GPT-5.5, Gemini 3.5 Flash, and one local model (via Ollama). Then turn extended thinking on (Opus 4.8) and re-run the hardest part to feel the lift. Note quality, speed, rough cost per model.

**Acceptance criteria:** a table in `labs/model_bakeoff.md` — 4 models × {quality 1–5, speed, cost, when-I'd-use-it} + a line on what extended thinking changed.

## Lab B — Routing cheat sheet + a spec (practice)

Distil Lab A into a personal rule of thumb: which model for {hard reasoning, cheap high-volume, long-context, multimodal, local/private}. Then write a one-paragraph spec for a *future agent* (Problem / Inputs / Tools / Done-when) you'll reuse on Day 3.

**Acceptance criteria:** `labs/routing_cheatsheet.md` (one line per job) + `labs/agent_spec_v0.md` (four headers filled).

## Lab C — Vibe-code a live throwaway app (practice → first give-it-away artifact)

The exact flow Vaibhav demoed: brainstorm a tiny app idea in **Claude** → build it in **Lovable** (or Bolt.new / v0) → export the **React** code → deploy to **Vercel** for a live URL. Pick something small and real you'd actually send someone — a tip-splitter for your group, a "what should I practice today" Qi Gong picker, anything. Don't iterate it; ship it once and leave it live.

**Acceptance criteria:** a live `*.vercel.app` (or `*.lovable.app`) URL in `labs/vibe_app.md` + the one-line story you'd text a friend. **This is your first shareable artifact.**

## Done when

- [ ] Reasoning tools + OpenRouter reachable from one place (BoltAI).
- [ ] A local model answers a prompt offline (Ollama or LM Studio).
- [ ] One live app deployed (Lovable → React → Vercel) and shared.
- [ ] `labs/model_bakeoff.md`, `labs/routing_cheatsheet.md`, `labs/agent_spec_v0.md`, `labs/vibe_app.md` written.
- [ ] One-line log: `Day 1 — workbench up, intuition built, one app shipped live.`

**Carries forward:** the routing cheat sheet → Day 6's throwaway router policy; the vibe-coding flow → any day an assignment wants a UI.
