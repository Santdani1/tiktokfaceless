# tiktokfaceless

Autonomous content engine that adapts r/nosleep stories into 60–90s
vertical "fake-interactive" creepy videos for TikTok / Reels.

> Repository scaffold. Active development happens on feature branches —
> see open PRs.

## Current state

- `main`: empty scaffold
- `claude/creepy-engine-nosleep-RyjW8`: in-progress build (planning
  phase). See [PR](../../pulls?q=is%3Apr) and `PLAN.md` on that branch.

## Pipeline (planned)

```
Make: ingestion (daily 08:55 CDMX)  →  Easypanel container
  - Reddit JSON × 3 subs                - adapter (Claude Opus 4.7)
  - filter + dedupe                     - voice (ElevenLabs)
  - POST webhook ──────────────────►    - visuals (Higgsfield Seedance)
                                        - render (Remotion)
                                        - cost-tracker
                                          │
                                          ▼
                              /output/YYYY-MM-DD_slug.mp4
```

See `PLAN.md` on the active branch for the full architecture, cost
model, and phase breakdown.
