# Day 5 — Fri 26 Jun · OpenClaw / Jerry 2.0 — Stand Up a Chassis

**Theme:** stand up a real personal-agent chassis, learn it by using it, then give it away. *Throwaway deep build.*

This is Day 13 of the Accelerator, the single highest-leverage item: OpenClaw, the open-source "Jerry 2.0" chassis. Rather than hand-build an agent loop, you stand up a production-grade one and learn its architecture by *using* it — as a disposable practice agent, not the real Agastya. In parallel you scaffold Claude Agent SDK and Codex versions, so you can feel which of the three chassis you'd choose when you build for real later (Codex is what Jerry actually runs on).

## Why this matters for you specifically

You've built personal-agent infrastructure bottom-up before; this week you're not continuing that — you're learning what a *rented* chassis gives you, so the eventual build-for-real decision (on OpenClaw, beside it, or custom) is made from experience instead of speculation. **Build the practice agent fresh and disposable. Don't pull in your old code** — if you're curious, your past experiments are archived for reference, but this week is about feeling the chassis, not reviving anything. Throwaway, then give it away.

## Tools today

OpenClaw (primary), Claude Agent SDK + Codex (comparison harnesses), a chat channel (WhatsApp or Telegram), a Vapi key (for the bonus).

## The 8-hour shape

- **Hour 1 — Recon.** Skim openclaw.ai + docs.openclaw.ai. Build fresh and disposable — skip mining any old code this week.
- **Hours 2–4 — Lab A: stand up OpenClaw.**
- **Hour 5 — Lab B: scaffold the Agent SDK alternative.**
- **Hours 6–7 — Lab C: give the chassis one narrow real job.**
- **Hour 8 — Lab D: chassis decision draft + log.**

## Lab A — Stand up OpenClaw (throwaway)

Install OpenClaw (npm-installable, built to be hackable), connect it to WhatsApp or Telegram per its quickstart, and drive it from a chat app. Explore its architecture deliberately: how it defines skills, how its integrations work, where memory lives, how it decides actions. Treat the first hour of using it as architecture study.

**Acceptance criteria:** OpenClaw responds to you from a chat channel; `labs/openclaw/notes.md` maps its skills / memory / integration model in your words.

## Lab B — Agent SDK + Codex alternatives (throwaway, comparison)

Scaffold a minimal agent on the **Claude Agent SDK**, and separately drive a quick task through **Codex** (the harness Jerry runs on), each doing roughly what OpenClaw's quickstart did. You're not finishing them — you're feeling the difference: control vs. convenience, how memory/tools are wired, how much you'd build yourself.

**Acceptance criteria:** a running SDK skeleton in `labs/agent_sdk/`, a Codex run noted, + a three-way head-to-head (control, speed-to-value, which you'd pick for a real build) in `labs/openclaw/notes.md`.

## Lab C — One narrow job (throwaway)

Following the "narrow first" discipline (Vaibhav's Jerry was a content-writer before an executive-assistant), give the chassis **one** small job using its existing integrations. Good fit: a meeting/second-brain summarizer or email triage, on safe/practice data. Build it interactively, correct it live, get it working for *one* case — then it's a demo, not a product.

**Acceptance criteria:** the chassis does one job end-to-end on safe input; documented in `labs/openclaw/first_job.md`. **Shareable artifact:** a screen-recording or transcript of it working + the one-line story.

## Lab D — Chassis learning note (feeds Day 7)

Write what you learned: OpenClaw vs. Claude Agent SDK vs. Codex vs. custom — which you'd reach for *when you build for real*, and why, from having used all three. A learning note, not a commitment.

**Acceptance criteria:** `labs/chassis_notes.md`.

## Bonus Lab — let the agent build its own tool (the Vapi calling trick)

Recreate the Session-4 move you loved: hand **Codex** (or your chassis) a **Vapi API key + a link to Vapi's API docs** and ask it to *build itself* a small tool that places an outbound call and returns a transcript — then freeze that into a named skill ("call me and ask X"). Test it: have it call your own phone, ask "what's your one priority today?", and return the transcript (~$0.6/call). This is the agent vibe-coding a tool *for itself*, then reusing it as a skill — the single coolest pattern from the session.

**Acceptance criteria:** the agent built its own calling tool and used it once on your number; recording/transcript + the one-line story in `labs/openclaw/agent_built_tool.md`. Throwaway, then give it away.

## Done when

- [ ] OpenClaw is running and reachable from a chat app.
- [ ] An Agent SDK skeleton runs + a Codex run done, for comparison.
- [ ] The chassis does one narrow job on safe data.
- [ ] `labs/openclaw/` + `labs/agent_sdk/` + `labs/chassis_notes.md` exist.
- [ ] (Bonus) the agent built and used its own calling tool.
- [ ] Shareable artifact + one-line story captured.
- [ ] One-line log: `Day 5 — chassis up, one job working, three-way comparison made.`

**Feeds your learning:** Day 6 layers memory, skills, and a decision loop onto this same disposable agent — to feel how a full personal agent fits together, then give it away.
