# update-impact-measurement

Open-source skill that **attributes movements in search performance to their causes without overclaiming** — whether an algorithm update hit a site or it recovered, separating near-simultaneous updates, controls and before-windows, the rankings-vs-clicks decomposition, AI Overview click loss, Search Console filter coverage and row caps, and migration progress while two hosts are live. The rule every comparison carries: a movement is not a finding until its control has run. How the numbers are collected, and what moved an analytics series outside search, are questions for the published companion [analytics-tracking-implementation](https://github.com/rebelytics/analytics-tracking-implementation). Load it into any MCP-capable AI agent (Claude, Cursor, Codex, n8n, etc.).

Part of the [Open Skill Library](https://github.com/rebelytics/one-skill-to-rule-them-all/blob/main/OPEN-SKILL-LIBRARY.md), the open-source agent skills maintained with Task Observer.

## When it triggers

When a client asks whether an update hit them or they recovered, before attributing a movement in search visibility or traffic to a cause, or when reporting migration progress. Not for how the data is collected — GA4 backfills, tracking specs, consent or tag-delivery audits, conversions stopped in one destination (analytics-tracking-implementation) — nor for movements in analytics series outside search, such as sessions, revenue or conversions across channels (analytics-tracking-implementation), nor for GA4 bot traffic (ga4-bot-traffic-audit).

## What this repo contains

- `SKILL.md` — the control rule every comparison carries, the pointer list, the delivery check run before an attribution or a progress update goes out, and the published companions.
- `references/update-impact.md` — the immediate-after snapshot as a waypoint, the rollout window taken from a dated record (an open update timeline fetched only on your go), structural controls when time cannot separate two causes (a launch during a core update rollout included), control and before-window rules, the rankings-vs-clicks decomposition, AI Overview click loss with the first-party AI-features report beside it, and Search Console filter coverage.
- `references/migration-reporting.md` — reporting while the old and the new host are both live: clicks summed, indexed counts per host, matched windows, absolute change, control domains.
- `references/ceilings.txt` — line ceilings for the reference files, read by the skill-bundle validator.
- `LICENSE` — CC BY 4.0.

Published companions named in the skill: [analytics-tracking-implementation](https://github.com/rebelytics/analytics-tracking-implementation), [redirect-verification](https://github.com/rebelytics/redirect-verification), [site-migration-planning](https://github.com/rebelytics/site-migration-planning) and [ga4-bot-traffic-audit](https://github.com/rebelytics/ga4-bot-traffic-audit).

## Install

Install the whole skill directory — `SKILL.md` and `references/` must travel together — into your MCP-capable agent's skills directory, following the client-specific path, and restart the client.

## Contributing

Open an issue or a PR at [github.com/rebelytics/update-impact-measurement](https://github.com/rebelytics/update-impact-measurement).

## Credits

- Original author: [Eoghan Henn](https://www.rebelytics.com) / [LinkedIn](https://www.linkedin.com/in/eoghanhenn)

## License

CC BY 4.0 — the licence text is in [LICENSE](./LICENSE): the full legal code, unmodified, as Creative Commons publishes it; the [human-readable summary](https://creativecommons.org/licenses/by/4.0/) says what it allows. Use it, fork it, adapt it, monetise it. Keep the attribution.

Copyright (c) 2026 Eoghan Henn / rebelytics.com
