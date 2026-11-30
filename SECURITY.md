# Security Policy

WARDOGS FPS Optimizer runs entirely on the machine it is started on. It does
not talk to a server, does not ship a background service, and does not collect
telemetry. This document describes what the tool is allowed to touch, so you
can judge for yourself before running it.

## Reporting a Vulnerability

Open a regular issue in this repository and put "security" in the title. Please
describe the version you tested (1.0.0 is the current one), the Windows build,
and the exact steps that reproduce the problem. Do not attach crash dumps that
contain personal paths.

You can expect a first reply within 48 hours. If the report turns out to be
exploitable, we will confirm the affected versions, publish a fix, and credit
you in the CHANGELOG unless you ask us not to.

For anything that could be actively abused before a fix exists, say so in the
issue title and keep the technical details out of the public thread until we
have replied.

## Scope

In scope — what the tool does by design:

- Reads and edits local Windows settings that affect frame pacing: process
  priority, GPU driver profile entries, and a short documented list of system
  and GPU options.
- Writes launch options for the game executable.
- Stores the original value of every setting it changes, so a single click
  restores it. Rollback works even months later, because the stored values live
  next to the tool in its own folder.
- Requests administrator rights through the standard Windows UAC prompt. The
  tool never elevates itself silently and never asks you to disable UAC.

Out of scope — what the tool will never do:

- Inject DLLs into the game process.
- Read or write the game's memory.
- Modify, replace, or patch game files.
- Access the network: no update checks, no license servers, no crash uploads.
- Collect telemetry, analytics, hardware IDs, or usage statistics.
- Install a driver, a service, or anything that starts with Windows.

If you find behaviour that contradicts this list, that is a security issue and
we want to hear about it.

## Verifying a build

Every release archive contains the executable and a short readme. The archive
password is printed on the landing page. Because the tool is portable, you can
copy the folder to a machine that is offline, run it, and watch the network tab
of any monitoring tool stay quiet.