# AI Setup

The native game needs a language model. It voices the residents and the historical
thinkers, and it reviews your workshop steps. You can open **AI setup** from the title
screen, from settings, or from your laptop.

## Choosing a provider

| Option | Cost | Notes |
|---|---|---|
| **Ollama** (local) | No API fee | Needs a capable machine and a downloaded chat model. Default endpoint: `http://localhost:11434/v1`. Enter the exact installed model ID. |
| **Groq free tier** | Free, rate-limited | Hosted. Quotas vary. |
| **OpenRouter free models** | Free, rate-limited | Pick a **specific** model ID. Random routers like `openrouter/free` can't hold a qualification. |
| Any **OpenAI-compatible** endpoint | Your plan | Needs an HTTPS chat-completions URL, a model ID and a key |

## Connect & benchmark

Every setup has to qualify before you can play. **Connect & benchmark** sends three
small synthetic tasks, which score:

- **source grounding**: using only the supplied notes, with correct `[B…]` markers;
- **period and evidence rules**: no knowledge from after the era, and no invented
  quotations or page numbers;
- **gameplay planning**.

To pass, the model needs **80/100 overall, 75 on each task, and every critical rule
correct**. The screen lists any failed checks and the response time. If the benchmark
fails because of a rate limit, an authentication error or a network error, that says
nothing about how good the model is. Retry, or switch providers.

You have to qualify again after changing the setup or restarting the launcher. The
last report is kept for reference, but it doesn't count as a pass. The server refuses
gameplay from an unqualified setup, even through the API. Reading saved data and saving
manuscripts still work.

## Keys and privacy

- Keys you type into the game stay in the launcher's memory. They are never written to
  saves and never sent to the game window.
- Instead of typing a key, you can set `LAMPLIGHT_AI_KEY` in `.env`.
- `--hyper` (or `LAMPLIGHT_AUTO_HYPER=1`) preloads the `AW_API_KEY` / `AW_BASE_URL` /
  `AW_MODEL_*` provider from `.env`. It makes no requests until you start the benchmark.
- A request only contains its prompt and the authorised source excerpts. Manuscripts
  are never sent automatically.
- Responses have limits on size and time, redirects are not followed, and an error
  never damages an existing document.

## AI usage

The footer and the **AI usage** screen show local counts of requests, successes,
failures, response times and tokens, plus the last 20 requests (model, time, latency).
Tokens reported by the provider and tokens estimated from text length are shown
separately. These totals are local. They are **not your account balance** and
not an invoice. The usage log never records keys, prompts or anything you wrote.

## Comparing models

`bench_lamplight.py` is the only command in the project that makes live AI calls, and
it only runs when you start it:

```bash
python bench_lamplight.py --models MODEL_A MODEL_B --repeat 2
```

It uses the game's own scorer and transport, a fixed seed, and no retries. It saves
tasks, raw replies, timings and scores under `output/lamplight-bench-*/`. The sample is
small, so it shows how well a model fits the game. It is not a general ranking of models.
