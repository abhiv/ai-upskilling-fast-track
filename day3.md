# Day 3 — Wed 24 Jun · Agents & Agent Design (Level 4 core)

**Theme:** the genuinely new skill — designing agents that *decide*. *Explore + practice.*

This is the heart of the week. An agent isn't a chatbot with tools bolted on; it's a loop where the *model* chooses the next action. The skill you're building today is judgment about scope and failure modes — the difference between "watched Jerry" and "can build one." You'll tour the agent-platform landscape fast, then build one narrow agent yourself.

## Why this matters for you specifically

The roadmap's four design principles are the whole game, and three of them cut against engineer instincts: *scope ruthlessly* ("personal assistant" fails; "weekly expense categorizer" ships), *give tools not instructions* (let the model plan), *plan failure modes* (human-in-loop, cost ceilings, step limits, rollback), *operational readiness beats benchmarks*. Virgin Voyages went 50→1,500 agents by keeping each one narrow. Your past pattern is the opposite — build big and polish — so today's discipline is deliberately the antidote.

## Tools to explore today

Codex (the harness "Jerry" runs on), Claude Agent SDK + Claude Code (+ Dynamic Workflows / subagents), one of CrewAI or LangGraph, Lyzr AI, Relevance AI, Manus (quick look), Cursor Composer 2.5 (quick compare vs Claude Code). Supporting: Apify (scraping that feeds agents), Comet Assistant (Perplexity's agentic browser).

## The 8-hour shape

- **Hour 1 — Design principles.** Read the L4 "Designing Agents That Work" + "Agent Tool Landscape" pages and the Virgin Voyages case. Write the four principles in your own words.
- **Hours 2–3 — Lab A: landscape tour.**
- **Hour 4 — Lab B: Dynamic Workflows / subagents.**
- **Hours 5–7 — Lab C: build one narrow agent.**
- **Hour 8 — Lab D: Cursor vs Claude Code compare + log.**

## Lab A — Landscape tour (explore)

Spin up *quick* trials to feel the difference between hand-rolled and managed: build the same trivial agent ("summarize a URL and tag it") in (a) Claude Agent SDK / Claude Code, (b) **Codex** (the harness Jerry runs on — worth feeling firsthand since Day 5 compares it as a chassis), and (c) one managed platform (Lyzr AI or Relevance AI). Glance at Manus and CrewAI/LangGraph docs enough to know what each is for. While you're here, try **Apify** (scrape a page to feed an agent) and **Comet Assistant** (let Perplexity's browser do an agentic web task) — both showed up as agent supporting-cast in the sessions.

**Acceptance criteria:** `labs/agent_landscape.md` — for each tool: what it's for, faster-or-slower-than-hand-rolling, would-I-use-it-when-I-build-for-real (y/n + why).

## Lab B — Dynamic Workflows (explore)

In Claude Code, try the subagent fan-out primitive on a real-ish goal ("audit this folder of code for X" against velfare-api, read-only). Watch how a planner spawns subagents and a merger consolidates. Note whether this is useful for Agastya or overkill for now.

**Acceptance criteria:** one paragraph in `labs/agent_landscape.md` on when subagents earn their cost.

## Lab C — Build one narrow agent (practice → rehearses Agastya)

Take the `agent_spec_v0.md` from Day 1 and build a *deliberately tiny* version with Claude Agent SDK + one MCP tool from Day 2. Good candidates: an inbox-triage agent (Gmail MCP → categorize → draft 1 reply) or a competitive-intel agent (fetch 2 URLs → 1-page memo). Then **iterate the scope twice** — each pass, make it narrower and more reliable, not bigger.

**Acceptance criteria:** a runnable agent in `labs/narrow_agent/` + `labs/narrow_agent/README.md` with what it does, its one failure mode you planned for, and what you cut to make it reliable.

## Lab D — Cursor vs Claude Code (explore)

Do one real edit task in Cursor (Composer 2.5) and the same in Claude Code. Decide if Cursor's multi-model flexibility adds anything you don't already have. Don't agonize — pick and move on.

**Acceptance criteria:** 3-line verdict in `labs/agent_landscape.md`.

## Done when

- [ ] You can state the 4 agent-design principles in your own words.
- [ ] One narrow agent runs and you iterated its scope *down* at least twice.
- [ ] `labs/agent_landscape.md` + `labs/narrow_agent/` exist.
- [ ] One-line log: `Day 3 — agent design internalized, one narrow agent shipped.`

**Carries forward:** the narrow-agent muscle → Day 5's "one narrow job"; the landscape verdict → your chassis leaning.
