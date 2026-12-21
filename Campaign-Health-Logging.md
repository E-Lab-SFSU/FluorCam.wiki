# Campaign 1: Instrument health logging

Near-term campaign to collect instrument health (temps, uptime/reset events, network), publish small text/plot run bundles in git, and deploy collector software to the gateway without a full CI-to-Pi pipeline.

Tech design: [docs/health-logging.md](https://github.com/E-Lab-SFSU/FluorCam/blob/main/docs/health-logging.md) · Deploy: [docs/deploy-gateway.md](https://github.com/E-Lab-SFSU/FluorCam/blob/main/docs/deploy-gateway.md) · Data: [data/campaigns/health-logging/](https://github.com/E-Lab-SFSU/FluorCam/tree/main/data/campaigns/health-logging) · Instrument: [instrument/](https://github.com/E-Lab-SFSU/FluorCam/tree/main/instrument)

Related: [Campaign 2 — Imaging](Campaign-Imaging) (first-light phase started same session, 11 Dec 2026).

## Goals

- Record temperatures from every available source (gateway Pi, gantry heaters via Moonraker, SPI-XI host if present, camera if SDK exposes temp).
- Record uptime and reset/network events (boot, soft reset, Wi-Fi watchdog reconnect, gantry link, Moonraker/Klipper state).
- Append telemetry as JSONL on the gateway; publish under **`data/campaigns/health-logging/runs/`** so **all members** review with `git pull` (no Raspberry Pi Connect required for review).
- Validate each probe and logging feature with unit tests (fixtures) and optional live bench tests.

Microsoft Teams is for **coordination only** — never for instrument dataflow.

## Who can monitor / who can deploy

| Need | Who | How |
|------|-----|-----|
| Review health (temps, uptime, network) | **All members** | `git pull` → `data/campaigns/health-logging/runs/<stamp>/` (`manifest.json`, `health.jsonl`, `plot.png`, `SUMMARY.md`) |
| Deploy / restart collector, live debug | Connect-holder **or** anyone on lab router LAN | [deploy-gateway.md](https://github.com/E-Lab-SFSU/FluorCam/blob/main/docs/deploy-gateway.md) |
| Push published runs from gateway | Operators with shared git credentials on the Pi | `health sync --prepare` then `git push` (see [Meeting-Notes-2026-12-11](Meeting-Notes-2026-12-11)) |
| Remote shell without being in lab | Connect-holder; tailnet admins (Tailscale, 21 Dec 2026) | [Remote Access](Remote-Access); other levels `{TBD}` |
| Edit code / run unit tests | All members | GitHub; `pytest` on a laptop (no Pi required) |

## Ops actions

| Action | Status | Notes |
|--------|--------|-------|
| Invite all members to Raspberry Pi Connect on gateway | `{TODO}` | Improves deploy/debug; **not** required for campaign review |
| Run `python -m health validate` on gateway (all required sensors PASS) | Done | Deploy script runs validate; used for first deploy |
| First end-to-end deploy via `scripts/deploy-gateway-health.sh` | Done | 11 Dec 2026 session |
| Publish first multi-hour run under `data/campaigns/health-logging/runs/` | Done | `2026-12-12-0014` (902 records; 11–12 Dec UTC) |
| Shared key so Nehemiah can push from gateway | Done | Meeting 11 Dec |
| Non-Connect member confirms they can open a run after `git pull` | `{TODO}` | Campaign access check |

## Phases

| Phase | Scope | Status |
|-------|-------|--------|
| 0 | Wiki + docs + package scaffold + deploy doc/script | Done |
| 1 | Sensor probes + validation tests | Done (unit); live markers for bench |
| 2 | Uptime / reset / network events | Done |
| 3 | Continuous collector + proven deploy | Done — collector deployed on gateway |
| 4 | Plot + git `data/` publish; campaign DoD | Done — first run published (`2026-12-12-0014`) |
| 5 (stretch) | Static HTML dashboard (`python -m health dashboard`) | Implemented (stretch) |

## Definition of Done (core)

- Temps from every **available** source + uptime/network events in JSONL
- Per-feature unit tests; live markers documented
- ≥ several-hour run with plot + JSONL under `data/campaigns/health-logging/runs/` on GitHub
- Deploy procedure documented and used once
- No Teams/OneDrive data path
- Dashboard **not** required

## Sensor inventory

| Source | Samples | Events | Availability |
|--------|---------|--------|--------------|
| Gateway Pi | SoC temp, throttled bits | boot / soft_reset / power_loss_suspected / throttled | Probe in repo |
| Network | gantry ping RTT; campus ping | wifi reconnect; link up/down | Probe in repo |
| Gantry / Moonraker | extruder, heater_bed | unreachable; Klipper state | Probe in repo |
| SPI-XI host | host thermal (if present) | host reboot (if queryable) | Optional / graceful skip |
| Camera | cooler/sensor temp if SDK | USB present/absent | Optional / graceful skip |
