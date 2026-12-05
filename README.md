# Airport Map Learn

A Codex skill for inspecting and measuring airport layouts in Google Earth Pro,
with X-Plane 12 as the current simulator test environment.

## Status

Version **2-candidate**. The preserved Version 1 baseline is tagged `v1`.
The current trial uses X07 Lake Wales Municipal Airport.

Demonstrated: saved inspection views, central clarification close-ups, native
geographic drawing export, length agreement with Pro, and a visual reopening
check. Repeat-selection consistency and independent absolute alignment remain
pending. Airport-wide coverage and simulator implementation are incomplete.
See [the trial standards record](tests/X07-standards-2026-12-03.txt) and the
[December 4 reference-gate results](tests/X07-reference-gates-2026-12-04.txt).
The latter records parking/line corrections and successful static checks.
The [December 5 continuation](tests/X07-test-candidate-2026-12-05.txt) records the
installed local candidate; WED validation, final live sweep and simulator
acceptance remain pending. Version2 remains a candidate.

## Using the skill

Copy `SKILL.md`, `agents/`, and `references/` together into your authorized local
Codex skill folder named `airport-map-learn`. Retain the ownership notice.
Start with [SKILL.md](SKILL.md); measurement details are in
[manual-mapping.md](references/manual-mapping.md).

This repository contains instructions and test findings. Imagery, local machine
configuration, credentials, generated airport geometry, and simulator packages
are kept outside it. Future API development is a separate phase.

## Ownership

Copyright (c) 2026 Jayson (GitHub: jayflocode). All rights reserved.
This repository is proprietary; see [LICENSE](LICENSE).
