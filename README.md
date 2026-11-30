<div align="center">

# WARDOGS FPS Optimizer

**Measure first, change second, undo anything.** A portable Windows tool that tells you
whether your stutter is your hardware — or your driver.

<!-- replace VictorShoutNet when the account is known -->

[![Download](https://img.shields.io/badge/download-latest%20build-b08a4a?style=flat-square)](https://VictorShoutNet.github.io/wardogs-optimizer/)
[![Site](https://img.shields.io/badge/site-landing%20page-6f7d55?style=flat-square)](https://VictorShoutNet.github.io/wardogs-optimizer/)
[![Version](https://img.shields.io/badge/version-1.0.0-d8c9a8?style=flat-square)](https://VictorShoutNet.github.io/wardogs-optimizer/)
[![License](https://img.shields.io/badge/license-MIT-8a8577?style=flat-square)](LICENSE)

</div>

## About

On 23 November the WARDOGS developers confirmed what players had already suspected: NVIDIA
driver builds **621.14**, **621.24** and **621.35** cause stutter and frame drops. If you
are on one of them, the fault is the driver — not your GPU, and not the preset you spent an
evening tuning.

WARDOGS FPS Optimizer checks your driver, records real frame times, and applies a short list
of Windows and GPU changes you can reverse with one click. It is a diagnostic tool with a
tuning panel attached, not a button that promises forty frames. Everything it touches has its
original value stored in a plain file next to the program.

## What it does

| Feature | What you get |
| --- | --- |
| GPU profile manager | Saves and switches complete GPU profiles — power limit, clock offsets, fan curve notes — so a clean and a tuned setup can be compared, and you keep the one that holds frame time. |
| Process priority | Pins the game to high priority, pushes background CPU hogs down, and lists every process it moved with a one-click undo. |
| Frametime analyzer | Records real frame times and reports average FPS, 1% and 0.1% lows with a frame-time graph. |
| Driver checker | Flags the three NVIDIA builds confirmed broken on 23 November and names the version to roll back to. |
| Reversible Windows tweaks | A short documented list, each setting stored with its original value before it changes. |
| Portable and offline | One folder, no installer, no account, no telemetry, no background service. |

## How it works

1. **Check the driver.** No point tuning anything on a build the developers have already
   called broken.
2. **Record a session.** Play normally for fifteen minutes, then stop. You get average
   FPS, 1% and 0.1% lows, and a graph of every spike.
3. **Change one thing.** One profile or one tweak — not five at once.
4. **Keep or undo.** If the lows improved, keep it. If not, restore the stored originals.

## Why local-only matters

- No account, nothing to sign into.
- No telemetry and no network code path.
- No background service; closing the window closes the tool.
- No installer: copy the folder to a USB stick and it still runs.
- Every change is reversible, so deleting the folder leaves no residue.

## Requirements

| | |
| --- | --- |
| OS | Windows 10 or 11, 64-bit |
| GPU | Any DirectX 11 card; the driver checker covers NVIDIA |
| Rights | Administrator, through the standard UAC prompt |
| Disk | Under 40 megabytes |
| Runtime | None; the build is native |
| Network | Not required |

## Download

Current build: **https://VictorShoutNet.github.io/wardogs-optimizer/**

The landing page carries the archive password and the launch note — unzip with the password,
then right-click the program and choose **Run as administrator**. Elevation is needed for
process priority and driver profile entries; the tool never elevates itself quietly.

## FAQ

<details>
<summary>My game stutters — is it the NVIDIA driver?</summary>

Possibly. The developers confirmed on 23 November that **621.14**, **621.24** and **621.35**
cause stutter in WARDOGS. If you are on one of those, roll back before changing anything
else. If you are not, the analyzer shows whether spikes are regular (frame pacing, driver) or
random (CPU contention, heat).
</details>

<details>
<summary>Why does it need administrator rights?</summary>

Changing another process's priority and reading GPU profile entries both require elevation.
The request is the normal Windows UAC prompt. Decline it and the driver check and analyzer
still work; only priority and tweaks are limited.
</details>

<details>
<summary>Can I undo everything?</summary>

Yes. Every change stores its original value inside the tool's folder, and single-item or full
restore is available. Undo before deleting the folder — that is where the originals live.
</details>

<details>
<summary>Will it give me more FPS?</summary>

Sometimes, and usually less than people hope. It helps most when background processes steal
CPU or a driver misbehaves. On a GPU-bound machine the honest gain is smoother frame time,
not a higher average.
</details>

<details>
<summary>Does it work on a low-end PC or laptop?</summary>

That is largely who it is for. On a laptop, thermals will matter more than any tweak, and the
graph will show that as a widening line rather than a stable average.
</details>

<details>
<summary>Does it install anything or phone home?</summary>

No. No account, no telemetry, no update check, no network access. It is one portable folder
that runs offline, and the only download is the archive you take from the landing page.
</details>

## Keywords

WARDOGS FPS Optimizer, WARDOGS fps boost, WARDOGS performance, WARDOGS stutter fix, frame pacing,
frametime analyzer, NVIDIA 621.14, 621.24, 621.35, GPU profiles, process priority, portable PC
optimizer, low-end PC gaming.

## Disclaimer

WARDOGS is a trademark of its respective owners. This is an unofficial fan project, not
affiliated with or endorsed by the game's developer or publisher. Provided as is under the
MIT license, without warranty. Use it at your own risk.