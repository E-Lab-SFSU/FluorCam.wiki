# Project Goals

## Problem

FluorCam is an automated fluorescent imaging instrument on a 3D-printer motion stage. The bench can stay reachable for long stretches (recently ~19 hours), but we still lack continuous visibility into system health. Without logs and basic telemetry, bringup and debugging stay anecdotal.

## Aims

- Stand up **system log and health monitoring** for the instrument.
- Collect easy-to-plot temperatures from the printer (bed and head), Raspberry Pi, and camera (presumed available).
- Record **instrument uptime** and other easy lifts that help us see stability over time.
- Continue basic hardware/software bringup so imaging and motion become usable (see [Bringup](Bringup)).

## Success criteria

- Temperature and uptime (and similar easy signals) are collected and can be plotted.
- The team can tell whether the instrument stayed healthy between lab sessions without relying only on ad-hoc checks.
- `{SUCCESS_CRITERIA_LONGER_TERM}`

## First useful outcome (MVP)

A minimal logging / health path that records printer bed/head temps, Pi (and presumed camera) temps where available, and instrument uptime — enough to plot and review after multi-hour runs.

## In scope

- System log and health monitoring
- Temp collection (printer bed/head, RPi, camera if available)
- Uptime and other easy-lift telemetry
- Basic bringup work tracked on [Bringup](Bringup)

## Out of scope

- Full science imaging pipeline and publication workflow: `{OUT_OF_SCOPE_DETAIL}`
- Invented logging architecture or stack choices until the team picks them
