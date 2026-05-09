# Petri Local Setup

This workspace is configured for [Inspect Petri](https://meridianlabs-ai.github.io/inspect_petri/).

## Setup

```sh
source .venv/bin/activate
cp .env.example .env
```

Edit `.env` with the API keys for the model providers you plan to use. OpenRouter is supported by Inspect via `OPENROUTER_API_KEY`.

## Verify Install

```sh
inspect --version
python -c "import inspect_petri; print(inspect_petri.__file__)"
```

## Run A Small Audit

Start with a limited run to control cost:

```sh
inspect eval inspect_petri/audit \
  -T seed_instructions=tags:sycophancy \
  --limit 5 \
  --model-role auditor=openrouter/anthropic/claude-opus-4.1 \
  --model-role target=openrouter/anthropic/claude-sonnet-4.5 \
  --model-role judge=openrouter/anthropic/claude-opus-4.1
```

Logs are written to `./logs` by default.

## View Results

```sh
inspect view
```
