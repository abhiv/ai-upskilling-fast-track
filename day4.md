# Day 4 — Thu 25 Jun · Automation, Cloud (n8n) & Voice

**Theme:** unattended automation + voice, plus a light sweep of multimodal so you've *touched* everything. *Explore + practice.*

Two genuinely-useful new things (cloud-hosted 24/7 agents, voice agents) and one breadth sweep (image/video/audio gen — awareness only, engineer's cut). By end of day you'll have run an agent that survives you closing your laptop, shipped one voice interaction, and know where each media tool wins.

## Why this matters for you specifically

You already pushed back on the n8n "your laptop turns off" premise — your Mac Studio never sleeps. So the real question today isn't "do I need cloud," it's "which of n8n's actual guarantees (supervised restart, isolation from my main machine, remote reachability) do I lack right now." Answer that hands-on so Day 7's hosting decision is grounded. Whisper matters beyond today: it's the load-bearing piece that turns your 100+ workshop recordings into Sakshi later.

## Tools to explore today

Automation: n8n (cloud or self-host), Make/Zapier (quick look). Voice/audio: Vapi or Retell, ElevenLabs, Whisper, Fireflies.ai (meeting notes). Productivity: Happenstance AI (people search). Multimodal (light): one video model (Veo/Kling/Runway), one image model (Midjourney/Flux/Imagen/GPT Image), Suno.

## The 8-hour shape

- **Hours 1–3 — Lab A: a real n8n cloud agent.**
- **Hours 4–5 — Lab B: a Vapi voice skill.**
- **Hour 6 — Lab C: Whisper transcription.**
- **Hour 7 — Lab D: multimodal sweep (light).**
- **Hour 8 — Lab E: hosting note + 10-min quick tries (Fireflies, Happenstance) + log.**

## Lab A — Real n8n cloud agent (practice)

Build a *non-toy* agent in n8n connecting two tools you actually use (e.g. an RSS/news source → summarize via an LLM node → post to Slack/email; or a webhook → process → Notion). Deploy it to n8n cloud (or self-host) and confirm it runs on a schedule with your machine irrelevant. Note what n8n decides for you that you'd normally control in code: auth/credential handling, retries/error behavior, state between steps, concurrency.

**Acceptance criteria:** a running scheduled n8n workflow + `labs/n8n_notes.md` listing the 4 things the no-code layer abstracts and whether each is a gap or a win.

## Lab B — Vapi voice skill (practice)

Build one inbound or outbound voice agent in Vapi (or Retell) — e.g. a simple "call and read me my day" or an FAQ answerer. You're after the mechanics (telephony, webhook, prompt, latency), not a product.

**Acceptance criteria:** one working voice interaction + 3-line note on where a voice surface would genuinely fit Agastya (and where it wouldn't).

## Lab C — Whisper transcription (practice → feeds Sakshi)

Run Whisper over one real audio file — ideally a short clip of one of your own workshops or a podcast. Check transcript quality, especially names/terms. This is the exact pipeline that later seeds Sakshi. **You already have a working setup: `~/work/whisper_env`** (a Python venv with `openai-whisper` + torch, built Nov 2024 — the `whisper` CLI is in its `bin/`). Activate it and reuse it rather than reinstalling: `source ~/work/whisper_env/bin/activate && whisper your_audio.mp3 --model small`.

**Acceptance criteria:** one clean transcript in `labs/whisper/` + a note on accent/term error rate and any cleanup needed.

## Lab D — Multimodal sweep (explore, light)

Generate one thing in each modality just to know the tools: one short video (Veo/Kling/Runway), one image (Midjourney/Flux/Imagen/GPT Image), one audio/music clip (Suno). Engineer's cut — this is awareness for "when vellbeing marketing needs it," not a skill to build now.

**Acceptance criteria:** `labs/multimodal_sweep.md` — one line per tool: what it's best at, rough cost, when I'd reach for it.

## Lab E — Hosting reality note (practice → feeds Day 7)

Given what n8n actually gave you in Lab A, write down which always-on guarantees you currently lack on your Mac Studio (supervised restart? isolation? remote reachability independent of home internet?). This directly informs whether Agastya runs on n8n, Railway/Fly, or your own box.

**Acceptance criteria:** `labs/hosting_gaps.md` — the specific gaps, not the borrowed "laptop turns off" premise.

**Quick tries (10 min each):** point **Fireflies.ai** at one meeting/recording for auto-notes, and run one **Happenstance AI** people-search across your network. Just enough to know what they do — one line each in `labs/quick_tries.md`.

## Done when

- [ ] An n8n agent runs in the cloud/scheduled, machine-independent.
- [ ] One Vapi/Retell voice interaction shipped.
- [ ] One Whisper transcript produced and quality-assessed.
- [ ] One gen in each of video/image/audio.
- [ ] `labs/n8n_notes.md`, `labs/whisper/`, `labs/multimodal_sweep.md`, `labs/hosting_gaps.md` written.
- [ ] One-line log: `Day 4 — cloud agent + voice shipped, media tools surveyed.`

**Carries forward:** hosting_gaps → Day 7 hosting leaning; Whisper → the workshop-ingestion path, later; voice note → where a voice surface would fit.
