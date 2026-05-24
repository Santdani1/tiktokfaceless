# PLAN.md — Creepy Engine

**Owner:** Daniel Guzmán (SeñalDigital)
**Branch:** `claude/creepy-engine-nosleep-RyjW8`
**Status:** Decisions locked. Awaiting explicit "go" to start Phase 0.
**Author:** Claude Code

---

## 1. North-star outcome

A single command (`npm run produce`) emits a 60–90s vertical MP4 of an
adapted r/nosleep story with two **fake-interactive** decision screens
and two **narrative death cutaways**. Make orchestrates the daily
ingestion at 08:55 CDMX; the local pipeline on Easypanel does
adaptation → voice → visuals → render and drops the MP4 in `output/`.
Quality-first budget: **~$8 / video, hard $10/run guard.**

---

## 2. Decisions locked

| # | Decision | Impact |
|---|---|---|
| D1 | **Adapter model = `claude-opus-4-7`** (Opus 4.7) | Best quality. +$0.45/video vs Sonnet. |
| D2 | **Death cutaways = Seedance 2.0 with narrative continuity** | Each cutaway is its own mini-scene: continues the wrong-choice story (e.g. "If you went with Víctor, he leads you to the backyard and…"). Adapter schema updated so cutaways carry their own `narration` and `visual_prompt`. +~$1.60/video. |
| D3 | **Runtime = Easypanel** (Daniel has spare capacity) | Ship a Dockerfile + `docker-compose.yml` + Easypanel-friendly env. Webhook URL becomes `https://<easypanel-host>/produce`. |
| D4 | **No publish step.** Final MP4 lands in `output/` and that's the deliverable. | Drops Phase 7 entirely. No TikTok API, no WhatsApp notify, no second Make scenario. |

### 2.1 Budget exception (acknowledged)

Brief's $6 ceiling is **waived in favor of quality**. Per-video projection is
**~$8** (D1 Opus + D2 Seedance cutaways). 1/day = ~$240/mo.
Safety net: `cost-tracker.ts` enforces a **hard $10/run abort** so a
runaway adapter/Higgsfield loop can't bleed credits.

### 2.2 Wiring decisions

- **API keys**: scaffold `.env.example` stubs only; Daniel fills `.env` before first real run.
- **Easypanel**: ship `Dockerfile` + `docker-compose.yml` (volumes for `/output`, `/runs`, `/fixtures`).
- **Voice**: default `ErXwobaYiN019PkySvjV` in `config.yaml`; swappable.

---

## 3. Architecture (one diagram in ASCII)

```
                  ┌──────────────────────────┐
                  │  Make: ingestion         │  daily 08:55 CDMX
                  │  - reddit JSON × 3 subs  │
                  │  - filter + dedupe (DS)  │
                  │  - write GDrive JSON     │
                  │  - POST webhook ─────────┼──┐
                  └──────────────────────────┘  │
                                                ▼
                  ┌──────────────────────────────────────────┐
                  │  Pipeline on Easypanel (Node + TS)       │
                  │  Docker container, Express on :3000      │
                  │    ├─ adapter.ts   → Anthropic Opus 4.7  │
                  │    ├─ voice.ts     → ElevenLabs          │
                  │    ├─ visuals.ts   → Higgsfield Seedance │
                  │    ├─ render.ts    → Remotion render     │
                  │    └─ cost-tracker.ts → costs.jsonl      │
                  └────────────────────────────┬─────────────┘
                                               │
                                               ▼
                                  /output/YYYY-MM-DD_slug.mp4
```

---

## 4. Phase plan & commits

Each phase ends with a smoke test and a `feat:` conventional commit on
the branch.

| Phase | Deliverable | Smoke test | Commit |
|---|---|---|---|
| 0 | Repo skeleton, `package.json`, `tsconfig.json`, `.env.example`, `config.yaml`, `README.md` | `npm i && tsc --noEmit` passes | `chore: scaffold` |
| 1 | Make scenario `creepy-engine-ingestion` built via MCP, **disabled** until smoke-tested | Force-run once, see JSON land in GDrive | `feat(make): ingestion scenario` |
| 2 | `src/index.ts` Express server + run-folder layout (`runs/{post_id}/`) | `curl POST /produce` accepts fixture | `feat(core): webhook + orchestrator` |
| 3 | `adapter.ts` + Zod schema + 2-retry validation loop; `fixtures/` for dry-run | Adapter run on a fixture returns valid JSON | `feat(adapter): claude story-to-script` |
| 4 | `voice.ts` (ElevenLabs) — one MP3 per scene | Dry-run uses cached MP3s | `feat(voice): elevenlabs per-scene` |
| 5 | `visuals.ts` via Higgsfield MCP; cache to `visuals.json` | Real Higgsfield call for ONE scene; reuses cache on rerun | `feat(visuals): higgsfield seedance` |
| 6 | Remotion composition: Hook, Scene, DecisionScreen (3s bar), DeathCutaway (red+glitch), CTA. Render to `/output/`. | Render the fixture end-to-end | `feat(render): remotion composition` |
| 7 | ~~publish~~ — dropped (D4). Final MP4 just lands in `output/`. | — | — |
| 8 | `cost-tracker.ts` writes `costs.jsonl`, prints monthly total | One real run logs a row | `feat(cost): per-run tracking` |
| 9 | Dockerfile + `docker-compose.yml` for Easypanel; `WALKTHROUGH.md` + one finished video as proof-of-life | Daniel watches it | `docs: walkthrough + proof video` |

