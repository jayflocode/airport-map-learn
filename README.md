# Airport Map Learn

A Codex skill for inspecting and measuring airport layouts in Google Earth Pro,
with X-Plane 12 as the current simulator test environment.

## Background and purpose

Jayson (jayflocode) is a **student pilot who has flown at Lake Wales Municipal
Airport (X07)**. He noticed inaccuracies in its simulator representation and
initiated the scenery-improvement project. This skill grew from the need for a
repeatable way to inspect imagery, identify omissions and verify corrections.

His goal is to complete and validate the X07 airport work, then upload the final
scenery to the **X-Plane Scenery Gateway** so other pilots can benefit from better
accuracy. The skill is now 4-candidate; the scope rules await a live test on one X07 feature; the current local airport build
has outstanding checks and has not been submitted or accepted by Gateway.

## Project roles and tools

Developed collaboratively by **Jayson (jayflocode)** and **Engineer, an OpenAI
Codex coding agent**, using Codex in the Windows desktop workspace.

- **Jayson - project owner and product lead:** identified the accuracy problem,
  set priorities, supplied observations and simulator feedback, and serves as
  the test pilot for acceptance of the separate airport candidate.
- **Engineer / Codex - research and implementation:** investigates, measures,
  writes and refines the workflow and supporting code, performs technical
  checks, and records evidence, deficiencies and remaining work.

| Tool | Actual use in the X07 skill trial |
| --- | --- |
| OpenAI Codex | Skill authoring/refinement, engineering work, file/command operations and documentation. |
| Google Earth Pro | Imagery inspection, section bookmarks, geographic measurement and native KML/KMZ drawings. |
| Windows Computer Use | Operated Google Earth Pro and launched WED while the supported desktop runtime was available. |
| Python, Shapely and Pillow | Geometry/clearance checks, scenery-generation work and diagnostic reference overlays in the separate airport project. |
| NumPy and OpenCV | Task-local registration of saved overlapping reference views, checked against native points. |
| Laminar Research DSFTool | Compilation/round-trip checking of the separate airport candidate. |
| WorldEditor (WED) 2.7.2 | Launched; airport import and validation remain pending. |
| X-Plane 12 | Target simulator and user test-pilot environment; no Codex simulator run for the 0.3 candidate. |
| Git and GitHub | Versioned instructions and trial records; prior skill versions preserved. |

The skill is a reusable instruction package with supporting references. The
task-local registration experiments and airport builder are separate from a
future imagery API, which has not been developed. Ownership remains with Jayson
under this repository's proprietary license.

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
