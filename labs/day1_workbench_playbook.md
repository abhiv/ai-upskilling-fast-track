# Day 1 Workbench Playbook

Date: 2026-06-22

Use this as the hands-on setup path before running the model bakeoff.

## 1. Local Models: Ollama

Already installed and verified:

```bash
ollama --version
ollama list
ollama run llama3.2:3b "Give me a 5-bullet checklist for testing a local model workbench."
```

Play around:

```bash
ollama run llama3.2:3b
```

Inside the chat, try:

```text
Design a narrow AI agent for triaging workshop follow-ups using only synthetic data.
```

Success looks like: you can get a useful answer without any browser or cloud model involved.

## 2. Jan

Open it:

```bash
open -a Jan
```

What to do:

- Download or connect a small local model.
- Ask the same synthetic workshop-follow-up prompt.
- Check whether Jan exposes a local OpenAI-compatible endpoint.

Success looks like: you know whether Jan feels better or worse than direct Ollama for local chat.

## 3. LM Studio

Open it:

```bash
open -a "LM Studio"
```

What to do:

- Search for one small model that fits your machine comfortably.
- Download/load it.
- Start its local server if the UI offers that path.
- Run the same synthetic workshop-follow-up prompt.

Success looks like: you understand the LM Studio flow for finding, downloading, loading, and serving models.

## 4. AnythingLLM

Open it:

```bash
open -a AnythingLLM
```

What to do:

- Create a test workspace.
- Add one safe/public document or a tiny markdown note.
- Connect it to a local provider if offered, or use a cloud provider if you prefer.
- Ask a question grounded in that document.

Success looks like: you have felt the local-docs/chat workflow and know when it would be useful.

## 5. BoltAI 2

Open it:

```bash
open -a "BoltAI 2"
```

Accounts/API keys to set up:

- OpenAI key, if you want ChatGPT models inside BoltAI.
- Anthropic key, if you want Claude models inside BoltAI.
- Google/Gemini key, if available.
- OpenRouter key for model routing and DeepSeek access.

What to do:

- Add at least one provider key.
- Create one saved prompt called `Day 1 Bakeoff`.
- Run a short test prompt from BoltAI.

Success looks like: at least one cloud model is reachable from BoltAI.

## 6. OpenRouter

Register/login:

```text
https://openrouter.ai/
```

What to do:

- Create an API key.
- Add a small amount of credits if required.
- Confirm DeepSeek access from the model list.
- Add the key to BoltAI, or keep it ready for a direct API test later.

Success looks like: you can route to at least one non-default model, ideally DeepSeek.

## 7. Vercel CLI

Already installed:

```bash
vercel --version
```

Login:

```bash
vercel login
```

Success looks like: the CLI confirms your account and is ready to deploy the Day 1 throwaway app.

## 8. Wispr Flow

Open it:

```bash
open -a "Wispr Flow"
```

What to do:

- Complete account/login if required.
- Grant microphone/accessibility permissions if macOS asks.
- Dictate a short paragraph into any text field.

Success looks like: you can speak a rough thought and get usable text back.

## 9. Browser Accounts For Bakeoff

Confirm you can access:

- Claude
- ChatGPT
- Gemini
- Perplexity

Use the same bakeoff prompt in each. Keep the answers in the tool UIs until you are ready to score them in `labs/model_bakeoff.md`.

## 10. Ready For Lab A

You are ready to run the model bakeoff when:

- Ollama or another local model gives a response.
- BoltAI can reach at least one cloud provider.
- OpenRouter is available or intentionally deferred.
- Vercel CLI is logged in.
- You have chosen the one bakeoff prompt.

