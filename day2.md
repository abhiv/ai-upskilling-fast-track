# Day 2 — Tue 23 Jun · Context & Connections (RAG + MCP)

**Theme:** the half of Level 2 that becomes Agastya's moat. *Explore + practice.*

This is the day that pays off most for the product. RAG is how Agastya will eventually know your teachings (Sakshi); MCP is how it takes action. You've *watched* MCP demos but never configured a server yourself — today you fix that, and you close your own stated skill gap: chaining several connectors into one workflow.

## Why this matters for you specifically

Two concrete gaps from your own notes: (1) you flagged that Agastya should be an MCP *host* from day one so it inherits the whole connector ecosystem instead of you hand-building integrations — today you feel what that actually takes; (2) you said "he uses multiple connectors to create a workflow on Claude. I need to learn that." That exact chaining is Lab C.

## Tools to set up today

RAG: Claude Projects, NotebookLM, (optional) Supabase + pgvector. Research stack: Perplexity Deep Research, Genspark, Gamma. Data: Superjoin (Google Sheets sidebar). MCP: Claude Desktop connectors, MCP servers (filesystem, Gmail, Slack, or GitHub — pick 2–3), optionally Goose as an alternate host.

## The 8-hour shape

- **Hour 1 — RAG state of the art.** Read the L2 RAG page. Key 2026 rule: try long-context first (Opus 4.8's 1M default often beats RAG under ~750 pages), fall back to a vector DB only when you must.
- **Hour 2 — Lab A: chat with my docs (Claude Projects).**
- **Hours 3–4 — Lab B: wire MCP servers by hand.**
- **Hour 5 — Lab C: chain connectors into one workflow.**
- **Hour 6 — Lab D: the research stack (NotebookLM ⭐ + Perplexity + Genspark + Gamma).**
- **Hour 7 — Lab E: Superjoin data-analysis (the ACR demo).**
- **Hour 8 — tidy + log.**

## Lab A — Chat with my docs (practice, previews Sakshi)

Take a safe corpus (your own resume + a few public PDFs, or 5 of your workshop notes if you're comfortable — your data, your call). Build a Claude Project over it and ask it real cross-document questions. Then try the same with NotebookLM and compare citation quality. Note where long-context-first would've been simpler than a vector DB.

**Acceptance criteria:** `labs/rag_notes.md` — corpus used, 3 questions asked, Claude Projects vs NotebookLM verdict, when you'd reach for pgvector.

## Lab B — Wire MCP servers by hand (practice → carries forward)

Configure **2–3 MCP servers yourself** in Claude Desktop / Claude Code (filesystem is the easiest first; then Gmail or Slack via OAuth). Confirm Claude can actually read/act through them. This is the "watched → built" conversion.

**Acceptance criteria:** screenshots or a config snippet in `labs/mcp/` + `labs/mcp/README.md` listing what each server can do and one real action you triggered through it.

## Lab C — Connector chaining (closes your named gap)

In one Claude conversation, chain at least two connectors so output flows between them with no manual relay — e.g. *read a file (filesystem) → draft a summary → create a Gmail draft*, or *search GitHub issues → summarize → post to Slack*. The point is the single self-contained workflow, not the individual calls.

**Acceptance criteria:** `labs/connector_chain.md` — the chain you ran, written as a reusable recipe (this becomes an Agastya skill pattern later).

## Lab D — The research stack (practice) ⭐

The aggregation pattern you flagged as "terrific": run a query in **Perplexity Deep Research**, paste the output into **NotebookLM** as a note, hit **"convert to source,"** and let NotebookLM synthesize across it + one other source with citations. Then try the same research brief in **Genspark** (AI Sheets/Documents) and generate a quick deck from the findings in **Gamma** — so you've felt all four research tools and know which to reach for. Use a safe/public topic.

**Acceptance criteria:** one NotebookLM notebook with ≥2 converted sources + a synthesized answer; one Genspark run; one Gamma doc/deck. Quick verdict line in `labs/research_stack.md` on which tool wins for what.

## Lab E — Superjoin data-analysis, the ACR demo (practice)

Drop a public dataset into Google Sheets, open **Superjoin**'s AI sidebar, and run the ACR shape from Session 3 (Ask clarifying questions → Check the data → Recommend). Feel how an in-spreadsheet agent does structured analysis.

**Acceptance criteria:** one Superjoin analysis on a safe dataset; 3-line note in `labs/research_stack.md` on where you'd actually use it.

## Done when

- [ ] You configured ≥2 MCP servers yourself and triggered a real action through each.
- [ ] One chained-connector workflow runs end-to-end with no manual relay.
- [ ] Research stack touched: NotebookLM convert-to-source, Perplexity Deep Research, Genspark, Gamma.
- [ ] One Superjoin analysis run.
- [ ] `labs/rag_notes.md`, `labs/mcp/README.md`, `labs/connector_chain.md`, `labs/research_stack.md` written.
- [ ] One-line log: `Day 2 — MCP wired, connectors chained, research stack felt.`

**Carries forward:** MCP-host skill → Days 5–6 practice agent + decision loop. Connector-chain recipe → a reusable pattern. RAG verdict → notes for ingesting your workshops, later.
