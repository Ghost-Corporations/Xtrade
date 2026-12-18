# Autosave — detached-45769e8

- Saved: 2026-12-18 04:50:26 EST
- Machine: MacBook-Pro-2
- Repo path: /Users/mac/Projects/smc-trading-bot/.claude/worktrees/clipper-x-structure-infograph-035ce7
- Branch: detached-45769e8 @ 45769e8
- Claude session: 44603b3f-6f7f-4b0f-81d1-6775e6698e21 (SessionEnd)

## Resume
    git fetch origin && git checkout -B detached-45769e8-resume origin/autosave/detached-45769e8

## Uncommitted changes at save time
```
(none)
```

## Last request
d_records()`), grouped, newest first: title + channel + per-target status. (This is the "library / publish status" view — there is no separate queue panel; the pending queue lives on the `/sources` page as `list_source_queue()`.)
  - **Watching** — live/enabled channels (`status().live_channels`) with per-channel enable toggle.
  - Bot status: running + PIDs, name, version; **clips saved** (`clip_stats`), **clip quality** (`latest_quality`), **network quality** (`network_quality`), **setup state** (`setup_state`, per-integration credential/token health).
  - **Setup &amp; integrations** — credential entry + per-account enable toggles (youtube/tiktok/tiktok2/facebook); health report (`/api/health`, ~19s, 20s-cached).
  - **Scheduled posts** — `list_scheduled_posts()` (`bot/scheduler.py`) with cancel.
  - **Open native analytics** — deep links to each platform's studio.
  - **Daily performance (last 14 days)** — `/api/analytics` → `bot/analytics.py::daily_performance(cfg, days=14)` (views/likes via the read-only `YOUTUBE_API_KEY`).
  - **Trends** — `/api/trends` → `trends_by_account()` with refresh.
  - Sources page (`/sources`) — add/remove licensed-source URLs; keyword discovery (`/api/discover`, `bot/discover.py`, yt-dlp, spends no API quota).
- Toggles write back to `config.yaml` via `update_yaml_value()` (`publish.&lt;platform&gt;.enabled`, `raw=True` boolean) or `set_channel_enabled()` (a state file, since `channels:` list items have no key).</result>

## Last Claude reply
I've dispatched three parallel Explore agents to map the ClipperX engine at `/Users/mac/Projects/clipperX`:

1. **Repo structure + end-to-end pipeline** — top-level layout, entry points (supervisor/dashboard/CLI), and the clip's journey from capture → detection → slow-mo → shortform → music → render → publish gates → upload.
2. **`bot/` module inventory** — every module, its responsibility, the call graph, and how clip metadata (sidecars) travels between stages.
3. **Config, channels, automation, assets, tests** — `config.yaml` section tree, publish slots / per-channel overrides, the launchd agents, `assets/music/`, and the test-suite shape.

Once they report back I'll design the infographic (an HTML Artifact showing the engine's architecture — pipeline stages, modules, data flow, and publish gates) and write the plan for your approval.
Agent 1 is back with a detailed pipeline map (19 stages, 11-gate publish stack, entry points, repo layout). Waiting on the `bot/` module inventory and the config/automation agents before I design the infographic.
Agent 2 delivered a full 101-module inventory with the call graph and sidecar data model. Just the config/automation/tests agent left.
