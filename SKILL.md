---
name: airport-map-learn
metadata:
  version: "4-candidate"
description: Inspect and measure airport layouts in Google Earth Pro through five clarification levels and multiple angles to support accurate scenery corrections, especially in X-Plane 12. Cover pavement, markings, parking and access, with a final detailed visual sweep.
---

# Airport Map Learn

Learn what physically exists at an airport from aerial imagery to support accurate, lifelike airport corrections, especially in X-Plane 12. The outcome is faithful pavement, markings, parking and usable access; the zoom sequence organizes that work. Follow the user's airport and scope; an example airport is not authorization to modify its scenery. Distinguish a learning/inspection trial from a requested scenery repair and report which was actually completed.

## Project records and preliminary comparison

For a new or resumed airport project, read [Project records and comparison workflow](references/project-records.md). Establish the airport folder, recover existing evidence and coverage, and record the active simulator scenery before repeating inspection. Save native reference/simulator images for offline comparison. Produce a preliminary report with evidence, confidence and repair readiness before implementing discrepancies; an existing adequate report satisfies this step. When asked for a handoff, include the installed skill version and actual applied changes, the current repair/build status, and the next executable action.

## Scope rules

Apply the following scope rules to the overview, five-level sequence, inventory, coverage and final-sweep instructions below and in the referenced workflows.

- **Full survey or rebuild:** retain the whole-airport overview, overlapping sections, five Clarification Actions within each section, saved bookmarks and airport-wide acceptance checks. When resuming, reuse adequate evidence and continue at the first missing view or measurement; do not restart a completed section at Level 1. Keep the full detailed sweep for airport-wide work.
- **Targeted repair:** start with the existing blueprint, evidence and discrepancy record. Reopen Google Earth Pro only when you can name a missing measurement, unreadable detail or conflicting observation needed for the repair; record that gap and use the saved bookmark closest to it. Verify the changed feature, the complete affected marking pattern, and any affected joins or access paths in the revised simulator build. Report a successfully checked change as a verified repair, not a verified airport. Do not expand it into a new whole-airport survey or sweep.

Accuracy and evidence requirements remain in force within the requested scope. This scope clarification remains a candidate until the new behavior is tested on one X07 feature.

## Start with the whole airport

For new survey coverage, use the **Google Earth Pro desktop application**; resumed work and targeted repairs follow the scope rules above. If the user has already opened the airport, inspect and reuse that view; otherwise search by name or identifier. Confirm the result and establish an overhead, north-up view showing the entire airport: all runway ends, taxiways, aprons and building areas. This whole-airport overview precedes the five clarification levels.

Use **Google Earth Pro** as the working visual source, including the detailed close-ups, native measurements and saved geographic drawings. Keep the current task explicit: skill testing, airport inspection or authorized simulator corrections. API development remains a separate task. User-supplied screenshots can establish both the target area and the expected detail.

Inspect from different viewing angles. Keep an overhead view as the plan reference for tracing pavement and paint; rotate the heading and use oblique views to understand buildings, fixtures, obscured features and spatial relationships. Return to the overhead reference for measurements. Distances and widths measured directly from an oblique screenshot are distorted by perspective. Note heading/orientation so a rotated view is not mistaken for a different section.

Create a section index from the overview, using geographic areas or identifiable runway ends, crossings, taxiway segments and apron/building areas. Keep the sections overlapping and tied to the overview so boundaries, connectors and small isolated pavement areas are covered.

Bookmark each airport's overview and useful section/detail views as part of the inspection. Give them stable airport/section/level names, preserve location, orientation, visible footprint and scale or camera state, and save a local KML/KMZ so they survive interruptions. Verify reopening on a representative view. Camera targets are navigation parameters, not measured feature coordinates. Confirm the camera has stopped moving and detailed imagery has loaded before judging a feature. A loading screen, blurred interim tile or dropped zoom click is not a completed clarification level. Resume from the saved section record after interruptions instead of restarting the investigation.

Verify that navigation or a measurement command visibly changes the expected view or opens its tool before beginning a section. If inputs leave the app unchanged, follow the computer-control tool's recovery procedure and check for an owned dialog. Pro launched elevated from an installer can block normal control-tool input; after a bounded failed test, check that specific condition before trying more navigation methods. Normal relaunch restored input during the X07 trial. Do not change Windows security protections. After one fresh-session recovery still fails, preserve the exact next action and report the control failure. Do not keep sending unproductive inputs or interpret an unchanged capture as completed inspection.

## Five clarification levels

Use the user's terminology: **Clarification 1 Action** through **Clarification 5 Action**. Each successive level is closer to the selected area.

1. **Clarification 1 Action:** Frame a selected section while retaining enough context to identify its runway, taxiway and apron relationships.
2. **Clarification 2 Action:** Move one level closer within that section.
3. **Clarification 3 Action:** Move another level closer.
4. **Clarification 4 Action:** Move another level closer.
5. **Clarification 5 Action:** Use the closest useful inspection view for the markings and individual features being examined.

