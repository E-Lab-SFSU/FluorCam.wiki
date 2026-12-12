# Project Goals

## Primary objective

Develop a fluorescence-capable version of StentorCam that excites target fluorophores and captures their emitted light with high signal-to-noise ratio using a sensitive astronomy camera.

## Core technical goals

- **Targeted excitation:** Deliver controlled, wavelength-specific excitation light (e.g., via LEDs or filtered sources) matched to the absorption band of the target fluorophore rather than broadband illumination.
- **Spectral separation and signal purity:** Use optical filtering (excitation/emission filters and/or dichroic optics) to exploit the Stokes shift—transmitting the longer-wavelength fluorescence emission while rejecting intense scattered excitation light and stray background.
- **Low-light emission capture:** Leverage the high sensitivity, low noise, and linear dynamic range of an astronomy-grade imaging sensor (CCD/CMOS) to resolve faint biological fluorescence signals.
- **StentorCam compatibility:** Maintain the accessible, modular architecture of the StentorCam platform while adapting its optics, light-tightness, and acquisition workflow for fluorescence imaging.

## Problem

FluorCam is an automated fluorescence imaging instrument on a 3D-printer motion stage. The bench can stay reachable for long stretches (recently ~19 hours), but we still lack continuous visibility into system health. Without logs and basic telemetry, bringup and debugging stay anecdotal. Camera control must also prove first photons before science imaging.

## Aims

Near-term campaigns serve the primary fluorescence-imaging objective above.

- Stand up **system log and health monitoring** for the instrument ([Campaign-Health-Logging](Campaign-Health-Logging)) — **Campaign 1**.
- Collect easy-to-plot temperatures from the gantry (bed and head via Moonraker), Raspberry Pi gateway, and camera when available.
- Record **instrument uptime** and network/reset events so stability is visible between sessions.
- Publish run artifacts under **`data/campaigns/`** in git so all members can review with `git pull` (no Connect required for review). Teams stays coordination-only.
- Advance **imaging** ([Campaign-Imaging](Campaign-Imaging)) — **Campaign 2**: first-light (SDK + non-saturated grab + small preview), then later science/bulk (metadata-only in git).
- Continue basic hardware/software bringup so imaging and motion become usable (see [Bringup](Bringup)).

## Success criteria

- Temperature and uptime (and similar easy signals) are collected as JSONL and can be plotted.
- Every member can open the latest published Campaign 1 run under `data/campaigns/health-logging/runs/` after `git pull`.
- Campaign 2 first-light: at least one non-saturated frame with recorded exposure/gain; small preview publishable under `data/campaigns/imaging/runs/`.
- The team can tell whether the instrument stayed healthy between lab sessions without relying only on ad-hoc checks.
- `{SUCCESS_CRITERIA_LONGER_TERM}`

## First useful outcomes

1. **Campaign 1 MVP:** Logging / health path recording gantry bed/head temps, Pi (and camera when available) temps, and instrument uptime — enough to plot and review after multi-hour runs, with artifacts in git `data/`. **Status:** first run published (`2026-12-12-0014`).
2. **Campaign 2 first-light MVP:** SDK + one sub-saturation grab. **Status:** first photons 11 Dec 2026; formalize preview publish under `imaging/runs/`.

## In scope

- System log and health monitoring (Campaign 1)
- Imaging, including first-light (Campaign 2)
- Temp collection (gantry heaters, RPi, camera if available)
- Uptime, network, and reset event telemetry
- Append-only JSONL on the gateway; offline plot; git publish under structured `data/`
- Documented git-pull deploy to the gateway
- Basic bringup work tracked on [Bringup](Bringup)

## Out of scope

- Full science imaging pipeline and publication workflow: `{OUT_OF_SCOPE_DETAIL}`
- Microsoft Teams / OneDrive as a data path
- Committing raw/processed imaging stacks to GitHub (Campaign 2 later phases: metadata only under `data/campaigns/imaging/`)
- Prometheus/Grafana or a live gateway dashboard as MVP (dashboard is Campaign 1 stretch only)
- GitHub Actions push-to-Pi CI/CD this campaign