---

## 5. Validation rules (from spec, restated for the schema)

- Exactly 2 `decision` scenes
- Each decision is followed by ONE `main` (correct path) then ONE
  `death_cutaway` (incorrect path), in that order
- Total seconds (hook + scenes + cta) ∈ [60, 90]
- No scene `< 4s` or `> 15s`
- All `option_*` ≤ 6 words, `text_overlay` ≤ 8 words
- Narration in Spanish neutral unless story body is English-specific
- Zod will enforce all of the above; adapter retries up to 2× with the
  validation error appended

---

## 6. `config.yaml` shape (what Daniel edits, no code)

```yaml
subreddits: [nosleep, shortscarystories, creepypasta]
ingestion:
  min_upvotes: 500
  min_chars: 800
  max_chars: 4000
adapter:
  model: claude-opus-4-7        # or claude-sonnet-4-6 to save
  language: es-neutral
  decision_count: 2
  target_duration_sec: 75
voice:
  provider: elevenlabs
  voice_id: ErXwobaYiN019PkySvjV
  model: eleven_multilingual_v2
visuals:
  hook_model: seedance_2_0
  main_model: seedance_2_0
  cutaway_model: seedance_2_0   # narrative continuity per D2
  aspect_ratio: "9:16"
render:
  fps: 30
  width: 1080
  height: 1920
  bitrate: 6M
cost_guard_usd: 10              # hard abort per run
```

---

## 7. Cost model (per video, with D1 Opus + D2 Seedance cutaways)

Scene layout: hook + 2 setup main + 2 decision (no video) + 2 post-decision main + 2 cutaway + cta = **7 Seedance generations**.

| Item | Calls | Unit | Est. $ |
|---|---|---|---|
| Adapter (Opus 4.7) | 1 (+ up to 2 retries) | ~3k in + 1.5k out | $0.50 |
| ElevenLabs multilingual | ~700 chars × 9 narrated scenes ≈ 6.3k chars | $0.30/1k | $1.90 |
| Higgsfield Seedance 2.0 | 7 × ~6s vertical | ~$0.80/scene | $5.60 |
| Remotion render | local CPU on Easypanel | — | $0 |
| **Total** | | | **~$8.00** |

Accepted (§2.1). `cost-tracker.ts` aborts the run if `cost_guard_usd`
(default $10) is exceeded.

---

## 8. Failure-mode policy (what `cost-tracker.ts` and `index.ts` log)

| Failure | Behavior |
|---|---|
| Higgsfield credit-out (recovery_tool signal) | Log to `run.log`, abort run, keep `visuals.json` so a retry resumes free scenes |
| Reddit 429 (Make side) | Make's retry: exp backoff 3×; then skip and try the next-best story |
| Adapter validation fail | 2 retries with error appended; on 3rd fail, abort + log raw response |
| Remotion OOM | Reduce concurrency to 1, retry once; document workaround in README |
| ElevenLabs 429/5xx | exp backoff 3×; on fail, mark scene as silent + flag in run.log |
| $10/run cost guard hit | Abort immediately, persist partial results, write `cost_aborted` entry to costs.jsonl |

---

## 9. What I will NOT do without an explicit yes

- Hit any paid API (Anthropic, ElevenLabs, Higgsfield real generation)
  without explicit per-phase approval. Higgsfield `balance` and
  `models_explore` are free metadata calls and are allowed.
- Activate the Make scenario (built but left **disabled** until smoke-tested)
- Push to `main` (only to `claude/creepy-engine-nosleep-RyjW8`)
- Send any WhatsApp message (requires `confirm=True` anyway)
- Spend more than $10 on any single run (enforced in code)

---

## 10. Definition of done (success criteria from the brief, mapped)

- [ ] `npm run produce` zero-arg → MP4 at `output/YYYY-MM-DD_slug.mp4`
- [ ] Make `creepy-engine-ingestion` exists, scheduled 08:55 CDMX, ready to activate after smoke test
- [ ] MP4 is 1080×1920, 60–90s, has hook overlay, narration, ambient
      bed, 2 decision screens with 3s bars, 2 narrative death cutaways, CTA loop
- [ ] Real-run cost ≤ $10, logged in `costs.jsonl`
- [ ] `npm run produce -- --dry-run` works without paid API calls
- [ ] `config.yaml` lets Daniel change subreddits / decision count /
      duration / models without touching code
- [ ] Dockerfile + `docker-compose.yml` deployable to Easypanel
- [ ] `WALKTHROUGH.md` + one proof-of-life video pushed

---

**Awaiting Daniel's final "go" to start Phase 0 (scaffold).**
