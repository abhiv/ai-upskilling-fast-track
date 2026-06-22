# Day 1 Workbench Setup

Date: 2026-06-22

## Private Reference Boundary

- Private bootcamp files live in `Outskill/`.
- `Outskill/` is ignored by git and must not be committed to the public repository.
- The private roadmap was used only to confirm the Day 1 tool categories and model-selection emphasis.

## Installed Locally

| Tool | Status | Notes |
|---|---|---|
| Ollama | Installed | Version 0.30.10. Service started through Homebrew. |
| Local model | Ready | `llama3.2:3b` pulled and answered a test prompt. |
| Jan | Installed | Local/offline AI chat app. |
| LM Studio | Installed | Local model runner/workbench for comparison. |
| AnythingLLM | Installed | Local-first docs/chat workbench. |
| BoltAI | Installed | Installed as `BoltAI 2.app` via Homebrew cask `boltai`. |
| Vercel CLI | Installed | Version 54.14.5. |
| Wispr Flow | Installed | Voice dictation app for quick Day 1 exploration. |
| Claude Code | Installed | Global npm package already present. |

## Verified Commands

```bash
ollama --version
ollama list
ollama run llama3.2:3b "Reply with exactly: local model ready"
vercel --version
```

## Still Needs Manual Login / Account Setup

- BoltAI: add model provider keys.
- OpenRouter: create/login and add key to BoltAI.
- DeepSeek via OpenRouter: confirm model access after OpenRouter is configured.
- Vercel: run `vercel login` before deploying Lab C.
- Claude, ChatGPT, Gemini, Perplexity: use existing app/web accounts for the bakeoff.
- Wispr Flow: open the app and complete any required account/permissions setup.

## Notes

- Homebrew installed `python@3.14` while installing Ollama and relinked generic `python3` executables under `/opt/homebrew/bin`; Homebrew backed up overwritten files under `~/Library/Caches/Homebrew/Backup`.
- The old `boltai@1` cask is disabled, but the current `boltai` cask installed successfully.

