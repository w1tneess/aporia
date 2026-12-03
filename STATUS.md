# STATUS: Aporia

**Frozen: 2026-12-03** (until March 2027)

## Current state
A self-updating philosophical dispatch: every morning (05:30 IST) a GitHub Action publishes one primary passage, one Socratic question and a digest of new philosophy essays. Live at https://aporia-eight.vercel.app (200 on 2026-12-03); the daily dispatch workflow last succeeded on 2026-12-02.

## What works / what's broken
- Works: daily harvest and publish, live site.
- Keeps running during the freeze: the daily workflow commits to `main` every day. If a feed breaks or the Action fails, nobody will notice until March.
- Freeze commit adds `.vercel` to `.gitignore`.

## Remaining work
**Smallest shippable next step**
1. Nothing required; check that the dispatch kept running.

**Later**
- Prune dead RSS feeds found while frozen.
- Use a custom domain (e.g. under advaitachandra.in) instead of `aporia-eight.vercel.app`.

## Resume here
`gh run list -R w1tneess/aporia --limit 10` to see whether the daily dispatch stayed green, then `git pull`.
