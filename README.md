# FlightAssistant GitHub Action Demo

Live showcase repository demonstrating [`Loopie-labs/flightassistant-action`](https://github.com/Loopie-labs/flightassistant-action) end-to-end on PX4 `.ulg` and ROS 2 `.mcap` flight logs.

> **Status:** Private staging repo. Verify all workflows and demo PRs with a dedicated demo account before flipping visibility to public.

## What's Demonstrated

| Workflow | Action | What it shows |
| --- | --- | --- |
| [`.github/workflows/pr-flight-gate.yml`](.github/workflows/pr-flight-gate.yml) | `Loopie-labs/flightassistant-action@v2` | `changed-only` PR gating, `fail-if` compound rules, expiring waivers (`.flightassistant/waivers.json`), tagged baseline diffs, PR summary comment, and archived `eval.json` job artifact |
| [`.github/workflows/sitl-companion-gate.yml`](.github/workflows/sitl-companion-gate.yml) | `Loopie-labs/flightassistant-action@v2` | Dual-log PX4 `.ulg` + ROS 2 `.mcap` analysis with local bulk-sensor stripping on the runner |
| [`.github/workflows/promote-baseline.yml`](.github/workflows/promote-baseline.yml) | `Loopie-labs/flightassistant-action@v2` | Promoting a clean flight on `main` to `.flightassistant/baselines.json` (`tag:main/x500`) |
| [`.github/workflows/fleet-drift-digest.yml`](.github/workflows/fleet-drift-digest.yml) | `Loopie-labs/flightassistant-action/fleet@v2` | Weekly scheduled fleet drift check, Step Summary digest, optional Slack/Discord webhook, and deduplicated `fleet-drift` GitHub Issues |

## Setup (Before Making Public)

1. Merge [PR #3](https://github.com/Loopie-labs/flightassistant-action/pull/3) in `Loopie-labs/flightassistant-action`, tag `v2.2.0`, and move the `v2` tag so `@v2` includes `waivers-file`, `promote-baseline`, `eval-json-path`, and `/fleet`:
   ```bash
   git checkout main && git pull
   git tag -a v2.2.0 -m "v2.2.0: eval-json-path and fleet drift sub-action"
   git tag -fa v2 -m "Move v2 to v2.2.0"
   git push origin v2.2.0 && git push --force origin v2
   ```
2. Add repository secrets in **Settings → Secrets and variables → Actions**:
   - `FLIGHTASSISTANT_API_KEY` — API key for a dedicated demo account (Team plan if showcasing `fleet-drift-digest.yml`).
   - `FLIGHTASSISTANT_WEBHOOK_URL` *(optional)* — Slack or Discord webhook for the fleet digest demo.
3. Run **Promote baseline** (`workflow_dispatch`) once to populate `.flightassistant/baselines.json`.
4. Open 2 showcase PRs (e.g., one adding a high-vibration `.ulg` to show a red CI gate + PR comment, and one clean/waived PR to show a green gate + baseline diff + `eval.json` artifact).
5. Run **Weekly fleet drift digest** (`workflow_dispatch`) once to generate a real deduplicated `fleet-drift` issue on the Issues tab.
6. Flip repository visibility to **Public** and link it from `flightassistant-action/README.md` and the GitHub Marketplace listing.
