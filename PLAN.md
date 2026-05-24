# PLAN.md — Creepy Engine (v2: two-companion format)

**Owner:** Daniel Guzmán (SeñalDigital)
**Branch:** `claude/creepy-engine-nosleep-RyjW8`
**Status:** v2 pivot — pending Daniel's approval to start Phase 0
**Author:** Claude Code

> **What changed since v1.** The death-cutaway model is removed. New
> format: two characters introduced in a cold open, one drops a
> (possibly false) hint, viewer picks a companion, chosen path runs
> as a **challenge** with 3 sub-decisions, then we reveal the
> **alternate path** as the unchosen companion's epilogue. The
> Reddit story now provides the **setting and rules** of the world;
> the two characters are the protagonists.

---

## 1. North-star outcome

A single command (`npm run produce`) emits a 75-80s vertical MP4 in
which the viewer is invited to choose between two equally creepy
companions in a Reddit-derived horror setting, plays through three
sub-decisions on the chosen path, then sees what the other companion
would have offered. Make orchestrates daily ingestion at 08:55 CDMX;
Easypanel hosts the pipeline. No publish step — the MP4 lands in
`output/`.

---

## 2. Decisions locked

| # | Decision | Impact |
|---|---|---|
| D1 | **Adapter model = `claude-opus-4-7`** | Opus 4.7 writes companion dialog, hints, sub-decisions, alt-path. |
| D2 | **All scene visuals = Higgsfield Seedance 2.0**, fed reference character portraits for consistency | Two character portraits generated ONCE per video (or once per IP if recurring) → reused as `medias` reference for every scene call. Solves character-consistency. |
| D3 | **Runtime = Easypanel** via Dockerfile + docker-compose | Stable webhook URL for the Make scenario. |
| D4 | **No publish step.** MP4 lands in `output/`. | Drops TikTok / WA notify. |
| D5 | **No loop bait** in the ending (per Daniel). | Last frame holds, drone fades. The epilogue IS the close. |
| D6 | **Reddit story = setting, not plot.** Adapter mines location, threat, atmosphere, "rules of the place". Characters and decisions are authored fresh. | Story origin is structural, not narrative. |

### 2.1 Budget update

