# Day 6 — Sat 27 Jun · Assembling a Personal Agent (throwaway)

**Theme:** layer a router, memory, skills, and a decision loop onto yesterday's disposable agent — learn how a full personal agent fits together, then give it away. *Throwaway deep build.*

Today you add the pieces that turn a bare chassis into something that feels alive: a multi-model router (it picks a model by policy), file-based memory (it remembers across sessions), one named reusable skill (the Jerry pattern), and MCP wired into the decision loop (Accelerator Day 10). You build all of it throwaway — the point is to *feel how the pieces connect*, not to ship a product. By tonight your practice agent routes, remembers, runs a skill, and makes one decision on its own.

## Why this matters for you specifically

This is the most instructive day: building these four pieces yourself — even disposably — teaches you exactly what a real personal agent requires, so your later build-for-real decisions are grounded in experience. Build everything fresh and small. **Don't salvage real code.** If you're curious how you once solved multi-provider routing, that old work is *reference* only — this week you learn the pattern by building a tiny throwaway version, not by productionizing anything. Learn it, then give it away.

## Tools today

The chassis from Day 5; one or two LLM APIs (for the router); an MCP server from Day 2; a folder for file-based memory.

## The 8-hour shape

- **Hours 1–3 — Lab A: a throwaway multi-model router.**
- **Hour 4 — Lab B: file-based memory.**
- **Hours 5–6 — Lab C: one named skill (the Jerry pattern).**
- **Hour 7 — Lab D: MCP in the decision loop.**
- **Hour 8 — Lab E: end-to-end test + log.**

## Lab A — Throwaway multi-model router (throwaway)

Build a *tiny* router that, given a prompt and a simple policy (your Day-1 cheat sheet: hard→Opus, cheap-volume→Gemini Flash, private→local), calls the right model and falls back on failure. Keep it a function, not a framework. Wire the chassis to call it. The lesson is the routing + fallback *pattern*, not a production service. **Ship it ugly** — this is the deliberate perfectionism-disarming rep: make it work, don't make it pretty.

**Acceptance criteria:** the chassis gets completions through your throwaway router with one policy + one working fallback path; lives in `labs/agent_practice/router/`. Timebox to ~3 hrs — if stuck, hardcode the policy and move on.

## Lab B — File-based memory (throwaway)

Give the agent a simple persistent memory: a folder of markdown/JSON it reads at the start of a session and appends to at the end (facts, decisions, a running learnings file). No database — files. This is the "continuity lives in files, not one infinite chat" idea, felt firsthand.

**Acceptance criteria:** the agent recalls something from a *previous* session via the memory files; documented in `labs/agent_practice/memory/README.md`.

## Lab C — One named skill, the Jerry pattern (throwaway)

Take yesterday's narrow job and formalize it as a reusable skill the Jerry way: do it live → correct it → narrate it back as an SOP → save it as a named skill → (optionally) wire it to a schedule.

**Acceptance criteria:** a named skill that runs on command (ideally scheduled); SOP saved in `labs/agent_practice/skills/<name>.md`.

## Lab D — MCP in the decision loop, Accelerator Day 10 (throwaway)

Upgrade the skill from "do X on request" to "decide whether X is needed." Wire an MCP tool into the agent's reasoning so it checks something and *chooses* whether to surface it to you — the Jerry-checks-Slack-and-decides-what's-worth-a-call shape. This is the line between automation and a real agent, and the single most useful thing to have *felt* before building for real.

**Acceptance criteria:** the agent makes one autonomous surface-or-not decision using an MCP tool mid-reasoning; note one case where it correctly stayed silent and one where it pinged you.

## Lab E — End-to-end test (throwaway)

Run the practice agent through one full loop: a prompt that triggers routing (picks a model by policy), pulls from memory, runs the skill, and makes the MCP decision. Capture the trace.

**Acceptance criteria:** a saved transcript/trace in `labs/agent_practice/e2e_trace.md` showing all four pieces firing. **Shareable artifact:** the trace + the one-line story ("I built a little agent that decides what's worth my attention").

## Done when

- [ ] Chassis routes through your throwaway router (one policy + one fallback).
- [ ] The agent remembers across sessions via files.
- [ ] One named skill runs (ideally scheduled).
- [ ] One autonomous MCP-driven decision works.
- [ ] `labs/agent_practice/` holds router, memory, skills, e2e trace.
- [ ] Shareable artifact + one-line story captured.
- [ ] One-line log: `Day 6 — practice agent routes, remembers, acts, decides.`

**Feeds your learning:** you now know firsthand what a personal agent needs. Day 7 turns that into informed leanings for when you build one for real.
