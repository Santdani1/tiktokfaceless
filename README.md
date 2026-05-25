# creepy-engine

Autonomous content pipeline that turns daily r/nosleep posts into
~75-second vertical horror videos for TikTok/Reels, using a
**two-companion choice mechanic** as the retention engine.

The Reddit story provides the **setting and rules** of the world.
The protagonists are two recurring characters (DAITO and SAITO,
plus occasional guests). Every video: the viewer picks one
companion, plays through 3 sub-decisions, then sees what the
other companion would have offered.

> **Status:** scaffold (Phase 0). See [`PLAN.md`](./PLAN.md) for the
> full architecture and phase plan.

---

## Requirements

- Node 20+
- An Anthropic API key (`ANTHROPIC_API_KEY`)
- An ElevenLabs API key (`ELEVENLABS_API_KEY`)
- Higgsfield access via MCP (no API key in `.env`)
- Docker (for Easypanel deploy, lands in Phase 9)

## Setup

```bash
npm install
cp .env.example .env
# fill in ANTHROPIC_API_KEY and ELEVENLABS_API_KEY
npm run typecheck
```

## First run

> Real-run scripts land in Phase 2 and later. For now `npm run typecheck` is the only command that does anything.

Once Phase 6 lands:

```bash
# end-to-end production run (zero args)
npm run produce

# dry-run with cached fixtures, no paid API calls
npm run produce -- --dry-run
```

Output: `output/YYYY-MM-DD_story-slug.mp4`.

## Swapping subreddits

Edit `config.yaml`:

```yaml
subreddits: [nosleep, shortscarystories, creepypasta]
```

Add or remove subreddits. The Make ingestion scenario reads the same
file via webhook config; rebuild the scenario from the
`make/blueprint.json` after editing if running in production.

## Configuration knobs (no code changes)

`config.yaml` controls:

- `subreddits` / `ingestion.*` — story selection
- `adapter.model` — swap Opus 4.7 for Sonnet 4.6 if cost-sensitive
- `adapter.sub_decision_count` — default 3 in the challenge path
- `adapter.hint_truthfulness_ratio` — 0.0–1.0
- `companions.*` — character names, portraits, guest probability
- `visuals.mitigations.*` — cost-saving toggles (default all on)
- `flashes.enabled` — wrong-choice flashes between sub-decisions (default off)
- `alt_path.beats_mode` — `improvise` or `lock`
- `voice.*_voice_id` — ElevenLabs voice per role
- `cost_guard_usd` — hard abort if a single run exceeds this

## Troubleshooting

### 1. Higgsfield credit-out mid-run

Symptom: a Seedance scene call returns a `recovery_tool` signal of
`show_plans_and_credits`.

Behavior: the pipeline aborts the run cleanly and persists
`runs/{post_id}/visuals.json` with whatever scenes were already
generated. The next manual rerun resumes from there — no double
charges. Top up at https://higgsfield.ai, then:

```bash
npm run produce -- --resume {post_id}
```

### 2. Reddit rate limit (HTTP 429)

Symptom: Make ingestion scenario logs `429 Too Many Requests`.

Cause: Reddit's public JSON endpoint is rate-limited per IP. Make's
default behavior retries with exponential backoff up to 3 times.

Fix: if 429s persist, switch the HTTP module's User-Agent to a
descriptive string (e.g. `creepy-engine/0.1 by /u/<your-handle>`).
Reddit treats anonymous requests with browser-like UAs as
suspicious.

### 3. Remotion render OOM

Symptom: `npm run produce` aborts during the render step with
`JavaScript heap out of memory`.

Cause: parallel scene encoding peaks above ~1.5 GB on long
compositions.

Fix: pass `--concurrency=1` to the render step (set in
`src/render.ts` once Phase 7 lands), or raise the Node heap:

```bash
NODE_OPTIONS="--max-old-space-size=4096" npm run produce
```

On Easypanel, bump the container memory to 4 GB.

---

## Project layout

```
creepy-engine/
├── config.yaml
├── src/
│   ├── index.ts              # webhook server + orchestrator (Phase 2)
│   ├── adapter.ts            # Opus 4.7 story→script (Phase 3)
│   ├── characters.ts         # portrait gen + cache (Phase 4)
│   ├── voice.ts              # ElevenLabs per scene (Phase 5)
│   ├── visuals.ts            # Higgsfield Seedance (Phase 6)
│   ├── render.ts             # Remotion render trigger (Phase 7)
│   └── cost-tracker.ts       # costs.jsonl + $14 guard (Phase 8)
├── remotion/
│   ├── Root.tsx
│   ├── CreepyVideo.tsx
│   └── components/
│       ├── CompanionIntro.tsx
│       ├── Hint.tsx
│       ├── Stakes.tsx
│       ├── DecisionScreen.tsx
│       ├── ChallengeBeat.tsx
│       ├── SurvivalBeat.tsx
│       ├── AltEpilogue.tsx
│       └── EndFrame.tsx
├── fixtures/                 # cached responses for --dry-run
├── output/                   # finished MP4s (gitignored)
├── runs/                     # per-run artifacts (gitignored)
└── character-portraits/      # cached IP portraits (gitignored)
```

## License

Private — SeñalDigital.
