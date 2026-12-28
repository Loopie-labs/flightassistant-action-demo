# FlightAssistant GitHub Action demo

Working examples of [`Loopie-labs/flightassistant-action`](https://github.com/Loopie-labs/flightassistant-action): it checks PX4 flight logs in CI and watches a fleet for drift.

## See it in action

- [A pull request that passes](https://github.com/Loopie-labs/flightassistant-action-demo/pull/2): a clean flight, compared with the baseline in a comment.
- [A pull request that fails](https://github.com/Loopie-labs/flightassistant-action-demo/pull/3): [PX4's sample flight](https://logs.px4.io) with an IMU fault. The gate goes red and lists the findings.
- [A fleet drift issue](https://github.com/Loopie-labs/flightassistant-action-demo/issues/1): opened and kept up to date by the scheduled check.
- [Workflow runs](https://github.com/Loopie-labs/flightassistant-action-demo/actions), with each report attached as an artifact.

## Workflows

| Workflow | Runs on | What it does |
| --- | --- | --- |
| [PR flight gate](.github/workflows/pr-flight-gate.yml) | Pull requests and pushes to `main` that change `flight-logs/` | Checks the new logs, enforces required telemetry coverage (`require-checks`), fails on a high or critical finding, applies [waivers](.flightassistant/waivers.json), compares with the baseline, uploads gate-aware SARIF to Code Scanning, and comments on the pull request (with a 1-click Web Chat investigation link on failure) |
| [SITL dual-log gate](.github/workflows/sitl-companion-gate.yml) | Pull requests that change `sitl-logs/`, or by hand | Checks a PX4 log together with its ROS 2 MCAP companion log |
| [Verify a fix](.github/workflows/verify-fix.yml) | By hand | Verifies that a post-fix flight log resolves a confirmed verdict recorded on an earlier incident (`/verify@v2`) |
| [Promote baseline](.github/workflows/promote-baseline.yml) | By hand | Saves a clean flight as the `main/x500` baseline |
| [Fleet drift digest](.github/workflows/fleet-drift-digest.yml) | Mondays at 14:00 UTC, or by hand | Checks every vehicle for drift and keeps one issue for each drifting one |

## Use it in your own repository

1. Copy the workflows you want.
2. Create an API key at [flightassistant.app](https://flightassistant.app) and add it as the repository secret `FLIGHTASSISTANT_API_KEY`. The fleet check needs a Team plan.
3. Optional: add a Slack or Discord webhook as `FLIGHTASSISTANT_WEBHOOK_URL` for the fleet digest.
4. Put your logs in `flight-logs/`, then run **Promote baseline** once on a clean flight.

A pull request from a fork gets no secrets, so the flight checks cannot run on it.

All inputs and outputs are in the [action's README](https://github.com/Loopie-labs/flightassistant-action#readme).

## License

See [LICENSE](LICENSE).
