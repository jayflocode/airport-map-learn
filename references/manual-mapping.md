# Manual measurement and tracing

Use this procedure to turn Google Earth Pro inspection into geographically located airport geometry with the desktop interface. An API may automate access later; it is not a prerequisite for this workflow. Apply the parent skill's scope rules to its clarification levels, parking requirements, source choice and final sweep. Reuse adequate checked geometry; for a targeted repair, reopen Pro only for a named missing measurement, unreadable detail or conflicting observation, using the closest saved bookmark.

## Establish the map reference

Start with a settled, overhead, north-up view. Read paint in close-ups; use oblique views for spatial interpretation rather than plan measurements. Record imagery date where displayed, view orientation and the source of each measurement.

For Pro navigation, use the visible zoom slider or the documented + / - keys after focusing the globe. N resets north-up orientation and U resets top-down tilt. Verify the camera result and imagery readiness after movement; instantaneous capture may precede the completed animation. Check the documented controls before repeatedly trying alternate input methods. Pro's [navigation shortcuts](https://support.google.com/earth/answer/148115?hl=en) and [drawing shortcuts](https://support.google.com/earth/answer/148114?hl=en) are the desktop references.

Confirm what a coordinate readout represents before using it: cursor position, selected point, placemark or camera target. A saved navigation URL or camera distance does not establish a painted feature's coordinates or dimensions. Preserve latitude/longitude order, datum where specified, units, and original readout precision. Additional decimal places do not establish additional accuracy.

Use identifiable ground-level points distributed across the work area: pavement corners, verified runway-end reference points, and clear junctions. Avoid roof corners, aircraft, shadows and vegetation as ground controls. Distinguish a runway pavement end from its usable runway end, threshold and any extension before matching a published coordinate.

Use published airport coordinates and dimensions to check the reference where their physical definitions match the visible features. Keep published usable runway geometry separate from imagery-derived extra pavement. A mismatch calls for checking feature identity, datum and imagery alignment; do not stretch an image or move individual markings just to make conflicting references agree.

## Obtain point positions and dimensions

Prefer directly located points from the interface's supported coordinate, placemark or drawing tools. Inspect the actual UI and verify the selected point before recording coordinates. Export a path or polygon if the available interface supports it and the export preserves the required coordinates; verify the result against visible points. Do not assume a particular Earth version exposes an export or a point-coordinate tool.

In Pro, test a small native drawing and its saved KML/KMZ before choosing screenshot georeferencing. A verified geographic export can eliminate repeated pixel-to-coordinate reconstruction. Keep named section drawings together, save a local export explicitly and inspect its vertex coordinates and units. Use Save Place As for geometry; Save Image produces a different artifact. KML coordinate tuples use longitude, latitude, altitude; retain altitude mode and distinguish horizontal geometry from elevation. Reopen the saved geometry for a visual round-trip check, independently repeat a representative selection, and compare a computed length with Pro's measurement. A colored verification overlay should retain the original vertices exactly and be identified as an annotation. Precision in an exported tuple, or length agreement to the displayed rounding, does not establish ground accuracy. Establish these checks in the running installation before scaling the method.

Save the mapping geometry separately from imagery. Pro's cache may retain previously loaded imagery, but it is not an explicit permanent offline airport dataset. Do not clear the cache during an inspection or claim offline coverage based only on an overview. Record which required close-ups actually loaded and preserve a local geometry export for interruption recovery.

Use Earth's measurement tool to cross-check pavement widths, offsets and distances between identified points. Measure perpendicular to a route for width and along a defined path for path length. Record the selected endpoints. A scale bar is a local plausibility check, not sufficient georeferencing for the whole airport.

For image-based tracing, use a fixed overhead capture with verified point coordinates tied to exact image pixels. Preserve original dimensions, crop origin, orientation and view identity. Fit an appropriate local pixel-to-map transformation in a metric coordinate system. An affine fit requires at least three non-collinear controls; use additional well-spread controls and separate check points rather than treating an exact minimal fit as validation. Do not use a flat-image fit for an oblique or visibly distorted view.

Re-establish the transformation after panning, zooming, rotation, resizing or cropping changes its pixel reference. For overlapping captures, check shared ground points before joining traces. Directly located geographic vertices do not need a screenshot transformation.

Capture tracing references with earlier model annotations hidden. Keep a clean reference and a separately labeled implementation overlay; otherwise an old generated line can be mistaken for photographed paint. When a final overlay reveals a systematic shift, test a proposed correction on withheld native points at separated sections before applying it, then rebuild and repeat the affected checks.

