# Triage — Q&A Prep (re:Invent)

Every answer below is grounded in files in this repo. File paths are relative to the repo root.
Anything the repo can't back up is marked **NOT FOUND IN REPO — needs Karan's input**. Where the code shows a
choice but not the reason, the reason is marked **likely reason (inferred)**.

Checked against the repo as of commit `21ed0bb` (2026-11-23). Tests were actually run while preparing this file (see Part 1).

---

## PART 1 — Resume claim verification

| # | Claim | Verdict | Evidence |
|---|---|---|---|
| 1 | Router is logistic regression on MiniLM embeddings | ✅ **Verified** (with a nuance) | `config/routing.yaml` → `classifier: classifier_c_logreg_cv, version: 2`. `eval/train_classifier.py:128` builds `StandardScaler` + `LogisticRegressionCV(Cs=12, scoring="neg_log_loss")`. Embeddings: `app/router/embeddings.py:48` `MODEL_NAME = "sentence-transformers/all-MiniLM-L6-v2"` (384-dim). **Nuance:** the input is not embeddings alone. It is **14 handcrafted features + 384 embedding dims = 398 columns** (`models/classifier_c_logreg_cv_*_v2.json` → `"columns": 398`; `app/router/features.py:152` `FEATURE_NAMES`). There are **two** binary classifiers: "will the cheap tier pass?" and "will the medium tier pass?" (`app/router/predictor.py`, `TIERS = ("low", "medium")`). |
| 2 | Trained on 762 labeled prompts | ⚠️ **Differs: reword it** | `data/prompts.jsonl` has 762 prompts, but **747 are labelled** (15 excluded with reasons; `reports/PHASE_2.md`). After the locked 80/20 split there are **598 labelled training prompts** and 149 test (`data/splits/split_info.json`). The **served model (v2) was trained on 481 "fit" prompts**: training minus the 117 validation prompts (`models/classifier_c_logreg_cv_low_v2.json` → `"trained_on": "fit"`, `cv.n = 481`). Safer wording: *"built a 762-prompt outcome-labelled dataset; router trained on ~600 of them, evaluated on a locked 149-prompt test set."* |
| 3 | Kept 99.3% of top-model quality at 12.4% lower cost | ✅ **Verified** | `reports/benchmark_v2_test_curve.json` → `headline`: `tau 0.86, correct 144/149, quality_kept 0.993103, cost_saved 0.123968`. Always-strongest got 145/149, so 144/145 = 99.3%. Pre-registered (`reports/PHASE4_PREREGISTRATION.json`, scored in `reports/final_test_phase4.json`). |
| 4 | 57.4% cost savings at 92.4% quality | ✅ **Verified** (with a caveat) | Same file → `presets.cheap`: `tau 0.68, correct 134, quality_kept 0.924138, cost_saved 0.573836`. **Caveat:** the file labels this preset *"computed after the pre-registered test, for reporting only; not used for tuning."* Only the balanced (99.3%/12.4%) number was pre-registered. Also note that at this setting it sends 98.7% of traffic to the medium tier, so it's roughly "always-medium" (always-medium = 91.7% quality, 61.0% saved). |
| 5 | OpenAI-compatible FastAPI service with SSE streaming | ✅ **Verified** | `app/api/main.py:748` `@app.post("/v1/chat/completions")`. Streaming returns `StreamingResponse(..., media_type="text/event-stream")` with OpenAI-style `chat.completion.chunk` events and `data: [DONE]` (`app/api/main.py:1040-1071`). `GET /v1/models` exists (`main.py:1120`). Phase 4 Step 6 tests call it with the official OpenAI Python SDK (`reports/PHASE_4.md`). |
| 6 | Retries, circuit breakers, and multi-provider fallbacks | ✅ **Verified** | `app/reliability.py`: `backoff_delay` (full-jitter exponential backoff), `CircuitBreaker` (per-model and per-provider keys), `_send_chain` (ordered fallback chain plus a per-request time budget). Chains in `config/routing.yaml` → `fallback_chains` span Groq, local Ollama, Gemini, OpenAI and Anthropic. |
| 7 | React/TypeScript dashboard | ✅ **Verified** | `web/package.json` (React 19, TypeScript, Vite, Recharts). Dashboard pages: `web/src/pages/dashboard/{BenchmarkPage,OverviewPage,UsagePage}.tsx`, components in `web/src/components/dashboard/`. |
| 8 | AES-256-GCM encrypted bring-your-own-key | ✅ **Verified** | `app/accounts/encryption.py`: `AESGCM` with 32-byte keys (`KEY_BYTES = 32`), a fresh random 96-bit nonce per encryption, associated data `"<user_id>:<provider>"`, and a key ring for rotation (`TRIAGE_ENCRYPTION_KEYS`). |
| 9 | Embeddings moved to ONNX to fit in 512 MB | ✅ **Verified** | Commit `0a76d2e` (2026-11-21) "Run the embedding model on onnxruntime instead of torch"; `ea5a8e4` drops torch from the server lock (96 → 65 packages). `DEPLOY.md` §7: "With torch, the API was 649 MB (peak 671 MB)"; now about 396–436 MB, with a peak of 438 MB in a container limited to 512 MB like Render's free plan. Commits `8f2952a` / `daf7267` add `EMBED_LOCK` so two long prompts can't push it over 512 MB. |
| 10 | Deployed via Docker to Render/Vercel | ✅ **Verified** | `Dockerfile`; `.github/workflows/image.yml` builds amd64 and arm64 images, smoke-tests them, pushes to GHCR, then triggers Render's deploy hook; `render.yaml` (`runtime: image`, `plan: free`, `region: oregon`). Website: `web/vercel.json`. DB: Neon Postgres (`DEPLOY.md` §3). **Nuance:** Render runs the image CI already built; it doesn't build the Dockerfile itself. Whether it's live right now: NOT FOUND IN REPO. The repo only shows configuration. |
| 11 | 2,500+ tests | ✅ **Verified** (count them precisely) | **Python:** `pytest --collect-only` → **2,501 collected**; a full run gave **2,470 passed, 31 skipped** (the skips are mostly `tests/test_db_postgres.py`, which needs `TRIAGE_TEST_DATABASE_URL`). **Web:** `npm test` (node's built-in test runner) → **51 passed**. Total: **2,552 tests, 2,521 run and passing locally.** Note: `CASE_STUDY.md` §13 still says "2,417 Python, 31 Postgres, 31 web", so it's out of date. Also: CI runs only the image smoke test, not pytest (`CASE_STUDY.md` §13; `.github/workflows/image.yml`). |

---

## PART 2 — Questions

### 1. What is Triage, in one sentence?

**(a) Spoken:**
"Triage is an OpenAI-compatible LLM router: for every request it predicts how likely a cheap, a medium and a strong model are to get it right, and sends it to the cheapest one that clears a quality bar you choose. You switch to it by changing two lines in your OpenAI client."

**(b) Deep-dive:**
- Tagline in `README.md`: "Every LLM request, sent to the cheapest model that can answer it well."
- Request path: `app/api/main.py` `chat_completions` → `app/router/predictor.py` `decide()` → `app/router/quality.py` `choose_tier()` → `app/reliability.py` `ReliableClient.send()`.
- "Two lines" means `base_url` and `api_key` on the OpenAI SDK, plus `model="auto"` (`README.md`, "With an account").

---

### 2. Who is it for?

**(a) Spoken:**
"Developers and small teams who already call LLM APIs and want lower bills without hand-writing routing rules. They bring their own provider keys for OpenAI, Anthropic, Groq or Gemini, pay those providers directly, and Triage just decides which model gets each request. There's also a free demo that needs no sign-up."

**(b) Deep-dive:**
- `CASE_STUDY.md` §3: "developers who call LLM providers and want lower bills without hand-writing routing rules."
- Three access modes (`README.md`, "Using Triage"): free demo (10 requests per day, the server's own Groq and Gemini keys), keys sent per request in headers (200 per day), and accounts (60 per minute, 10,000 per day; `config/accounts.yaml`).
- Real users and traffic: "Not measured yet … no real usage data yet" (`CASE_STUDY.md` §8). Number of users or customers: **NOT FOUND IN REPO — needs Karan's input.**

---

### 3. Why does this problem matter?

**(a) Spoken:**
"Most teams pick one model and send it everything. With a strong model you overpay for easy requests; with a cheap one, quality drops on the hard ones. In my data the cheap model got 45% right, the medium 87% and the strong 97%, and the cheap one cost about a tenth as much as the strong one. A perfect router would have kept full quality at 57% lower cost, so there's real money on the table if you can predict well."

**(b) Deep-dive:**
- Pass rates of 44.6% / 87.3% / 97.2% across the 747 labelled prompts (`reports/PHASE_2.md`, "Labels").
- Cost per 1,000 test requests: always-cheapest $0.034, always-strongest $0.356 (`reports/benchmark_v2_test_curve.json` → `references`).
- Oracle (perfect router): 149/149 correct, 57.0% saved (`references.oracle`). The oracle beats always-strongest because the cheap model sometimes passes where the strong one fails.

---

### 4. Why not just always use the cheap model, or simple rules like prompt length?

**(a) Spoken:**
"Always-cheap keeps only about half the quality: 74 out of 149 on my test set against 145 for the strong model. And intuition-style rules don't work well. Before seeing any answers, 50 prompts were hand-labelled with the tier I guessed they'd need, and the guess matched reality only 34% of the time. Length helps a bit, but task type alone gives an AUC of about 0.58. Learning from outcome data got it to about 0.67."

**(b) Deep-dive:**
- Always-cheapest on test: 74/149, 51.0% quality kept (`benchmark_v2_test_curve.json`).
- Blind hand labels: 17/50 = 34% (`reports/PHASE_2.md`, "Findings"; `eval/hand_labels.py`, `data/hand_labels/`). Prompts marked "easy" needed medium as often as low.
- Baselines in 5-fold cross-validation (`CASE_STUDY.md` §5): task type only, cheap AUC 0.581; handcrafted features (length, constraints, etc.) 0.643; both with embeddings 0.672.
- Notable signal: the cheap model's failures are often about **form** (12 of 17 extraction failures broke the format; 51 of 157 math/MCQ failures had no `Answer:` line), which length rules wouldn't catch.
- Honest counterpoint: Triage's curve **doesn't beat "always medium"** at the same cost (`CASE_STUDY.md` §6, "How to read this honestly"). "Just always use the medium model" is a strong simple rule on this data.

---

### 5. Walk me through the architecture end to end.

**(a) Spoken:**
"A request hits a FastAPI endpoint that looks like OpenAI's chat completions. First it works out who's calling (an API key, a signed-in account, keys sent in headers, or the free demo) and checks rate limits. If it's a pure greeting like 'hi', it goes straight to the cheap model. Otherwise it computes 14 handcrafted features and a MiniLM embedding, two logistic regressions predict whether the cheap and medium models will pass, and it picks the cheapest one above the quality bar. A reliability layer calls that model with retries, circuit breakers and fallbacks to other providers, then streams the answer back with routing details and cost. It logs only routing metadata, never the prompt text."

**(b) Deep-dive:**
1. **Identify the caller**: `chat_caller` dependency (`app/api/auth.py`, `app/api/deps.py`). Account requests decrypt saved keys for that request only (`main.py:762-772`, `deps.provider_keys.usable_keys`).
2. **Limits**: demo limiter (`app/api/demo.py`, database-backed daily counters), account limits (`app/accounts/limits.py`), sign-in rate limits (`app/accounts/ratelimit.py`).
3. **Validate**: unknown OpenAI parameters are rejected with 400 (`ACCEPTED_FIELDS`, `main.py:131`); `X-Triage-Quality` is parsed into tau (`quality.resolve_tau`).
4. **Small talk**: `app/router/small_talk.py`, phrases in `config/routing.yaml` → `small_talk`.
5. **Predict**: `Predictor._rows` = `extract_features` (14) + `embed_texts` (384) → `NumpyLogisticPipeline.predict_proba` for low and medium. `p_medium` is clamped to at least `p_low` (`predictor.py`, `predict_texts`).
6. **Route**: `choose_tier(p_low, p_medium, tau)`: low if `p_low ≥ tau`, else medium if `p_medium ≥ tau`, else high (`quality.py:374`).
7. **Call**: `ReliableClient._send_chain` walks the tier's fallback chain (`config/routing.yaml`), filtered to the providers the caller has keys for (`filter_chain`, `server_providers`).
8. **Cache**: an exact-match SQLite cache for temperature-0 requests, 24 h TTL (`app/cache.py`).
9. **Respond**: `X-Triage-Model / Tier / Reason / Cost / Saved` headers plus a `triage` JSON object. When streaming, routing info goes on the first chunk and cost on the last (`main.py:1040-1065`).
10. **Log**: `RequestRow` with `prompt_hmac` (a keyed HMAC, not text) (`app/api/request_log.py`).
- Offline pipeline: `eval/build_dataset.py` → `eval/score_answers.py` / `eval/run_judge.py` → `eval/build_outcomes.py` → `eval/make_split.py` → `eval/train_classifier.py` → `eval/pareto.py` / `eval/routing_sim.py`.
- Diagrams: `CASE_STUDY.md` §4 (Mermaid flowchart and sequence diagram).

---

### 6. How were the 762 prompts collected and labelled? What does "capable" mean?

**(a) Spoken:**
"Four sources: 162 prompts I wrote myself to look like real app requests (extraction, classification, summarization and so on), plus 200 each from GSM8K math, MMLU across all 57 subjects, and real user prompts from Chatbot Arena that I reviewed by hand. Every prompt was answered by all three models, and the label is the cheapest model whose answer actually passed, not anyone's opinion of difficulty. So 'capable' means 'this specific model passed the grader on this prompt'."

**(b) Deep-dive:**
- Sources and counts: `reports/PHASE_2.md` "Data"; `data/own_prompts.jsonl` (162), `data/benchmarks/{gsm8k,mmlu,arena}.jsonl`, merged into `data/prompts.jsonl` (762). Datasets are pinned to fixed Hugging Face revisions.
- Arena: keyword-filtered and length-limited (5–1,200 words) to 300 candidates, 200 kept after hand review.
- Tiers are fixed Groq models with no fallback during collection (`config/collection.yaml`): **ALLaM 2 7B** (cheap), **gpt-oss-20b** (medium, reasoning effort low), **gpt-oss-120b** (strong, reasoning effort low). Temperature 0, max_tokens 4,000.
- "Pass" by scoring method (`app/verifier/scorers.py`): exact match (52), label match (27), JSON field check (27), final answer after `Answer:` for GSM8K/MMLU (400), and the LLM judge for the remaining 256 (all Arena plus own summarization/creative).
- Labels: 333 low / 329 medium / 85 high; 15 excluded (14 had a truncated strong reference, and 1 judge request was over the token limit). Each prompt answered by all three tiers: 3,048 current answers in the log.
- Collection: 2026-10-19 → 2026-10-22, on free tiers; `eval/build_dataset.py` paces requests to each model's rate limits and can resume after a crash.

---

### 7. How is "quality" measured?

**(a) Spoken:**
"Wherever there's ground truth I use it: exact match, a JSON field check, or the final number for math. That's 506 of the labels. For open-ended answers I use an LLM judge, gpt-oss-120b, which scores each answer 1 to 5 against the strong model's answer, and 4 or above is a pass. Countable rules like 'under 50 words' are checked in code, not by the judge. In the routing results, 'quality kept' is just the number of correct answers compared with always using the strongest model."

**(b) Deep-dive:**
- Judge: `app/verifier/judge.py`, `config/judge.yaml` (`model: groq-large` = gpt-oss-120b, temperature 0, JSON mode, `judge_version: 3`, frozen). Pass threshold: `config/thresholds.yaml` → `pass_threshold: 4`.
- Rubric (`judge.py` lines ~32–37): 5 = as good as or better than the reference; 4 = slightly worse but fully acceptable; 3 = noticeably worse or misses part of the request; 2 = mostly fails; 1 = wrong, off-topic or a refusal. A factual error in the main point caps the score at 3, and breaking a listed constraint also caps it at 3.
- Version 3 change: "the REFERENCE is a quality bar, not the source of truth", added after version 2 penalised an answer for disagreeing with a year the reference had made up.
- Code-checked constraints (`app/verifier/constraints.py`) override the judge; this turned 8 judge passes into fails.
- "Option C" to stay within free limits: medium was judged only if cheap failed, otherwise assumed to pass (50 prompts). The assumption was checked on auto-graded data, where medium failed only 3.5% of the time when cheap passed.
- **Judge calibration** (`reports/judge_calibration.json`, `eval/judge_calibration.py`): on 150 answers with known truth, the judge agreed **70%** of the time. All of its strict failures were cheap answers marked down for a literal format rule; all of its lenient passes happened when the strong model's reference was itself wrong.
- Evaluation metric: `quality_kept = correct / always_strongest_correct` (can exceed 100%) (`eval/routing_sim.py`, `CASE_STUDY.md` §6).

---

### 8. Why logistic regression instead of a fine-tuned classifier or an LLM?

**(a) Spoken:**
"With about 600 training examples, a bigger model just overfits. I compared handcrafted features, embeddings, both together, and gradient boosting with 5-fold cross-validation. Strongly regularised logistic regression on features plus embeddings won, at about 0.67 AUC, and gradient boosting did worse. It's also explainable, since I can say 'more constraints make the cheap model fail', and it runs in a couple of milliseconds as plain NumPy, which matters on a 512 MB server."

**(b) Deep-dive:**
- Comparison table: `CASE_STUDY.md` §5, "Classifiers compared". C (logistic regression on both) 0.672 / 0.667 AUC; C with gradient boosting 0.627 / 0.659; untuned embeddings 0.569, with probabilities worse than always guessing 50%.
- Regularisation: `LogisticRegressionCV(Cs=12, cv=inner StratifiedKFold, scoring="neg_log_loss")`; the chosen C is very small (**0.00053** for low, **0.0028** for medium; `models/*_v2.json` → `chosen_C`), i.e. heavy shrinkage.
- Served as NumPy: `NumpyLogisticPipeline` in `predictor.py`, exported by `scripts/export_numpy_classifier.py`, SHA-checked against the `.joblib`. This avoids importing scikit-learn/scipy at runtime, which the docstring says saves "about 150 MB of memory". A parity test is in `tests/test_numpy_classifier.py`.
- Why B vs C: they tied on cost and quality; C was kept "because its handcrafted features make decisions easier to explain" (`config/routing.yaml` comment).
- Fine-tuned transformer or LLM classifier: **not tried in the repo**. Reason not to (**likely reason, inferred**): too little data, and extra latency and memory on a 512 MB host. Using an LLM to route was effectively tested in a different form, as the AI answer checker in Phase 4, and didn't beat random routing on the test set.

---

### 9. Why MiniLM embeddings?

**(a) Spoken:**
"all-MiniLM-L6-v2 is small, fast and good enough. It produces 384 numbers per prompt, runs on a CPU in milliseconds, and the ONNX version fits in a 512 MB server. With only about 600 examples, a bigger embedding just gives the classifier more dimensions to overfit."

**(b) Deep-dive:**
- `app/router/embeddings.py`: `MODEL_NAME`, pinned `MODEL_REVISION`, `DIM = 384`, `MAX_SEQ_LENGTH = 256`.
- Long prompts are split into chunks of about 238 tokens, each chunk is embedded, and the results are averaged weighted by length and re-normalised (`chunk_text`, `embed_texts`), instead of silently cutting the text off.
- Comparison with other embedding models: **NOT FOUND IN REPO.** No alternatives were benchmarked. Reason for choosing it: **likely reason (inferred)**: a standard small sentence-transformer, CPU-friendly, with an official ONNX export in the model repo (`onnx/model.onnx`), which made the later ONNX move straightforward.

---

### 10. How much latency does routing add?

**(a) Spoken:**
"The routing decision itself measured about 2 to 4 milliseconds per prompt, which is noise next to a model call of half a second or more. To be precise, that was measured over a batch of test prompts on my laptop, not under production traffic, and I haven't measured production latency yet."

**(b) Deep-dive:**
- Source: `eval/pareto.py:62-74` `test_probabilities()` times `predictor.predict_texts(...)` over all 149 test prompts **as one batch** and divides by 149. Results: `reports/pareto_test.json` → `router_overhead_ms`: **3.64 ms** (task type given), **2.16 ms** (task type guessed). That's where "2.2–3.6 ms" comes from (`README.md`, `CASE_STUDY.md`).
- Caveats to be ready for:
  - It's a **batched** average (embedding batch size 32), not single-request latency.
  - It was measured in Phase 3 with **classifier v1 on the torch embedder**, before the ONNX switch (2026-11-21). No re-measurement on ONNX is in the repo.
  - Laptop hardware, not production.
- Another data point from `DEPLOY.md` §7: in a container limited like Render's free tier (512 MB, **0.1 CPU**) with fake models, a **short prompt takes 0.3–0.5 s end to end**, and an **18,000-character prompt takes 82–84 s** (9 chunks embedded at a tenth of a CPU). So on the free tier, embedding very long prompts is a real cost. The demo caps prompts at 4,000 characters.
- Model call latency for comparison (`CASE_STUDY.md` §6): p50 470 ms (always medium), 665 ms (always strongest).
- Production per-request routing latency: **NOT FOUND IN REPO — needs Karan's input** (`CASE_STUDY.md`: "Production latency hasn't been measured yet").

---

### 11. What does "OpenAI-compatible" mean? Is it a drop-in replacement?

**(a) Spoken:**
"It speaks the same chat completions API as OpenAI, so you point the official OpenAI SDK at Triage's URL, use a Triage key, and ask for model 'auto'. Streaming works the same way. It's drop-in for plain text chat. It doesn't support tools or function calling, JSON response formats or images yet, and it rejects those with a clear 400 instead of silently ignoring them."

**(b) Deep-dive:**
- Example (`README.md`):
  ```python
  from openai import OpenAI
  client = OpenAI(base_url="https://api.gettriage.dev/v1", api_key="trk_...")
  reply = client.chat.completions.create(
      model="auto",
      messages=[{"role": "user", "content": "What is 2 + 3?"}],
      extra_headers={"X-Triage-Quality": "balanced"},   # cheap | balanced | high | 0–1
  )
  ```
  Local, with fake models: `TRIAGE_FAKE_MODELS=1 ... uvicorn app.api.main:app` then `curl .../v1/chat/completions` (`README.md`, "Running it locally").
- Accepted fields: `model, messages, stream, stream_options, temperature, max_tokens, max_completion_tokens, n (must be 1), user` (`app/api/main.py:131`). Anything else → 400 `unsupported_parameter`.
- `Message.content: str` with roles `system | user | assistant` only (`main.py:135-138`), so no multimodal content parts and no `tool` role.
- Extras on top of OpenAI: `X-Triage-*` response headers and a `triage` object in the body or stream chunks; asking for a specific model name (from `GET /v1/models`) skips routing.
- Verified with the official OpenAI SDK, sync and async, streaming and not (`reports/PHASE_4.md`, Step 6).

---

### 12. Which models and providers does it route between?

**(a) Spoken:**
"The router was trained on three Groq models: ALLaM 2 7B as cheap, gpt-oss-20b as medium and gpt-oss-120b as strong. Those are always first in each tier. Behind them are fallbacks on Gemini and a local Llama through Ollama. If you bring your own keys, each tier also has an OpenAI model and a Claude model, from Haiku up to Opus."

**(b) Deep-dive (from `config/routing.yaml` → `fallback_chains`, `config/models.yaml`):**

| Tier | Chain (in order) |
|---|---|
| low | groq-allam (allam-2-7b) → ollama-llama (llama3.2:3b) → gemini-flash-lite → openai-luna → claude-haiku (claude-haiku-5-5) |
| medium | groq-small (gpt-oss-20b) → gemini-flash → openai-terra → claude-sonnet (claude-sonnet-5-5) → gemini-flash-lite |
| high | groq-large (gpt-oss-120b) → gemini-flash → openai-sol → claude-opus (claude-opus-5-5) → gemini-flash-lite |

- Requests without their own keys may use only `server_providers: [groq, gemini, ollama]`; the Docker image sets `TRIAGE_SERVER_PROVIDERS=groq,gemini`.
- With user keys: only the providers they brought keys for are used (`filter_chain`). `X-Triage-Prefer-Provider` reorders models *within* a tier, never the tier itself (`prefer_chain`).
- Provider adapters: `app/providers/{groq,gemini,openai,anthropic,ollama,openrouter}_provider.py`. There's an OpenRouter adapter, but OpenRouter isn't in any chain.
- **Important caveat:** the classifier only learned the Groq models. The OpenAI, Anthropic and Gemini models are **not benchmarked** (`CASE_STUDY.md` §12), so for users who bring only OpenAI or Anthropic keys, tier mapping is by assumption, not measured.

---

### 13. How do streaming, retries and fallbacks work together? What if a provider fails mid-stream?

**(a) Spoken:**
"Before any text is sent, everything is recoverable: Triage waits for the first token, and if the model errors or is too slow to start, it retries or moves to the next model in the chain. Once the first word has gone to the user, it won't switch models, because you'd see two answers spliced together. So a mid-stream failure ends the stream with a clear error event, it's logged as interrupted, and the user can retry."

**(b) Deep-dive:**
- **First-token gate:** `ReliableClient._call` with `stream=True` fetches the first piece through `_first_piece(iterator, limit, model)` before returning a `_PrimedStream` (`app/reliability.py:757-765, 798-816`). Errors there raise `ProviderError`, so the chain can still fall back. Limit: `streaming.first_token_timeout_seconds: 8` (10 s for groq-large, 60 s for reasoning models).
- **After the first token:** `stream_events()` in `app/api/main.py:1044-1056` catches the exception, writes status `stream_interrupted:<kind>` and yields `stream_error_event("…Triage can't switch models once text has been sent.")`.
- **Retries:** only for `error.retryable` kinds (rate limit, 5xx), up to `max_attempts: 3`, with full-jitter backoff (0.5 s base, 8 s cap). "Overloaded" and "timeout" are **not retried** on the same model; the request moves straight to the next one (commits "Fall back straight away when a provider is overloaded", "Treat Gemini deadline errors as timeouts and stop retrying them").
- **Circuit breaker:** 3 failures in a row → skip for 60 s. Server, timeout, rate-limit and overloaded errors trip a **per-model** breaker; connection and auth errors trip the **whole provider** (`PROVIDER_BREAKER_KINDS`, `MODEL_BREAKER_KINDS`). Requests using the caller's own keys bypass the shared breaker, so one user's bad key can't block everyone.
- **Time budget:** `request_time_budget_seconds: 150` across the whole chain; each call's timeout is cut to the time left (`_Budget.cut`). It never cuts off a stream that has started.
- **Stop button:** a client disconnect closes the provider stream (`routed.pieces.aclose()`) and records an estimated cost, status `stopped` / 499 (`main.py:1030-1040`; commit "Stop the model and record an estimated cost when a stream is stopped").
- **Escalation only upward** for verified answers (`at_least`, commit "Never escalate to a weaker model").

---

### 14. How are users' API keys stored and protected?

**(a) Spoken:**
"Saved provider keys are checked with the provider, then encrypted with AES-256-GCM before they touch the database. Each one is bound to its user and provider, so a ciphertext copied to another row won't decrypt. The encryption keys live in an environment variable, never in the database, and can be rotated. After saving, the UI only ever shows the last four characters. Keys sent in request headers are never stored at all. Triage's own API keys and passwords are only stored as hashes."

**(b) Deep-dive:**
- `app/accounts/encryption.py`: `AESGCM(32-byte key)`, a 12-byte random nonce per encryption, associated data `f"{user_id}:{provider}"`, a `Sealed(ciphertext, nonce, key_id)` record. `KeyRing` uses the first key to encrypt and every listed key to decrypt. Rotation: put a new key first, re-encrypt (`scripts/rotate_provider_keys.py`), then drop the old key. `__repr__` never prints key material.
- `app/accounts/provider_keys.py`: stores ciphertext, nonce, key id, `last4`, and status (valid / invalid / unverified); a key is decrypted only on demand, per request (`main.py:762-772` then sets the variables to `None`).
- Verification on save: `app/accounts/verify_keys.py`. Keys a provider later rejects with 401/403 are marked invalid (`note_rejected_saved_keys` in `main.py`).
- Keys sent in headers (`X-OpenAI-Key`, etc.): passed down the call path only, "never stored on deps, app state, the cache or a background task" (`main.py:756-758`). Provider error messages are redacted (`error.redact(keys.secrets)` in `reliability.py`).
- Triage API keys (`trk_…`): stored as HMAC-SHA256 with `TRIAGE_HASH_SECRET`, compared with `hmac.compare_digest` (`app/accounts/api_keys.py`). Passwords: argon2id at OWASP parameters (19 MiB, t=2, p=1) (`app/accounts/credentials.py`).
- Cache isolation: requests using the caller's own keys never share cached answers (`CASE_STUDY.md` §7).
- Tests search the database and logs for leaked keys, prompts and answers (`CASE_STUDY.md` §13).
- No KMS or HSM: encryption keys come from an environment variable (a trade-off listed in `CASE_STUDY.md` §11).

---

### 15. The ONNX / 512 MB problem

**(a) Spoken:**
"Render's free tier gives you 512 MB of RAM. With PyTorch and transformers loaded for the embedding model, the API sat around 650 MB, so it wouldn't fit. I switched to the model's official ONNX export running on onnxruntime with the tokenizers library, and did the pooling in NumPy. That dropped torch from the server entirely, and memory went to about 400 MB. I verified the embeddings matched the torch version to within 4e-7, with identical routing on all 762 prompts. Then I found two long prompts at once could still push it past 512 MB, so I added a lock so that only one long embedding runs at a time, while short prompts skip the queue."

**(b) Deep-dive:**
- Before: "With torch, the API was 649 MB (peak 671 MB)" (`DEPLOY.md` §7).
- Fix (commit `0a76d2e`, 2026-11-21): `MiniLMEncoder` in `app/router/embeddings.py` loads `onnx/model.onnx` and `tokenizer.json` at the pinned revision, then runs onnxruntime on the CPU with 1 thread followed by mean pooling and L2 normalisation in NumPy, which is exactly the sentence-transformers pipeline. The tokenizer's built-in 128-token truncation is overridden to 256 to match training.
- Parity: "max difference 3.9e-7, identical routing at every quality preset" on all 762 prompts plus edge cases (commit message; `tests/test_embedding_parity.py`, `tests/reference_encoder.py`).
- Dependencies: `requirements.txt` is server-only; torch, transformers and sentence-transformers moved to `requirements-dev.txt` (commit `ea5a8e4`; lock went from 96 to 65 packages). `tests/test_requirements.py` guards this.
- Related savings: classifier served as NumPy rather than scikit-learn (~150 MB, per the `predictor.py` docstring); `MALLOC_ARENA_MAX=2`, `TRIAGE_EMBEDDING_THREADS=1` (`Dockerfile`).
- Concurrency fix: `EMBED_LOCK` (commits `8f2952a`, `daf7267`). A long prompt holds about 55 MB while embedding. Two 18k-character prompts plus a short one under 512 MB peaked at **474 MB without the lock and 438 MB with it**, and the short prompt's latency fell from 3.6 s to 1.6 s (`DEPLOY.md` §7).
- Cold start on a 0.1-CPU, 512 MB container: 101–108 s → **26–27 s** by checking the schema with one query, compiling bytecode at build time, importing the Anthropic SDK lazily, and importing the OpenAI and Gemini SDKs in a background thread (`DEPLOY.md` §7, "Cold start, cut by cut").
- Also: onnxruntime telemetry is forced off (`ORT_DISABLE_TELEMETRY=1`) because the privacy policy says no data goes to third parties (commit `ec33ed3`).

---

### 16. What were the hardest engineering problems?

**(a) Spoken:**
"Three stand out. First, provider errors: one provider reported *my own* timeout back as a server error, so I kept retrying a slow model three times. I had to classify errors by what they mean, not their status code, and then I found the same bug in several other providers. Second, evaluation honesty: an AI answer checker looked great on validation, but I'd pre-registered the final test, and on the locked test set it was no better than random, so it shipped as opt-in. Third, fitting an ML model plus a full API into 512 MB with a 30-second cold start."

**(b) Deep-dive (judged by code complexity, comments and commit history):**
- **Error classification and reliability**: `app/reliability.py` is 824 lines; `app/providers/common.py` maps errors into shared kinds. Commits on 2026-11-19: "Classify every provider's timeouts as timeouts", "Treat Gemini deadline errors as timeouts", "Fall back straight away when a provider is overloaded". `config/routing.yaml` explains that Google stops the call at Triage's own limit and returns 504 "Deadline expired". Tests: `tests/test_provider_timeouts.py` (83), `test_overloaded.py` (34), `test_gemini_timeouts.py` (31).
- **Breaker scope bug**: one slow model used to block every Groq model for 60 s; fixed by per-model breakers (`reports/PHASE_4.md`, "Bugs found and fixed").
- **Streaming cancellation**: Stop has to reach the provider, and cost has to be recorded (`CASE_STUDY.md` §10 lesson 2; `main.py` `events()` with `CancelScope(shield=True)`).
- **Evaluation rigour**: a hash-locked test split (`eval/splits.py` `assert_no_test_ids`), pre-registration (`reports/PHASE4_PREREGISTRATION.json`), and a leak guard in retraining that HMACs validation and test prompts (`scripts/retrain.py`).
- **Fake-mode cache leak**: fake answers got into the real cache and one was served in real mode; fixed by separate caches and logs (`reports/PHASE_4.md`).
- **Memory and cold start**: see Q15.
- **Honest metrics**: savings were being credited to requests that named a specific model (commit "Never credit a named model with savings").
- How Karan personally ranks these: **NOT FOUND IN REPO — needs Karan's input.**

---

### 17. 762 prompts is small. Does it generalise? What would break it?

**(a) Spoken:**
"It's small, and I'm upfront about that. The test set is 149 prompts, and the medium model was wrong only 16 times, so one or two prompts can move a conclusion. The classifier's AUC is around 0.67, which is only modestly better than chance. And the labels describe three specific Groq models. Swap the models or move to a very different domain, like heavy coding, which is only 47 prompts, and you'd need new data. The good news is the dataset pipeline and a safe retraining script are already built for that."

**(b) Deep-dive:**
- Small error counts: medium wrong 11/117 on validation and 16/149 on test (`reports/PHASE_4.md`, Limitations).
- The test set has been used twice (Phase 3 and Phase 4) (`CASE_STUDY.md` §6).
- v2 classifier cross-validation on the 481 fit prompts: **low AUC 0.632, medium AUC 0.691** (`models/classifier_c_logreg_cv_*_v2.json` → `cv`). The 0.67/0.67 in the case study is v1 on 598 prompts. The low model's accuracy (57.8%) is barely above the majority baseline (56.3%).
- What would break it:
  - **Different models** behind the tiers (the labels mean "will *this* model pass").
  - **Distribution shift**: long multi-turn chats (training used single prompts; `prompt_text` embeds only the user turns), coding or agent workloads, non-English input.
  - **Different generation settings**: `tests/test_live_settings.py` enforces that live settings match collection (temperature 0, max_tokens 4,000, reasoning effort low).
- Mitigations already built: background labelling of 10% of auto requests against the strong model (`app/api/background.py`, `verification.background.sample_rate: 0.1`, daily caps); `scripts/retrain.py` replaces the model only if it beats the current one on validation (`scripts/retrain_decision.py`).
- Cross-domain or out-of-distribution evaluation: **NOT FOUND IN REPO.**

---

### 18. How is the routing threshold chosen? Explain the curve and the two operating points.

**(a) Spoken:**
"There's one knob, tau. Triage sends a request to the cheapest model whose predicted pass chance is at least tau. Sweep tau from 0 to 1 and you trace a cost-vs-quality curve. I picked presets on training data: 'balanced' at 0.86 is the cheapest setting that kept 95% of strong quality in training, and 'cheap' at 0.68 is the best quality at always-medium's cost. On the locked test set, balanced kept 99.3% of quality at 12.4% lower cost, and cheap kept 92.4% at 57.4% lower cost. Callers can set it per request with a header."

**(b) Deep-dive:**
- Rule: `choose_tier` in `app/router/quality.py`. The same function is used by the live router and the simulator (`eval/pareto.py`), so the curve measures production behaviour.
- Presets (`config/routing.yaml` → `quality`), chosen on **out-of-fold training probabilities for classifier v1**:
  - cheap 0.68: "best quality at always-medium's cost or less" (train: 88.5% kept, 63% saved)
  - balanced 0.86 (default): "cheapest tau keeping 95% of strong quality" (train: 95% kept, 23% saved)
  - high 0.89: "cheapest tau keeping 98%" (train: 98% kept, 11% saved)
- **Not re-tuned for v2**: the YAML note says "these tau values were chosen for classifier v1 and have NOT been re-tuned for classifier_c_logreg_cv v2."
- Test results (`reports/benchmark_v2_test_curve.json`):

| Setting | Correct | Quality kept | Cost saved | Tier mix (low / med / high) |
|---|---|---|---|---|
| cheap (0.68) | 134 | 92.4% | 57.4% | 0% / 98.7% / 1.3% |
| balanced (0.86) | 144 | 99.3% | 12.4% | 0% / 45.0% / 55.0% |
| high (0.89) | 144 | 99.3% | 9.8% | 0% / 33.6% / 66.4% |
| always medium | 133 | 91.7% | 61.0% | |
| oracle | 149 | 102.8% | 57.0% | 49.7% / 40.9% / 9.4% |

- How to read it: **no preset uses the cheap tier**; the classifier is rarely confident enough. The real decision is "medium or strong?". The curve sits at or slightly below always-medium at the same cost (`CASE_STUDY.md` §6). Feeding perfect predictions into the simulator reproduces the oracle exactly, so the gap is a prediction problem.
- The quality "cliff" between 0.68 and 0.86 is steep. Only the balanced setting was pre-registered.
- Figures: `docs/case-study/cost_vs_quality_v2.png`, `tier_mix_presets.png`.

---

### 19. What happens when the router picks the wrong model?

**(a) Spoken:**
"There are two kinds of wrong. If it picks a model that's too strong, you just overpay. That's the conservative failure, and it's what the default leans toward. If it picks one that's too weak, you get a worse answer. There's an opt-in mode that checks the answer and escalates to a stronger model if the check fails, but my pre-registered test showed the checker caught only 4 of 12 bad answers, so it's not the default. Every response also shows which model answered and why, so developers can see the decision."

**(b) Deep-dive:**
- Too weak: on test, balanced got 144 vs 145 for always-strongest; the 1-answer gap is the cost of under-routing.
- Opt-in verification: `X-Triage-Verify: sync` (auto, non-streaming only) (`app/api/verification.py`, `config/routing.yaml` → `verification.sync`). Medium answers get a free format check and then the AI checker (groq-small, checker v3; `app/verifier/ai_checker.py`). The check is skipped when `p_medium ≥ 0.90`, and a failed check escalates to high. Escalation always goes to a strictly stronger tier (`at_least`).
- Pre-registered test (`reports/final_test_phase4.json`): selective checking scored 139/149 vs about 139.2 expected from random routing at the same cost. Of 12 bad answers the checker saw, it caught 4, missed 8, and raised 4 false alarms.
- Transparency: `X-Triage-Reason`, e.g. "cheap 0.400 < tau 0.860; medium 0.950 ≥ tau" (`RoutingDecision.reason`, which rounds so the inequality always reads true). The web chat shows a routing panel under each answer.
- Per-request override: send a specific model name to bypass routing, or raise `X-Triage-Quality`.
- Feedback loop: background labels feed `scripts/retrain.py`. Thumbs-up/down feedback is listed as future work (`CASE_STUDY.md` §12), **not built.**

---

### 20. How would it handle new models? Does adding a model require retraining?

**(a) Spoken:**
"Adding a model as a fallback is just config: add it to the models file with its prices and put it in a tier's chain. But the classifier predicts 'will *this specific* model pass', so replacing a tier's primary model really does need new labels and retraining. The pipeline for that exists: answer every prompt with the new model, grade it, retrain, and only replace the live model if it does better on validation."

**(b) Deep-dive:**
- Registry: `config/models.yaml` (provider, model_id, tier, prices, `price_as` for estimated paid prices, `retired: true` for old models such as `groq-qwen` and `ollama-qwen`). Chains: `config/routing.yaml`.
- The constraint is documented in `routing.yaml`: "The FIRST model must be the Phase 2 model for that tier … the classifier learned 'will this exact model pass?'"
- Safety checks at load time: the predictor refuses to start if feature version, embedding model or column count don't match (`Predictor._check_versions`, `_check_columns`).
- Retraining: `eval/build_dataset.py` (collect) → `eval/score_answers.py` / `eval/run_judge.py` → `eval/build_outcomes.py` → `eval/train_classifier.py`; for live data, `scripts/retrain.py` with the `should_replace` rule. The server picks up a new version **only after a restart** (`scripts/retrain.py` docstring).
- Design limitation (**inferred**): the router is tied to a fixed three-tier structure (`TIERS = ("low","medium")` plus high), so it doesn't generalise to N arbitrary models without changes. A model-agnostic router (for example, predicting from model descriptors) is **not in the repo.**

---

### 21. Would it scale to millions of requests per day? What would need to change?

**(a) Spoken:**
"Not as deployed. It runs as a single worker on a free tier, on purpose, because circuit breakers, per-minute limits and the response cache all live in that one process. The routing math itself is cheap, a few milliseconds of CPU, so it scales horizontally fine. What has to change is moving that in-process state into something shared like Redis, putting the cache in a shared store, running several instances behind a load balancer, and adding real monitoring. Daily limits and accounts are already in Postgres and already safe across instances."

**(b) Deep-dive:**
- Single worker on purpose: `Dockerfile` CMD `--workers 1` with the comment "the demo, sign-in and per-minute limits, breakers and caches live in this process".
- In-process state: `CircuitBreaker` (dicts plus a thread lock, `reliability.py`); per-minute account limits "in memory per server instance" (`app/accounts/limits.py:3`); demo per-minute window in memory (`app/api/demo.py:216`); response cache in a local SQLite file (`app/cache.py`, `data/cache/responses.sqlite3`); `EMBED_LOCK` is per process.
- Already shared: demo daily counters and sign-in rate limits are in Postgres, with "check-and-count runs alone" (`app/accounts/ratelimit.py`, `app/api/demo.py`); there are Postgres concurrency tests (`tests/test_db_postgres.py`).
- Rough arithmetic (**inferred**): 1M requests per day is about 12 requests per second on average. Each request makes one or more synchronous provider calls lasting hundreds of ms to seconds, so the bottleneck is concurrent upstream I/O and provider rate limits, not the router.
- Listed future work (`CASE_STUDY.md` §12): shared rate limits across servers, persisting runtime routing config, CI that runs the tests, and monitoring/alerting.
- Other needs: paid provider tiers (free Groq is 200K tokens per day per model; `reports/PHASE_4.md`), and a usage log write per request (Postgres; an index migration exists, `migrations/versions/0009_stats_indexes.py`).
- Load testing: **NOT FOUND IN REPO.**

---

### 22. What does the test suite cover?

**(a) Spoken:**
"About 2,550 tests: 2,501 in Python and 51 for the web app, all passing locally, with the Postgres-specific ones skipped unless a database is configured. They run with no network because providers are simulated. They cover the API's OpenAI compatibility, reliability edge cases like timeouts against a deliberately slow local server, streams split mid-character, leak checks that search the database and logs for keys or prompts, and a check that the served model matches the one that was evaluated."

**(b) Deep-dive:**
- Counts measured for this doc: `pytest --collect-only` → 2,501; full run → **2,470 passed, 31 skipped** in about 106 s. `cd web && npm test` → **51 passed** (8 files under `web/tests/`).
- Largest Python files (collected counts): `test_scorers.py` 140, `test_small_talk.py` 83, `test_provider_timeouts.py` 83, `test_api.py` 74, `test_byok.py` 71, `test_accounts_api.py` 69, `test_email.py` 67, `test_verification.py` 55, `test_demo_limiter.py` 52, `test_prefer_provider.py` 50, `test_cors.py` 45, `test_quality.py` 39, `test_db_postgres.py` 30.
- Notable kinds (`CASE_STUDY.md` §13): real slow local server for timeouts; CORS from a browser for every endpoint; SSE split at awkward byte boundaries (`web/tests/sse.test.ts`); searches for leaked secrets, prompts and answers; served-vs-trained parity (`tests/test_embedding_parity.py`, `tests/test_numpy_classifier.py`, `tests/test_live_settings.py`); deployment config (`tests/test_deploy_config.py`, `tests/test_requirements.py`, `tests/test_env_example.py`); the hash-locked split (`tests/test_splits.py`, `test_validation_split.py`).
- Web tests: SSE parsing, the send-once guard, chat messages, password rules, docs and case-study rendering, and wake/ping for a sleeping backend.
- Gap: **CI doesn't run pytest or npm test**; it only builds the image and runs a smoke test (`.github/workflows/image.yml`, `deploy/smoke_test_image.sh`). Coverage percentage: **NOT FOUND IN REPO** (no coverage tool configured).

---

### 23. Known limitations and weak spots

**(a) Spoken:**
"Honestly: the savings at the default are modest, 12% at near-full quality, and on this data it doesn't beat simply always using the medium model. The classifier's AUC is only about 0.67. The benchmark is all Groq models with only a 2x price gap, so OpenAI and Anthropic routing isn't benchmarked. The test set is small and was used twice. And there's no real production traffic yet. What I'm proud of is that I measured all of that and published it, and the perfect-router result shows where the upside is: a better classifier could get 57% savings."

**(b) Deep-dive (`CASE_STUDY.md` §12, `reports/PHASE_4.md`, plus code review):**
- Modest savings: 12.4% at balanced; **no preset clearly beats always-medium**; the cheap tier is unused at every preset.
- Presets not re-tuned for v2 (`config/routing.yaml` note).
- Classifier: v1 cross-validation AUC 0.67; **v2 cross-validation AUC 0.63 (low) / 0.69 (medium)**; the low model barely beats the majority class.
- Small test set (149, with 16 medium errors), used twice.
- Groq-only benchmark with a 2× price gap; other providers' models unbenchmarked; the cheap model's price is an estimate (`price_as` label "allam price pending").
- Label noise: one answer per tier; the judge agrees with ground truth only 70% of the time on known-answer items; "option C" assumed 50 medium passes.
- Coding is thin (47 prompts); only user turns are embedded, so long multi-turn context isn't modelled.
- API scope: no tools or function calling, `response_format`, `top_p`, or images (`ACCEPTED_FIELDS`, `Message.content: str`).
- Ops: a single process with in-memory limits, breakers and cache; no monitoring; CI doesn't run tests; a cold start of about 26 s on Render free (plus Render's own spin-up); long prompts are slow to embed at 0.1 CPU (82 s for 18k characters).
- Encryption keys come from an environment variable rather than KMS; no email verification at sign-up.
- Routing overhead was measured as a batched, pre-ONNX, laptop number (see Q10).

---

### 24. If I moved this to AWS, what services would map?

**(a) Spoken:**
"It maps cleanly. The Docker image would run on ECS Fargate or App Runner, with images in ECR instead of GitHub's registry. Neon Postgres becomes RDS or Aurora Serverless Postgres. The in-memory breakers, rate limits and cache would move to ElastiCache, which is also what unlocks running more than one instance. The encryption keys would go into KMS with envelope encryption instead of an environment variable. The website could sit on S3 and CloudFront or Amplify, email moves to SES, and Bedrock could be added as another provider for the Claude models."

**(b) Deep-dive.** The repo contains **no AWS deployment**. The only AWS reference is Neon's hosting region "AWS US West 2" (`DEPLOY.md` §3). This mapping is a **suggestion, not something in the repo**:

| Current (repo) | Where it's defined | AWS equivalent (suggested) |
|---|---|---|
| Render web service running the image | `render.yaml` | ECS on Fargate behind an ALB, or App Runner |
| GHCR image registry | `.github/workflows/image.yml` | ECR (GitHub Actions can push with OIDC) |
| Neon Postgres (pooled + direct URLs) | `DEPLOY.md` §3, `app/db.py` | RDS for PostgreSQL / Aurora Serverless v2 + RDS Proxy |
| In-process breakers, per-minute limits | `app/reliability.py`, `app/accounts/limits.py` | ElastiCache (Redis/Valkey) |
| SQLite response cache, 24 h TTL | `app/cache.py` | ElastiCache, or DynamoDB with TTL |
| `TRIAGE_ENCRYPTION_KEYS` env var (AES-GCM key ring) | `app/accounts/encryption.py` | KMS (envelope encryption, data key per row or ring) + Secrets Manager |
| Other secrets (`TRIAGE_HASH_SECRET`, provider keys) | `render.yaml` env vars | Secrets Manager / SSM Parameter Store |
| Vercel static SPA | `web/vercel.json` | S3 + CloudFront, or Amplify Hosting |
| Resend email | `app/accounts/email.py` | SES |
| `/healthz` and `/readyz` | `app/api/health.py` | ALB / ECS health checks (liveness vs readiness already split) |
| No monitoring yet | `CASE_STUDY.md` §12 | CloudWatch Logs/metrics/alarms (the app already logs JSON lines: `json_log_line` in `main.py`) |
| Groq/Gemini/OpenAI/Anthropic providers | `app/providers/` | Add a Bedrock provider (Claude models) next to the existing ones; **not implemented** |
| Embedding model baked into the image | `Dockerfile`, `scripts/fetch_embedding_model.py` | Keep in-process (it's small), or SageMaker if it grows; not needed at this size |

---

## PART 3 — Cheat sheet

### Key numbers to memorise

| What | Number | Source |
|---|---|---|
| Dataset | **762 prompts**, 747 labelled (333 cheap / 329 medium / 85 strong) | `reports/PHASE_2.md` |
| Sources | 162 own + 200 GSM8K + 200 MMLU + 200 Chatbot Arena | `reports/PHASE_2.md` |
| Split | 598 train (481 fit + 117 validation) / **149 locked test** | `data/splits/` |
| Tier models | ALLaM 2 7B / gpt-oss-20b / gpt-oss-120b (all on Groq) | `config/collection.yaml` |
| Pass rates | 44.6% / 87.3% / 97.2% | `reports/PHASE_2.md` |
| Default (balanced, tau 0.86) | **144/149, 99.3% quality, 12.4% cheaper** (pre-registered) | `reports/benchmark_v2_test_curve.json` |
| Cheap preset (tau 0.68) | **92.4% quality, 57.4% cheaper** (post-hoc) | same |
| Perfect router | 149/149 at 57% cheaper | same |
| Classifier | logistic regression on 14 features + 384-d MiniLM = 398 columns; AUC ~0.67 (v1) | `models/*.json`, `CASE_STUDY.md` |
| Hand-guess accuracy | 34% (17/50) | `reports/PHASE_2.md` |
| Judge agreement with truth | 70% | `reports/judge_calibration.json` |
| AI checker on test | caught 4 of 12 bad answers, so opt-in | `reports/final_test_phase4.json` |
| Routing overhead | 2.2–3.6 ms per prompt (batched, laptop) | `reports/pareto_test.json` |
| Memory | 649 MB with torch → ~400–440 MB with ONNX; 438 MB peak under a 512 MB cap | `DEPLOY.md` §7 |
| Cold start (0.1 CPU) | 101–108 s → 26–27 s | `DEPLOY.md` §7 |
| Tests | **2,501 Python** (2,470 pass, 31 Postgres-only skipped) + **51 web** | measured |
| Build timeline | first commit 2026-09-29, phases through 2026-11-20 | `git log`, `CASE_STUDY.md` §14 |

### 30-second pitch

"Most teams send every LLM request to one model and either overpay or lose quality. Triage is an OpenAI-compatible router: change two lines and it predicts, per request, whether a cheap, medium or strong model will get it right, then sends it to the cheapest one that clears a quality bar you set. I built the whole thing: a 762-prompt dataset where every prompt was answered by all three models, a logistic regression on MiniLM embeddings, a pre-registered evaluation, and a production API with streaming, fallbacks across four providers, and encrypted bring-your-own-key. On a locked test set it kept 99.3% of the strong model's quality at 12% lower cost, and the perfect-router ceiling shows 57% savings are there for a better classifier."

### 3 strongest talking points

1. **Scientific honesty.** Outcome-based labels instead of opinions, a hash-locked test set, and a pre-registered final test that **disproved my own idea** (the AI checker), which I then shipped as opt-in. That's rare in portfolio projects.
2. **Production-grade reliability.** Errors are classified by meaning, not status code. Per-model circuit breakers, full-jitter retries only where they help, a per-request time budget, a first-token gate so a stream never splices two models, and a Stop button that actually stops the provider and records the cost.
3. **Real systems constraints.** ONNX migration from 649 MB to about 420 MB with verified 4e-7 parity, a lock for concurrent long embeddings, a 4× faster cold start, and AES-256-GCM keys bound to user and provider. Plus about 2,550 tests that run fully offline.

### 3 weakest spots, with honest responses

1. **"12% savings is small, and you don't beat always-medium."**
   → "True on this data, and I report it. Groq's strong model is only 2× the medium's price, which caps savings. The perfect router gets 57% with the same models, and feeding it perfect predictions reproduces that exactly, so the gap is entirely prediction quality. The obvious next step is benchmarking real price gaps, like a small OpenAI model against Claude Opus, where routing matters more."

2. **"AUC 0.67 on ~600 examples is weak and probably won't generalise."**
   → "Agreed, it's modestly better than chance, and the test set has only 16 medium errors. That's why the default is conservative and every response explains its decision. The infrastructure for more data already exists: background labelling of live traffic and a retrain script that only swaps the model if it wins on validation. More labelled data is the main lever."

3. **"It's a single process on a free tier with no production traffic. Is it really production-ready?"**
   → "It's production-*shaped*, not battle-tested. Accounts, encryption, limits and the database are multi-instance safe. Breakers, per-minute limits and the cache are in-process on purpose for a single free-tier box. Scaling means moving those into Redis and adding monitoring and CI test runs. I haven't measured real traffic or production latency yet, and I say so in the case study."

### Corrections to make before you present

- Say **"762-prompt dataset; trained on ~600 (the live model on 481)"**, not "trained on 762 labelled prompts".
- Say **"about 2,550 tests"**. `CASE_STUDY.md` §13 still says 2,417 / 31 / 31 and is out of date (now 2,501 Python and 51 web).
- If asked, mention that the 57.4% / 92.4% cheap setting was **computed after** the pre-registered test (only 99.3% / 12.4% was pre-registered).
- The case study's 0.67 / 0.67 AUC is classifier **v1**; the served **v2** cross-validates at 0.63 / 0.69.
