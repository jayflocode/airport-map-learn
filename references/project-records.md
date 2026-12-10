# Project records and comparison workflow

Read this when starting or resuming an airport comparison, preparing its preliminary report, or handing off corrections. Keep airport-specific coordinates, findings and UI workarounds in the project rather than the installed skill.

## Recover and organize

Use the user's chosen root. For this user's Windows airport work, the established root is `C:\Airport Projects`, with one folder named by ICAO, such as `KLEE`. Reuse existing folders and evidence before creating competing records.

Keep these working areas within each airport:

- `Reference Images`: original reference exports with attribution and photography dates where available.
- `Measurements`: geographic drawings, KML/KMZ, dimensions, controls and checked traces. Navigation bookmarks are separate from measured geometry.
- `Findings`: section/feature records, preliminary report, sources, workflow lessons and handoffs.
- `X-Plane/Pre Fix`: native simulator evidence for the original inspected build.
- `X-Plane/Post Fix`: evidence of an installed candidate, tied to build hashes and remaining checks.
- `X-Plane/Final`: evidence only after the requested completion checks pass. Do not fill it with candidates merely to complete the structure.

Keep editable sources and staged builds in clearly named working/build folders outside those evidence states. Record the source, candidate and installed hashes separately. A staged apt.dat fragment without its complete 3D package is not installable scenery.

Group Earth bookmarks under the airport's ICAO folder. Use compact section/detail names and one usable navigation index; preserve older bookmarks until consolidation is checked. Export recovery views locally and verify representative recall. Reuse a small set of useful simulator Quick Looks, verify recall, and record aircraft/view context. Aircraft-relative views cannot be treated as fixed airport cameras during flight.

## Capture once and compare saved evidence

Save native-resolution reference exports and simulator screenshots at useful overlapping scales. Preserve originals; create clearly identified crops/rotations or side-by-side derivatives for analysis. Record source filename, dimensions, orientation, photography date, simulator version, active scenery and relevant display settings. Hash originals when they are used as a build/acceptance evidence record.

Analyze the saved images directly to avoid repeatedly navigating unchanged views. Window and toolbar size affect framing and controls; evaluate the actual saved image's resolution and feature readability. A larger window, enlarged crop or attempted zoom does not create new ground detail. Return to the source app for unreadable features, missing coverage, alternate angles or geographic measurements. Do not treat approximate north-up rotations as registered overlays or infer positional errors from a whole-image shift without control points.

Record imagery dates per relevant feature or area. A mosaic's off-airport date cannot date the whole airport; a screenshot or copyright date is not the photography date. A newer scenery building absent in older imagery creates a date conflict to investigate, not automatic proof that the building is extra. Plans and construction announcements do not establish completion. Flat oblique satellite imagery does not establish building heights.

## Establish what the simulator is actually showing

Before recommending reconstruction or a Gateway installation, identify the active airport package, simulator version and scenery priority. Check the current official Gateway recommendation and compare the relevant installed content read-only when practical. Runway/pavement agreement alone does not establish matching buildings: compare object and facade/polygon asset references, placements and structure when the question concerns buildings. Include elevated/MSL object commands rather than counting only ordinary objects; placement counts are not building counts. Export/quantization differences are not automatically physical airport errors.

Recommend a Gateway update when it supplies relevant content missing from an older installed revision. If the current recommended package corresponds to the installed content, explain that reinstalling it offers no demonstrated correction. Do not install merely to identify the revision. Respect the user's existing installation authorization; this check creates no extra approval requirement.

Distinguish missing authored placements from inaccurate shapes/materials and from library replacements such as AEP. An appearance enhancement does not create an omitted placement. To attribute an appearance difference to an add-on, use a controlled comparison of the same airport version, camera and relevant settings. Without that comparison, leave attribution open. Do not infer another user's hardware, scenery or settings from a complaint or screenshot conversation.

## Preliminary report and repair readiness

After the inspection comparison and before implementing fixes, save a self-contained preliminary report in `Findings`. Reuse the section/feature record as the inventory. Include:

- The tested installation, evidence dates, sources, scope and completed/incomplete coverage.
- Genuine matched overview and close-up image comparisons sufficient to substantiate the findings; label crops, rotations and annotations.
- A per-feature finding, reference, simulator counterpart, confidence, priority and next action. Separate observed presence, measured geometry, confirmed discrepancy, candidate discrepancy and unresolved detail.
- Published versus computed runway lengths/widths and threshold/shoulder differences when relevant. Identify pavement endpoints versus usable thresholds and avoid fixes justified only by rounding.
- Building presence and building appearance separately, with no blanket missing-building claim from roof/material differences or unresolved views.
- A direct answer about evidence sufficiency for each proposed repair: ready to stage, needs checked positioning, needs newer evidence, or needs runtime/controlled comparison.
- What does not need correction, and the checks still required after implementation.
- Demonstrated workflow improvements, actual installed skill changes, untested proposals and remaining evaluation. Do not claim measured time savings without a comparative test.

Do not restart a completed adequate preliminary report when continuing to repairs. Use its feature IDs to stage bounded changes. A marking-class change can alter several generated paint elements: verify the complete affected pattern against the reference rather than accepting removal of one unwanted stripe alone. WED/file checks, simulator checks and the independent final sweep establish different things; report each actual state.

## Handoff

Save a self-contained handoff with the project and working paths; installed skill path/version; exact report/evidence/coverage locations; active scenery/add-on context; confirmed findings and deferred questions; candidate/build/installed hashes and validation results; current app state if observed; authorization and user constraints; and the next executable action in repair order. Link the actual updated skill and its backup/change record when it was changed. Say explicitly when no skill text was changed.

Apply the parent skill's scope rules: preserve five-level coverage and airport-wide acceptance for full surveys or rebuilds, resuming at the first missing view or measurement. For targeted repairs, reuse the blueprint, evidence and discrepancy record; reopen Pro only for a named evidence gap at the closest saved bookmark, and verify the changed feature and affected joins or access paths in the revised simulator build. Report repair verification separately from airport-wide acceptance. Record which practices were exercised successfully and which still need a later representative-airport comparison. An instruction validator verifies file structure, not airport accuracy or an efficiency claim.