If the interface cannot provide trustworthy feature coordinates, record available dimensions and the specific missing positioning step. Do not label a camera-centered estimate or a visually guessed offset as a geographically located trace.

## Trace physical features separately

- Pavement: trace both edges, widening, fillets and access connections. Sample bends where curvature changes; do not substitute a uniform-width buffer or mirrored turn for a visible asymmetric shape. Record material boundaries separately from pavement boundaries.
- Guidance: trace centerline branches, their joins and runway entry/exit paths independently of pavement edges. Preserve visible curve tangency and the route each branch serves.
- Holding and transverse markings: locate endpoints and the full pattern across pavement, with the solid/dashed sides and approach direction recorded. Trace enhanced-centerline extents separately. Classify uncertain patterns before implementing them as runway holds.
- Runway paint and extensions: locate the observed pattern while preserving published usable runway dimensions. Keep active, faded and unresolved markings distinct.
- Parking and access: locate supported guides, stop/tie-down references, headings and taxi lanes. Follow internal apron guidance from the parking area through its visible transitions to the taxiway; check each route's geometry and intended joins separately from individual stand markings. State which point defines a stand and the intended aircraft start reference; check access and aircraft footprint as required by the parent skill.

Use enough vertices to retain visible shape at the source's useful detail. Avoid excessive precision or nodes that merely follow compression artifacts. Keep measured endpoints and curve constraints available when simplifying geometry.

## Check accuracy before implementation

Check reconstructed geometry against ground points that were not used to fit it. Record point errors in meters and the largest observed error; inspect whether error changes across the section. When available, use independent published controls to assess absolute placement. Checks against the same imagery establish internal alignment, not independent survey accuracy.

Repeat a representative width or endpoint measurement to assess selection consistency. Consider image detail, coordinate-readout precision, control quality and alignment error when reporting uncertainty. A visually correct four-stripe pattern does not prove centimeter-level placement.

Judge adequacy against the intended correction: uncertainty must be small enough to distinguish the proposed change. If it is comparable to the discrepancy, seek closer evidence or better controls and leave that placement unresolved. Do not invent a universal tolerance or claim survey accuracy.

Check the implementation against reference points or paint paths selected independently of the generated pavement. Record positional errors and a tolerance justified by reference uncertainty and the discrepancy being repaired. A centerline lying inside its own generated pavement, valid topology, or a duplicate-free build does not establish agreement with the airport. A local alignment adjustment must be checked at both ends and adjoining sections before applying it across a whole route.

Overlay or replot traced geometry against the same reference where supported, identifying annotations as annotations. Check edges, endpoints, curves and cross-section widths. Trace continuous routes through section boundaries to find gaps, overlaps and mismatched joins. Keep source geometry review separate from simulator-rendering verification.

Keep one compact feature record: section/feature ID; reference view and imagery date if known; physical interpretation; coordinate method and controls; vertices or geometry file; dimensions and orientation; uncertainty/check results; unresolved questions; implementation target; current evidence status. Reuse the existing section record rather than creating competing inventories.

For scenery changes, compare implemented geometry and paint at matching close-up and overview scales in the actual loaded simulator. Link that evidence to the same feature record and preserve untested access or aircraft cases. For airport-wide work, complete the parent skill's independent final airport-wide sweep. For a targeted repair, verify the changed feature and affected joins or access paths in the revised simulator build; claim a verified repair only.

For each apron's acceptance check, inventory the clearly supported reference features before implementation: internal taxi guides, parking markings, parking positions and access/exit connections. In the existing feature record, pair each with its implemented geometry and matching simulator evidence. Follow the intended path into parking and back to the taxiway, checking visible transitions and representative aircraft turns/clearances. Missing geometry, uncertain reference details or outstanding simulator checks keep that apron incomplete. Counts of parking starts or successful lighting checks do not satisfy this comparison. During the independent final sweep, look directly for reference features absent from the scenery as well as errors in features already implemented.

## Tool references

- [Google Earth Pro measurements](https://support.google.com/earth/answer/148134?hl=en): measure and save paths and areas through the desktop ruler.
- [Pro KML/KMZ export](https://developers.google.com/maps/documentation/earth/import-data): the desktop migration section describes Save Place As for Pro's Places.
- [Pro cache and loading state](https://support.google.com/earth/answer/6246289?hl=en): distinguish stored imagery and incomplete streaming.
- [Imagery dates, altitude and coordinates](https://developers.google.com/maps/documentation/earth/imagery-dates-alt-coord): verify the meaning of available readouts in the interface being used.

These instructions define a method to execute and verify, not evidence that any airport has already been measured.