The levels describe a progressive inspection sequence, not fixed altitudes, distances or a promised resolution. Match the user's demonstrated detail. Their close-up of intersecting taxiways shows the intended readability: curved guidance lines, pavement borders, transverse markings and painted runway designations can be distinguished.

For a full survey or rebuild, apply this sequence across **all sections of the requested airport**, reusing adequate recorded coverage and resuming at the first gap. For a targeted repair, use existing evidence and inspect only a named gap under the scope rules; do not repeat the five-level sequence for completed coverage. At closer levels, pan through overlapping views until the entire parent section is covered. Follow continuous lines and pavement connections across view boundaries; a single close-up is not coverage of a whole section.

One broad view may support several adjoining sections. Reuse it and document that shared coverage. Record the levels actually inspected and outstanding close-up gaps; do not claim five-level coverage simply because five zoom actions were attempted. Zoom closer to resolve a feature before labeling it unreadable or estimating its shape.

Accuracy takes priority over reducing Codex usage. Use additional zoom and alternate views whenever they help distinguish a feature, including closer inspection within Level 5. Keep usage efficient by reusing the section index and recorded observations, avoiding duplicate captures of unchanged views, and inspecting adjacent features together. Greater magnification is useful while it reveals information; enlarging unresolved pixels is not additional evidence.

## Read and record what is visible

For each section, identify and locate the features present:

- Runway ends, thresholds and threshold bars, displaced-threshold arrows, numbers, centerlines, side stripes, touchdown/aiming markings, shoulder markings, demarcation bars and chevron areas.
- Taxiway paths, actual widths and widening, curves, junction pavement, runway entry/exit connections and fillets.
- Taxiway centerlines and their branches, runway lead-in/lead-off curves, enhanced centerlines, continuous/dashed edge markings and shoulder markings.
- Runway hold-short bars, taxiway-intersection holding markings, ILS critical-area markings and approach-area holding positions where present.
- Surface-painted holding, direction and location signs; movement/nonmovement boundaries; vehicle-road markings; parking/stand guides, apron safety lines, and other airport-specific markings such as VOR checkpoints or helipad markings where present.
- Apron edges, parking/tie-down patterns, hangars, terminal/FBO buildings and their access connections.
- Individual lights, signs and other fixtures where the image resolves them.

Keep distinct marking types distinct. Do not classify every transverse line as a runway hold-short bar. Examine the line pattern, its orientation, nearby runway and painted/physical signs. Record what is actually legible; do not invent lettering or small fixtures from blur or shadows.

