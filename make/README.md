# Make scenario — creepy-engine-ingestion

Daily 08:55 CDMX pull from r/nosleep / r/shortscarystories /
r/creepypasta → filter → dedupe → write to Drive → POST webhook.

## Live IDs (us1.make.com)

| Resource          | ID                                        | Notes                                     |
| ----------------- | ----------------------------------------- | ----------------------------------------- |
| Organization      | `1785609`                                 | "My Organization"                         |
| Team              | `721290`                                  | "My Team"                                 |
| Folder            | `319083`                                  | `creepy-engine`                           |
| Data structure    | `280101`                                  | `creepy-engine-seen-post`                 |
| Data store        | `86458`                                   | `creepy-engine-seen-posts` (10 MB)        |
| Scenario          | `4750319`                                 | **inactive** until smoke test passes      |
| GDrive connection | `4092043`                                 | FlowState (`google-restricted`, contacto@)|
| GDrive Shared Drv | `0AAqtkt_XPcOwUk9PVA`                     | hosts the incoming folder                 |
| GDrive folder     | `1pfPy_RiFAeqs6PlGc_rEETnng6dzu6Dt`       | `creepy-engine-incoming` (in glassway)    |

Edit URL: https://us1.make.com/1785609/scenarios/4750319/edit

## Pre-activation checklist

1. **Share folder** `creepy-engine-incoming` with
   `contacto@flowstateai.com.mx` as **Editor**. Without this the Drive
   write step (module 8) will fail. The folder lives in your glassway
   Shared Drive; the Make Drive module authenticates as contacto@.
2. **Manual smoke run**: open the scenario in Make UI → click "Run once".
   - Expected: module 8 writes a `.txt` file to the incoming folder.
   - Expected: module 9 adds one record to data store `86458`.
   - Expected: module 10 POSTs to the placeholder URL and fails
     gracefully (DNS error) — that's fine, `stopOnHttpError: false`.
3. **Activate**: only after smoke run is green, flip the scenario active
   in the Make UI.

## Replace the webhook URL in Phase 9

Module 1 (SetVariables) holds `webhook_url` =
`https://creepy-engine.placeholder.invalid/ingest/story`. After
Easypanel deploy, replace it with the real URL.

Either edit in the Make UI (Module 1 → Edit → update the `webhook_url`
variable), or via API by re-running this repo's blueprint with the new
value baked in.

## Flow

```
1  SetVariables (user_agent, webhook_url, webhook_secret)
2  Iterator: subreddits  [nosleep, shortscarystories, creepypasta]
3  HTTP GET https://www.reddit.com/r/{{2.sub}}/top.json?t=day&limit=25
4  Iterator: posts in {{3.data.data.children}}
5  Aggregator (feeder=2) with filter:
     - over_18 = false
     - stickied = false
     - is_self = true
     - ups >= 500
     - 800 <= length(selftext) <= 4000
6  SetVariable "top" = first(sort(5.array; "desc"; "data.ups"))
     (only if length(5.array) > 0)
7  Data Store ExistRecord by key = {{6.top.data.id}}
8  Drive: createAFileFromText (only if 7.exist = false)
     filename: YYYY-MM-DD_{post_id}.txt
     parent:   creepy-engine-incoming
9  Data Store AddRecord key = {{6.top.data.id}}
     fields: subreddit, title, ups, ingested_at
10 HTTP POST {{webhook_url}}
     body: post_id, subreddit, ups, gdrive_file_id, ingested_at
```

## Rebuild from blueprint

If you ever blow away the scenario, recreate it from
`blueprint.json` via the Make MCP:

```
scenarios_create
  teamId: 721290
  folderId: 319083
  blueprint: <contents of blueprint.json>
  scheduling: <embedded in blueprint.json>
  confirmed: true
```
