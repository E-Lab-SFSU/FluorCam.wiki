# Project Goals

## Primary objective

Develop a fluorescence-capable version of StentorCam that excites **GFP** in GFP-tagged *Drosophila* eggs and captures the emitted light with high signal-to-noise ratio using a sensitive astronomy camera.

## Sample and optics

Source: Ray (Dr. Raymond Esquerra), team chat, 19 Dec 2026.

| | Detail |
|---|---|
| Fluorophore | GFP |
| Samples | GFP-tagged *Drosophila* eggs from the Nystul lab (UCSF), laid on grape-juice medium |
| First test sample | A plate of GFP protein in the medium with no eggs. Ray will ask someone to prepare it. Gives a fairly stable fluorescent target for tuning excitation and detection before working with live samples |

**FluorCam v1 optics (the baseline we start from).** This project is FluorCam v2. What we know of v1 comes from Ray's summary; how well v1 is documented is not yet known (see [Bringup](Bringup)).

| Path | v1 part |
|---|---|
| Excitation | 488 nm laser diode, 5 mW |
| Emission | Edmund Optics 525/15 nm bandpass filter. The earliest build used stacked Roscolux #312 gels instead |

**Open to change.** Ray is open to other optical solutions. The lab has LED sources that may work better than the laser: no laser speckle, and possibly more uniform illumination. LEDs may need extra lenses, and we can order inexpensive acrylic lenses once we know what we need.

## Core technical goals

- **Targeted excitation:** Deliver controlled, wavelength-specific excitation light matched to GFP's absorption (v1: 488 nm laser; candidate: blue LEDs, with lenses as needed), aiming for even illumination across the sample without speckle.
- **Spectral separation and signal purity:** Use optical filtering (excitation/emission filters and/or dichroic optics) to exploit the Stokes shift: pass GFP emission (v1: 525/15 nm bandpass) while rejecting intense scattered excitation light and stray background.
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
- Choose and tune excitation and emission optics against the GFP test plate before imaging eggs.
- Continue basic hardware/software bringup so imaging and motion become usable (see [Bringup](Bringup)).

## Success criteria

- Temperature and uptime (and similar easy signals) are collected as JSONL and can be plotted.
- Every member can open the latest published Campaign 1 run under `data/campaigns/health-logging/runs/` after `git pull`.
- Campaign 2 first-light: at least one non-saturated frame with recorded exposure/gain; small preview publishable under `data/campaigns/imaging/runs/`.
- The team can tell whether the instrument stayed healthy between lab sessions without relying only on ad-hoc checks.
- Longer term: excitation and emission optics tuned on the GFP test plate, then used to image GFP-tagged *Drosophila* eggs, with the GFP signal clearly above background.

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
