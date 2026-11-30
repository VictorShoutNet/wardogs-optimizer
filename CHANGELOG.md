# Changelog

All notable changes to WARDOGS FPS Optimizer are recorded here. The format is
plain and chronological; versions are numbered as `major.minor.patch`.

## [1.0.0] — November 2026

First public release. Windows 10 and 11, 64-bit.

### Added

- GPU profile manager: saves and switches complete GPU and driver profiles,
  including power limit, clock offsets and fan curve notes, so a clean profile
  and a tuned one can be compared against the same workload.
- Process priority control: pins the game to high priority and moves background
  CPU hogs to a lower class, with a per-session record of every process it
  touched and a one-click undo.
- Frametime analyzer: records real frame times during a session and reports
  average FPS, 1% lows and 0.1% lows alongside a frame-time graph, so a change
  can be judged on data instead of the FPS counter.
- Driver checker: flags the NVIDIA driver builds the WARDOGS developers
  confirmed as broken on 23 November — 621.14, 621.24 and 621.35 — and names the
  version to roll back to.
- Reversible Windows tweaks: a short, documented list of Windows and GPU
  settings, each with its original value stored so one click restores it.
- Portable and offline operation: one folder, no installer, no account, no
  telemetry, no background service.
- Reversible changes with stored original values.
- Native build, no runtime dependencies.