v2 has more scenes than v1 (cold open + stakes + 3 sub-decisions + alt-path = ~9–11 Seedance gens vs v1's 7). New projection: **~$11/video** with the $10/run hard guard raised to **$14/run** to accommodate. See §8.

### 2.2 Wiring decisions

- **API keys**: `.env.example` stubs only; Daniel fills `.env`.
- **Easypanel**: Dockerfile + `docker-compose.yml` (volumes for `/output`, `/runs`, `/fixtures`, `/character-portraits`).
- **Voice**: default `ErXwobaYiN019PkySvjV` in `config.yaml`; swappable.

---

## 3. Open questions that block Phase 0

I need answers on these before scaffolding:

| # | Question | Default if you say "you pick" |
|---|---|---|
| OQ1 | **Companions: recurring IP or fresh pair?** Are Daito + Saito the brand mascots in every video, OR does Opus invent two new characters per video to fit the Reddit setting? | Recurring IP (brand consistency, cheaper — portraits generated once, cached) |
| OQ2 | **Hint truthfulness mix.** Hint is the first line of dialogue and may be a lie. What ratio across videos? 100% lies, 100% truth, or 50/50? | 50/50, set per-video by adapter |
| OQ3 | **Wrong-choice flashes.** Between sub-decisions, insert a 1.5s "if you had picked B, you would have…" flash before continuing. Yes (more dread, +4.5s footage, free in Remotion using reused frames) or No (cleaner flow)? | Yes |
| OQ4 | **Comfort-path canonical beats.** Lock the 3 Daito beats every video (walks beside you → watches your back → offers cake), or let Opus improvise 3 beats fitting each Reddit setting? | Improvise — keeps each video fresh |
| OQ5 | **Budget re-acceptance.** ~$11/video / $330/mo, cost-guard $14/run. OK? | OK |

---

## 4. Format spec — the two-companion mechanic

### 4.1 Time-coded skeleton (every video)

```
[ 0:00 - 0:05 ]  COMPANION INTRO          (2 scenes, 1 Seedance call w/ both)
                 Two characters in the horror setting.
                 Names appear as on-screen text (top of frame):
                 "DAITO"        "SAITO"
                 Both equally unsettling. Stylized nameplates.

[ 0:05 - 0:10 ]  THE HINT                 (1 scene)
                 One of the two characters drops ONE line that
                 frames the choice. Line may be true or false.
                 Ex: SAITO: "No confíes en lo que él te diga."
                 (If the SPEAKER is the liar → reverse psychology.)

[ 0:10 - 0:14 ]  THE STAKES               (1 scene)
                 Two-shot. Both characters extend a hand or fix
                 the camera. Narrator (voice-over):
                 "Elige a tu compañero para sobrevivir en
                 [LOCATION]."

[ 0:14 - 0:18 ]  POV INTIMIDATION         (1 scene)
                 Tight close-ups of both characters, alternating
                 or split-frame. Their faces fill the screen.

[ 0:18 - 0:21 ]  COMPANION CHOICE         (Remotion, no Seedance)
                 Decision UI: [ DAITO ] / [ SAITO ].
                 3-second loading bar.
                 Correct = whichever character has the
                 challenge-path authored for this run
                 (always the same one per video, decided by
                 adapter).

[ 0:21 - 0:50 ]  CHOSEN PATH = CHALLENGE  (3 sub-decisions)
                 Per sub-decision (~10s each):
                   • setup (~2s)                    [1 scene]
                   • optional companion instruction (~2s)
                   • decision UI (3s timer)         [Remotion]
                   • correct branch resolution (~3s)[1 scene]
                   • optional wrong-choice flash (~1.5s)
                 If OQ3=yes → 3 flashes inserted.

[ 0:50 - 0:55 ]  SURVIVAL BEAT            (1 scene)
                 The challenge companion acknowledges the
                 viewer survived. Ambiguous closing line:
                 "Bien hecho. Pero esto apenas empieza."

[ 0:55 - 1:15 ]  ALTERNATE-PATH EPILOGUE  (2–3 scenes)
                 Title card: "Si hubieras elegido a [OTHER]…"
                 Linear, no decisions. The OTHER character's
                 path plays for ~20s. If OTHER = comfort
                 character: a walk through bloody hallways
                 together → small act of kindness → an
                 unexpected gift (e.g. piece of cake).

[ 1:15 - 1:18 ]  END FRAME                (held still)
                 Last frame holds for 2-3 seconds, narrator
                 silent, ambient drone fades. No CTA.
```

Total: **75–85s**.

### 4.2 Asymmetric character roles (the structural twist)

Two roles per video. Which character plays which role is set by the
adapter (and consistent across videos if recurring IP):

- **CHALLENGE companion** — instructs the viewer through 3 trap-like
  sub-decisions. May lie in their instructions. 3 correct = survive.
  The chosen-path experience is tense, transactional.
- **COMFORT companion** — the linear "missed refuge" character. Walks
  beside the viewer. Watches their back. Performs a small act of
  kindness. Their path is the alt-epilogue: linear, no decisions,
  emotionally warmer despite the horror setting.

Both characters appear equally menacing in the cold open. The reveal
of who is who happens only after the choice. **This contrast is the
core engine of the format.**

### 4.3 The 3 sub-decisions (challenge-path mechanics)

Each sub-decision uses identical UI grammar (two buttons, 3s timer,
correct button pulses on resolution). The video always plays the
**correct** branch — the choice is illusory, retention is real.

Adapter writes per sub-decision:
- `setup_narration` — situation the viewer faces (1-2 sentences)
- `companion_instruction` — optional line from the challenge
  companion (may be a deliberate trap)
- `option_a`, `option_b` — action verbs, ≤6 words
- `correct` — "A" or "B"
- `correct_result_narration` — what happens after the correct choice
- `wrong_result_flash` — optional 1.5s glimpse of the bad outcome
  (rendered with red filter + glitch, narration silent)
- `visual_prompt_setup`, `visual_prompt_result`

Trap logic: when the companion gave a hint earlier that's FALSE, the
sub-decisions should reward NOT following their instructions. When
the hint is TRUE, the sub-decisions reward obedience. Adapter enforces
this internal consistency.

### 4.4 The hint mechanic

The first character line of the video is a META hint about the choice
itself. Per OQ2 default, true 50% / false 50% of the time. Per video,
the adapter must:

1. Decide which character speaks the hint.
2. Decide if the hint is true or false (toggled per run).
3. Author the hint line — never breaking the fourth wall too hard;
   the hint sounds like in-fiction warning, not a meta-comment.
4. Keep the challenge/comfort assignment consistent with the hint:
   - **Hint speaker truthful** → speaker is the comfort companion,
     other is the trap, viewer wins by picking the speaker.
   - **Hint speaker false** → speaker is the trap, viewer wins by
     picking the OTHER.

### 4.5 Reddit-story-as-scenario rule

The adapter mines the Reddit post for **5 structural artifacts only**:

| Artifact | Example from a r/nosleep post |
|---|---|
| `setting.location` | "abandoned hospital basement, 1980s decor" |
| `setting.threat_type` | "entity that mimics voices" |
| `setting.atmosphere_details` | 3-5 concrete sensory specifics: "fluorescent flicker", "smell of copper", "rotary phone ringing on loop" |
| `setting.rules` | in-fiction constraints: "the entity can't enter rooms with light", "you must whisper" |
| `setting.tone_keywords` | 3-5 tone words: "claustrophobic", "religious", "70s analog" |

The companions, the hint, the sub-decisions, the alt-path beats are
**all authored fresh** to fit those artifacts. The Reddit story is
the canvas; the format is the brush.

### 4.6 Visual language

- POV-first wherever possible; the camera IS the viewer.
- 35mm vintage lens look. Slight grain.
- Vertical 9:16, 1080×1920.
- Both companion portraits generated FIRST (cheaper Higgsfield image
  model, see §6) → used as `medias` reference in every Seedance call
  to lock face identity.
- Palette by phase:
  - Cold open: blue-grey deep shadows, one warm key light
  - Challenge path: cooling palette, increasing contrast each
    sub-decision
  - Wrong-choice flashes: red tint + glitch (Remotion post-process)
  - Alt-path epilogue: warmer palette, low-contrast, candlelight feel
  - End frame: near-black with subtle ember glow

### 4.7 Audio language

- **Narration** — ElevenLabs `eleven_multilingual_v2`, Spanish neutral.
- **Companion dialogue** — same engine, different voice IDs per
  companion (config-driven, defer voice choice until smoke test).
- **Ambient bed** — single drone track per video at -18dB. 3 candidate
  beds shipped (hallway / forest / room). Selected by setting.
- **Decision-screen audio** — UI tick + low rising tone + dampened
  click. Same every video — sonic brand.
- **Wrong-choice flashes** — narration silent, only a low whoosh +
  one impact stinger.
- **Alt-path epilogue** — narration softer, ambient bed shifts to
  warmer tone (subtle EQ tilt).

---

## 5. Architecture

```
                  ┌──────────────────────────┐
                  │  Make: ingestion         │  daily 08:55 CDMX
                  │  - reddit JSON × 3 subs  │
                  │  - filter + dedupe (DS)  │
                  │  - write GDrive JSON     │
                  │  - POST webhook ─────────┼──┐
                  └──────────────────────────┘  │
                                                ▼
              ┌──────────────────────────────────────────────────┐
              │  Pipeline on Easypanel (Node + TS)               │
              │  Docker container, Express on :3000              │
              │    ├─ adapter.ts       → Anthropic Opus 4.7      │
              │    ├─ characters.ts    → Higgsfield image (1×)   │
              │    │                     [or load from cache]    │
              │    ├─ voice.ts         → ElevenLabs              │
              │    ├─ visuals.ts       → Higgsfield Seedance     │
              │    │                     (refs = char portraits) │
              │    ├─ render.ts        → Remotion render         │
              │    └─ cost-tracker.ts  → costs.jsonl + $14 guard │
              └────────────────────────────┬─────────────────────┘
                                           │
                                           ▼
                              /output/YYYY-MM-DD_slug.mp4
```

---

## 6. Phase plan & commits

| Phase | Deliverable | Smoke test | Commit |
|---|---|---|---|
| 0 | Repo skeleton, `package.json`, `tsconfig.json`, `.env.example`, `config.yaml`, README skeleton | `npm i && tsc --noEmit` passes | `chore: scaffold v2` |
| 1 | Make scenario `creepy-engine-ingestion` via MCP, **disabled** until smoke-tested | Force-run, JSON lands in GDrive | `feat(make): ingestion scenario` |
| 2 | `src/index.ts` Express server + run-folder layout | `curl POST /produce` accepts fixture | `feat(core): webhook + orchestrator` |
| 3 | `adapter.ts` + Zod schema for v2 format + 2-retry loop; `fixtures/` | Adapter on a fixture returns valid two-companion script JSON | `feat(adapter): two-companion script` |
| 4 | `characters.ts` — generate/cache the two companion portraits (Higgsfield image, NOT video); reused across videos if recurring IP | Portrait files written to `/character-portraits/` | `feat(characters): portrait generation + cache` |
| 5 | `voice.ts` — narrator + per-companion voices via ElevenLabs | Dry-run uses cached MP3s | `feat(voice): per-role tts` |
| 6 | `visuals.ts` — Higgsfield Seedance per scene, portraits as `medias`; cache to `visuals.json` | Real call for ONE scene; rerun reuses cache | `feat(visuals): seedance + reference portraits` |
| 7 | Remotion composition: CompanionIntro, Hint, Stakes, POVIntimidation, DecisionScreen (companion + sub), ChallengeBeat, WrongFlash, SurvivalBeat, AltEpilogue, EndFrame | Render fixture end-to-end | `feat(render): two-companion composition` |
| 8 | `cost-tracker.ts` — per-call cost logged, $14 hard abort, monthly total printed | One real run logs a row | `feat(cost): tracking + guard` |
| 9 | Dockerfile + `docker-compose.yml` for Easypanel; `WALKTHROUGH.md` + proof-of-life video | Container builds; Daniel watches the video | `docs: walkthrough + proof + docker` |

---

## 7. Validation rules (Zod-enforced)

- Exactly **2 companions** with `name` (string ≤12 chars), `role`
  (`"challenge"` | `"comfort"`), and `portrait_prompt`.
- Exactly **1 hint** with `speaker` (companion name) and
  `is_truthful` (bool) — `is_truthful` consistent with which
  companion has `role: "challenge"`.
- Exactly **3 sub-decisions** in the challenge path.
- Alt-path epilogue has **0 decisions**, exactly **3 beats** if
  OQ4=improvise (with adapter-written content fitting the setting)
  or the 3 canonical beats if OQ4=lock.
- Total duration ∈ [70, 90] seconds.
- No scene `< 3s` or `> 15s`.
- All button labels ≤ 6 words; all overlays ≤ 8 words.
- All narration in Spanish neutral unless source story is
  English-load-bearing.
- Continuity: every named entity in the chosen path appears in the
  alt-path or vice versa at least once (continuity check).
- Hook text overlay rule lifted (no hook scene in v2).

Adapter retries up to 2× with validation error appended; on 3rd
failure, abort and log.

---

## 8. `config.yaml` shape

```yaml
subreddits: [nosleep, shortscarystories, creepypasta]

ingestion:
  min_upvotes: 500
  min_chars: 800
  max_chars: 4000

adapter:
  model: claude-opus-4-7
  language: es-neutral
  sub_decision_count: 3            # challenge path
  target_duration_sec: 78
  hint_truthfulness_ratio: 0.5     # OQ2

companions:
  mode: recurring                  # "recurring" or "per_video" (OQ1)
  recurring:
    - name: DAITO
      default_role: comfort
      portrait_prompt: |
        "Tall pale figure in a long dark coat, half-shadowed face,
         soft melancholy eyes, period-ambiguous, 35mm portrait,
         high-contrast, photoreal, 9:16 vertical"
    - name: SAITO
      default_role: challenge
      portrait_prompt: |
        "Wiry figure with a wide closed-mouth smile, eyes never
         blink, sharp dark hair, faint scar across cheek, 35mm
         portrait, high-contrast, photoreal, 9:16 vertical"

visuals:
  scene_model: seedance_2_0
  portrait_model: <TBD via models_explore — cheapest image-only model>
  aspect_ratio: "9:16"
  reference_strength: high

flashes:
  enabled: true                    # OQ3
  duration_sec: 1.5

alt_path:
  beats_mode: improvise            # "lock" or "improvise" (OQ4)
  locked_beats:                    # used only if beats_mode == lock
    - "walk_together_through_hallway"
    - "watch_back_protect"
    - "unexpected_gift"

voice:
  provider: elevenlabs
  model: eleven_multilingual_v2
  narrator_voice_id: ErXwobaYiN019PkySvjV
  challenge_voice_id: ErXwobaYiN019PkySvjV   # change per smoke test
  comfort_voice_id:   ErXwobaYiN019PkySvjV   # change per smoke test

render:
  fps: 30
  width: 1080
  height: 1920
  bitrate: 6M

cost_guard_usd: 14                 # hard abort per run (OQ5)
```

---

## 9. Cost model (per video)

Scene/call layout (recurring-IP, flashes enabled):

| Item | Calls | Unit | Est. $ |
|---|---|---|---|
| Adapter Opus 4.7 (+ up to 2 retries) | 1 | ~4k in + 2k out | $0.65 |
| Character portraits | 0 (cached) on steady-state runs; 2 once at IP setup | image-only model | $0 amortized |
| Higgsfield Seedance — cold open & stakes | 4 scenes × ~5s | ~$0.80 | $3.20 |
| Higgsfield Seedance — challenge sub-decisions | 3 × ~2 scenes = 6 | ~$0.80 | $4.80 |
| Higgsfield Seedance — survival beat | 1 | ~$0.80 | $0.80 |
| Higgsfield Seedance — alt-epilogue | 2–3 | ~$0.80 | $2.00 |
| Wrong-choice flashes | 0 (Remotion reuses prior frames + filter) | — | $0 |
| ElevenLabs multilingual | ~9k chars total | $0.30/1k | $2.70 |
| **Total** | | | **~$14.15** |

That overshoots the $14 cost guard at the upper end. Mitigations
(any one closes the gap; ship all three):

- **M1.** First-and-last-frame trick: many "two scenes per sub-decision" can collapse to **1 video** in Seedance with a start_image (reused from prior scene's last frame). Drops 3 Seedance calls (~$2.40).
- **M2.** Cold open uses **2 scenes** instead of 4 (intro + stakes/POV combined into 1 longer clip). Drops 2 calls (~$1.60).
- **M3.** Alt-epilogue uses 2 calls max (intro + reveal). (~$0.80 saved.)

After all three mitigations: **~$9.30/video**. Re-acceptable inside
the $14 guard. Code will default to "all three on" with config knobs.

---

## 10. Failure-mode policy

| Failure | Behavior |
|---|---|
| Adapter validation fail | 2 retries with error appended; on 3rd fail, abort, log raw response |
| Higgsfield credit-out (recovery_tool signal) | Log to `run.log`, abort run, keep `visuals.json` so a retry resumes free scenes |
| Reddit 429 (Make side) | Make retry: exp backoff 3×; skip and try next-best story |
| Remotion OOM | Reduce concurrency to 1, retry once; document workaround in README |
| ElevenLabs 429/5xx | Exp backoff 3×; on fail, mark scene as silent + flag in `run.log` |
| `cost_guard_usd` exceeded mid-run | Abort, persist partial results, write `cost_aborted` entry to `costs.jsonl` |
| Character portrait drift across runs | Lock portraits to disk on first generation; refuse to regenerate without explicit `--reset-characters` flag |

---

## 11. Constraints

- **Anthropic only** for the LLM step. No OpenAI.
- **No invented APIs.** Higgsfield calls via the MCP tools loaded; Anthropic via official SDK with model `claude-opus-4-7`; ElevenLabs via documented HTTP API.
- **Dry-run mode mandatory.** `npm run produce -- --dry-run` runs end-to-end without paid API calls, using fixtures.
- **No ffmpeg direct composition.** Remotion drives all final composition.
- **Secrets in `.env` only.** Provide `.env.example`.
- **README** must include setup, first-run, swap-subreddit instructions, and a troubleshooting section for: (a) Higgsfield credit-out, (b) Reddit rate limit, (c) Remotion render OOM.

---

## 12. What I will NOT do without explicit approval

- Hit any paid API (Anthropic, ElevenLabs, Higgsfield generation) without per-phase approval. `models_explore` and `balance` are free metadata; allowed.
- Activate the Make scenario (built but **disabled** until smoke-tested).
- Push to `main` (only to `claude/creepy-engine-nosleep-RyjW8`).
- Send any WhatsApp message.
- Spend more than `cost_guard_usd` on any single run (enforced in code).

---

## 13. Definition of done

- [ ] `npm run produce` zero-arg → MP4 at `output/YYYY-MM-DD_slug.mp4`
- [ ] Make `creepy-engine-ingestion` exists, scheduled 08:55 CDMX, ready to activate after smoke test
- [ ] MP4 is 1080×1920, 75–85s, has: companion intro with name overlays, hint line, stakes voice-over, POV intimidation, companion choice with 3s bar, 3 sub-decisions with 3s bars, survival beat, alt-path epilogue with title card, held end frame, no loop bait
- [ ] Wrong-choice flashes present (if OQ3=yes) between each sub-decision
- [ ] Real-run cost ≤ $14, logged in `costs.jsonl`
- [ ] `npm run produce -- --dry-run` works without paid API calls
- [ ] `config.yaml` lets Daniel change subreddits, companion roster, sub-decision count, flash toggle, beats mode without touching code
- [ ] Character portraits cached and reused across runs (recurring IP path)
- [ ] Dockerfile + docker-compose deployable to Easypanel
- [ ] `WALKTHROUGH.md` + one proof-of-life video pushed

---

**Awaiting Daniel's answers to §3 OQ1–OQ5 and final "go" to start Phase 0.**