This inventory identifies categories to inspect, not features to add automatically at every airport. Reproduce the applicable markings actually supported by imagery and airport information. For U.S. marking identification, consult the [FAA AIM Airport Marking Aids and Signs](https://www.faa.gov/air_traffic/publications/atpubs/aim_html/chap2_section_3.html) when needed; use the corresponding authority for other countries.

Use real map locations, scale or measurements for placement. Preserve the visible geometry and relationships instead of replacing observed markings with generic offsets or automatically generated positions. Align imagery and simulator coordinates against multiple identifiable control points before interpreting a whole-image shift as multiple independent scenery errors. Published airport data can substantiate dimensions and identities; distinguish existing pavement from proposed work in plans.

When producing an airport map or replacement scenery geometry, follow [Manual measurement and tracing](references/manual-mapping.md). Prefer Pro's geographic drawings and KML/KMZ export when verified in the running app; check coordinates and dimensions before relying on the export. Establish checked alignment and trace actual feature shapes. This procedure requires no custom imagery API. A readable view establishes an observation; geographically located geometry with checked alignment establishes a trace.

When the feature is clear, use that evidence directly. Do not speculate that imagery is too old without a concrete discrepancy relevant to the task. Note a capture date if displayed, and investigate conflicting evidence when it affects the reconstruction. Do not equate a copyright or screenshot date with the photography date. Unreadable details remain unresolved rather than guessed.

Where active paint overlaps faint old paint, identify the distinct visible patterns and check their context before deciding what to reproduce. Preserve a specific classification question when necessary; do not turn ghost markings, cracks, shadows or parked aircraft into invented airport lines.

## Parking and practical airport use

Inspect each apron, tie-down area and hangar frontage as a separate parking/access task. Record each supported parking position or row: location, heading, visible guide/stop/tie-down markings, aircraft use/size indicated by evidence, and its access route. Separate painted parking positions from aircraft temporarily standing on an apron, and hangar-door access aprons from general parking. Do not infer capacity solely by counting parked aircraft.

When implementing in X-Plane 12, match ramp-start locations, headings, stand type and aircraft compatibility to the evidence. Trace internal apron guidance separately from individual parking guides, including the visible transitions between parking, apron taxi lanes and taxiway connections. Check the complete usable route and intended joins; isolated stand lines do not establish access. Preserve the taxi lane through the parking area. Check the aircraft footprint, wings and tail against buildings, neighboring positions, lights and taxi routes; a start point merely lying on pavement is insufficient. Use representative aircraft to test access and turns, and record any untested positions or aircraft sizes. Before marking an apron complete, reconcile its reference-feature inventory with implemented geometry and simulator evidence using the acceptance check in [Manual measurement and tracing](references/manual-mapping.md). Keep missing or unresolved items open. Distinguish a visible marking correction from AI/ATC routing work; add routing when it is part of the requested scope.

## Coverage and evidence

Keep a compact section record containing the inspected area, clarification levels and viewing angles covered, reference view/location, observed features and any unresolved details. When comparing or rebuilding, track each discrepancy through correction and visual verification. For airport-wide work, reconcile the section index with the whole-airport overview for missing areas and trace each continuous taxiway and its branches end to end, including joins between sections. For a targeted repair, reconcile the changed feature and affected joins or access paths with its existing record. Report actual findings plainly.

Keep feature status distinct: observed, measured/traced, implemented in a named build, installed and simulator-verified. Link build and installed-file hashes to the checks they actually passed; a rebuild invalidates earlier build-specific approval. Report a staged change as staged, and an installed change as installed. Reserve completion claims for the requested acceptance checks, recording deferred simulator checks explicitly when the user has excluded a simulator run. Seeing a holding bar is not yet a measured replacement location. Record the reference, geometry and target scenery feature together so fixes can be reviewed. In X-Plane work, use appropriate geometry and WorldEditor validation and runtime checks, and report checks that remain outstanding.

For skill refinement, preserve the previous version before editing. Record each change's demonstrated deficiency, intended improvement, test and remaining limitations in the airport trial/release record. Compare work on the same representative feature where possible: mapping error, completeness, UI actions and elapsed time. Reuse shared views and exported coordinates while retaining the required clarification coverage and independent final sweep. Release the next numbered version after the changed behavior is exercised successfully; keep an untested change as a candidate. Instruction-file validation alone does not establish mapping accuracy or faster operation.

Develop standards during actual airport trials. Keep a compact standards register in the airport record: the problem, reusable rule, test evidence, status and remaining check. Distinguish a required working practice from evidence that its implementation is reliable. Move broadly useful, demonstrated lessons into this skill or its mapping reference; keep airport coordinates, local UI quirks and trial results in the airport record. Revisit a standard when later evidence exposes a deficiency. Handle routine refinements independently within the user's scope; bring changes that materially affect accuracy, scope or effort to the user.

If the user requests scenery changes, use the observations to implement corrections, then compare the rebuilt airport with the same reference areas in the simulator at matching overview and close-up scales. Check every changed area and relevant joins. For X-Plane, distinguish actual airport geometry/paint from enhancement packages that change assets or appearance.

## Final detailed sweep before finishing

For airport-wide work, retain **one additional high-detail sweep of every airport section in Google Earth Pro** before finalizing (after implementation for a rebuild). For a targeted repair, apply the scope rules above instead of this airport-wide sweep. Use closer, clearer views than the initial section overview, with Level 5 close-ups wherever needed to read markings. Level 5 is not a zoom ceiling: continue closer and change angle when that resolves a sign, marking or fixture. Cover both runway ends, runway exits and crossings, taxiway junctions, apron connections and joins between inspected sections. Recheck the marking inventory for omissions, misplaced bars, wrong solid/dashed orientation, broken guidance paths, duplicate lines and curves that miss pavement.

For airport-wide scenery changes, compare this final reference sweep against the actual revised airport loaded in the simulator. Confirm that the intended package/version is active and reload or restart as needed so the comparison reflects the installed changes. Verify close-ups as well as the overall layout, and correct and recheck discrepancies found during the sweep. A check of one intersection does not complete the airport-wide review.

Airport-wide completion requires every requested section to be accounted for and the final sweep to be recorded. Targeted repair completion requires revised-build simulator verification of the changed feature and affected joins or access paths; it does not establish airport-wide acceptance. Give a concise list of improvements and any specifically unresolved items. Mark unresolved details as incomplete; preserve the distinction between visible/verified features, measured dimensions and estimates. Images alone do not establish hidden fixtures, exact elevations, or survey-level coordinates.

For an inspection-only trial, review the section record and findings before reporting; identify any incomplete coverage and hand off the correction work explicitly. When scenery is subsequently changed, apply the simulator verification and final-sweep requirements for its scope: airport-wide checks for a rebuild, or feature and affected-path checks for a targeted repair. When asked for a handoff, save a self-contained file with the installed skill location, airport/project paths, current version, completed evidence, unresolved questions and the next concrete actions. Do not present earlier runtime checks as proof of later unimplemented corrections.

Show genuine reference and simulator evidence when requested. Identify annotations as annotations and simulations as simulations. A file check or a rendered marking does not prove that its real-world position is correct. Describe a 1:1 representation as the objective; claim completion only to the extent supported by the full coverage and comparison. Record remaining estimates explicitly.

Invoking this inspection skill does not itself authorize installation, publication or unrelated scenery changes. Preserve the user's existing task authorization and pauses. When the user is teaching the workflow step by step, record their definitions and wait where instructed rather than jumping ahead to reconstruction.
