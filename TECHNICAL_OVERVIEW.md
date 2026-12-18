# Technical Overview: Code and Logic

This document explains how the application turns a lunar DEM into the 3D terrain,
coordinate readouts, and rover-route safety analysis shown on screen — for anyone
reviewing the code (e.g., for a JPL/NASA collaboration) who needs to understand the
logic without reading all ~11,550 lines of source.

*Last verified: 2026-09-09 — all file/line references below were checked
against the current state of the repository on this date. If the code has
changed since, re-check line numbers with e.g. `grep -n "function name"
src/main.js` before citing them elsewhere.*

**Contents**

1. [Project Structure](#1-project-structure)
2. [Data Pipeline (source GeoTIFF -> browser)](#2-data-pipeline-source-geotiff---browser)
3. [DEM Cleaning](#3-dem-cleaning-cleandemelevations-dem-cleaningjs452)
4. [Coordinate Transforms](#4-coordinate-transforms)
5. [Route Planning and Slope-Safety Analysis](#5-route-planning-and-slope-safety-analysis)
6. [On-Screen Data Attribution](#6-on-screen-data-attribution)
7. [Validation Methodology](#7-validation-methodology)
8. [Tech Stack and Deployment](#8-tech-stack-and-deployment)
9. [Error Handling and Failure Modes](#9-error-handling-and-failure-modes)
10. [Known Limitations and Future Work](#10-known-limitations-and-future-work)

## 1. Project Structure

```
src/
  main.js             Application entry point: scene/camera/renderer setup,
                       DEM loading, terrain picking, route planning/analysis,
                       animation loop
  dem-cleaning.js      DEM elevation cleaning (see section 3) — pure
                       functions, no scene/UI dependencies
  coordinate-transforms.js
                       Projected <-> local <-> geographic coordinate math
                       (see section 4) — pure functions, no THREE.js scene
                       dependency beyond `THREE.MathUtils`
  loading-overlay.js   Full-screen "Loading Map" overlay with live download %
  view-gizmo.js        3D orientation gizmo + in-scene axis helper, both
                       showing the global MOON_ME frame, see section 4
  ui-core.js           Shared panel UI (draggable/resizable panels, bilingual
                       text helpers, language toggle, interface scaling)
  moon-overview.js     Small globe inset showing the mission area's location
                       on the full Moon; renders on-demand, not every frame
  markers.js           Reusable 3D marker geometry (sphere markers, flag
                       markers) shared by waypoints and the named point
  utils.js             Small formatting helpers (formatKm, escapeHtml,
                       isValidElevation, ...)
QGISDEM.py             Offline pre-processing script: GeoTIFF -> the two
                       files the web app actually loads (see section 2)
```

The app was originally a single ~9,250-line `main.js`; it is being split into
the modules above incrementally, verified with a production build after each
extraction, since there is no automated test suite.

### 1.1 How the extracted modules communicate

The extracted modules do **not** import mutable state from `main.js`, since
ES modules cannot let one file freely reassign another file's exported `let`
binding. Two patterns are used, depending on whether the module needs
anything from `main.js`'s changing state:

- **Stateful modules** (`ui-core.js`, `markers.js`, `moon-overview.js`,
  `view-gizmo.js`) expose an `initX({ ... })` function that `main.js` calls
  once at startup, passing in whatever the module needs — either a live
  reference (e.g. the `THREE.Scene`), or a small getter function for state
  that changes over time (e.g. `getCurrentLanguage: () => currentLanguage`).
  After that one-time wiring, each module's other exports are pure functions
  or factories that the module itself is free to call internally without
  needing anything more from `main.js`.
- **Stateless modules** (`dem-cleaning.js`, `coordinate-transforms.js`,
  `utils.js`) need no `initX()` at all — every export is a pure function
  that takes all the data it needs as parameters (e.g.
  `cleanDemElevations(source, width, height, noDataValue)`,
  `localToProjectedCoordinates(localXKm, localZKm, boundingBox)`) and
  returns a plain result instead of reading or writing any module-level
  variable. `main.js` calls these directly and stores whatever they return
  into its own local state (e.g. `demCleaningStatistics`, previously mutated
  as a side effect from inside `cleanDemElevations` itself, is now just the
  `.statistics` field of that function's return value). Where the old
  in-`main.js` version of a function read module-level state directly (e.g.
  `localToProjectedCoordinates` used to read `terrainMetadata`'s
  `west`/`east`/`south`/`north` as a closure variable), the extracted
  version takes that same data as an explicit parameter instead — call
  sites in `main.js` just pass `terrainMetadata` itself, since it already
  has those fields.

Core application state — `waypoints`, `terrain`/`terrainMetadata`,
`routeSamples`, `currentLanguage`, and similar — still lives directly in
`main.js` as top-level mutable variables; it has not yet been extracted into
its own module. The larger, more state-coupled subsystems (DEM
loading/terrain building, route planning/analysis, terrain-click picking)
remain in `main.js` for this reason — splitting them safely requires first
deciding how that shared state should be centralised (e.g. a single
`appState` object with getter/setter access), which has been deferred rather
than attempted as part of a large, high-risk, untested refactor.

## 2. Data Pipeline (source GeoTIFF -> browser)

`QGISDEM.py` runs once, offline, per landing site (see `DATA_SOURCES.md` for
where to get the source GeoTIFF). It reads the DEM with `rasterio`, fills any
NoData/NaN cells with the nearest valid elevation, and writes two files into
`public/`:

- **`heightmap_float32.bin`** — the raw elevation grid as little-endian
  float32, no header, row-major.
- **`heightmap_metadata.json`** — width/height, pixel size in metres, the
  projected bounding box (`west`/`east`/`south`/`north`), the raster's affine
  transform, the lunar reference radius, and the CRS as WKT.

At runtime, `main.js`'s `loadTerrainData()` fetches both files (streaming the
binary with progress reporting for the loading overlay), then
`createTerrain()` builds a `THREE.PlaneGeometry`, sets each vertex's height
from the DEM, and rotates it so elevation maps to world **Y**. It then calls
`createTerrainBase()`, which walks the outer ring of surface vertices and
extrudes a strip of side walls `TERRAIN_BASE_THICKNESS_KM` (0.03 km) straight
down from each edge vertex, following the relief. It is a separate mesh
(`"Nobile Rim 2 Terrain Base"`, flat dark grey) that exists only so the
terrain reads as a thin slab instead of a sheet of paper when viewed from
the side or below; picking, layers and route code never touch it.

## 3. DEM Cleaning (`cleanDemElevations`, `dem-cleaning.js:452`)

Real DEM rasters, especially near the lunar south pole (permanently-shadowed,
photogrammetrically difficult terrain), contain isolated bad pixels. This
logic lives in its own module, `dem-cleaning.js` (see section 1.1) — `main.js`
calls `cleanDemElevations(source, width, height, noDataValue)` from inside
`createTerrain()` and stores the two fields of its return value into
`terrainElevations` and `demCleaningStatistics` respectively. Cleaning runs
in three stages, each tracked in the returned statistics and shown in the
DEM Status panel:

1. **Invalid-value repair** — NoData/NaN cells are filled from the median of
   their valid neighbours.
2. **Iterative single/small-cluster spike removal** — for each pixel, compare
   it to the median of its immediate 8 neighbours; if the difference exceeds
   `LOCAL_SPIKE_THRESHOLD_METERS` (8 m), replace it with that median. This
   runs for up to `MAX_SPIKE_CLEANUP_PASSES` (4) passes, stopping early once a
   pass corrects nothing — a 2–3 pixel noise cluster needs more than one pass,
   because each pixel's immediate neighbours partially include the *other*
   noisy pixels in the same cluster, which keeps the local median artificially
   high on the first pass.
3. **Prominent isolated-peak fill** (`findProminentPeaks` /
   `fillPeakFootprint`, `dem-cleaning.js:207`/`314`) — some artifacts are smooth,
   radially-symmetric "cones" a few pixels wide that step (2) cannot catch,
   because neighbours *inside* the cone are mutually consistent with each
   other. This stage finds any pixel that is a strict local maximum within an
   11×11-pixel (`PROMINENT_PEAK_SEARCH_RADIUS_PIXELS` = 6, i.e. ±30 m) window
   *and* rises more than `PROMINENT_PEAK_THRESHOLD_METERS` (35 m) above that
   window's edge — a slope/height combination implausible for regolith-covered
   terrain (angle of repose tops out around 35–40°) — and replaces the whole
   disk-shaped footprint with an inverse-distance-weighted interpolation from
   the disk's boundary ring, producing a smooth, physically plausible surface
   instead of a spike.

This was validated against the actual Nobile Rim 2 raster (not just
synthetic data) before being adopted: it corrects on the order of 30–150
pixels out of 4,000,000 (well under 0.01% of the grid), leaving the overall
min/max/mean elevation statistics essentially unchanged. See section 7 for
how this validation was actually done.

**Threshold caveat:** `LOCAL_SPIKE_THRESHOLD_METERS` (8 m),
`PROMINENT_PEAK_SEARCH_RADIUS_PIXELS` (6 px), and
`PROMINENT_PEAK_THRESHOLD_METERS` (35 m) were hand-tuned and verified
specifically against the Nobile Rim 2 (`DM2`) raster's actual noise
characteristics. If a different landing site's data is loaded (see
`DATA_SOURCES.md`, section 6), these same constants are used, but they have
not been re-verified against that site's own noise profile — a site with
different terrain roughness or a different LOLA track-density pattern could
need different thresholds. Re-running the same kind of before/after
inspection described in section 7 is recommended when switching sites.

## 4. Coordinate Transforms

### 4.1 Projected <-> local scene coordinates

The DEM's projected South Polar Stereographic X/Y (metres) is simply
recentred on the loaded terrain's bounding box to get the scene's local
X/Z (km): `localToProjectedCoordinates` / `projectedToLocalCoordinates`.
Elevation maps directly to world Y (with `VERTICAL_EXAGGERATION`, currently
1 — no exaggeration).

### 4.2 Projected <-> geographic (lat/lon)

Standard polar stereographic forward/inverse formulas
(`forwardSouthPolarStereographic` / `inverseSouthPolarStereographic`,
`coordinate-transforms.js:134`/`183`), parameterised by the adopted lunar sphere radius
(1737.4 km) and the projection's central meridian (`CENTRAL_MERIDIAN_DEGREES`
= 0°). These match the Moon (2015) South Polar Stereographic definition used
by the source dataset.

Longitude is normalised to −180…+180 (`normalizeLongitude`). Every
coordinate shown on screen — the mission-area centre in the DEM panel, the
waypoint panel, the start/waypoint toasts and the profile-hover readout —
goes through `formatLatitudeWithHemisphere` / `formatLongitudeWithHemisphere`
(`utils.js`), which print the **absolute value** followed by 南緯/北緯 (S/N) or
東經/西經 (E/W), written in the `中文 (English)` form so `wrapBilingualText()`
splits them like every other label. The sign is dropped on purpose: the
earlier `-84.053178° S` form said "south" twice and was easy to misread as
north. The sign lives on only where a program consumes the number — the
coordinate search box is a `type="number"` input bounded to −90…90 and
−180…180, and the CSV/GeoJSON exports emit raw signed values with no
hemisphere suffix — so a figure copied from a panel into the search box
needs its minus sign re-added for S and W.

### 4.3 Local scene axes vs. the global MOON_ME frame

The scene's local X/Y/Z (East/Up/South) are **not** the same axes as the
Moon's global body-fixed reference frame, **MOON_ME** (Mean Earth/Polar
Axis — the frame this dataset's coordinates are ultimately defined in; see
`DATA_SOURCES.md`). MOON_ME is defined the same way Earth's ECEF frame is:

- **+Z** = the Moon's mean rotational pole (mean north pole direction)
- **+X** = toward the mean-Earth direction / prime meridian (0° longitude),
  in the equatorial plane
- **+Y** = completes a right-handed system (`Y = Z × X`)

Both the on-screen direction gizmo and the in-scene axis helper (section
below) display these **global MOON_ME directions**, not local compass
directions — an earlier version of this project labeled the gizmo E/S/W/N
+ Zenith (local compass directions, valid only exactly at the central
meridian, requiring a "meridian convergence" correction elsewhere); it was
replaced with the global-frame display below at the user's request.

At the terrain's centre (≈84.05°S, 58.24°E), the relationship between the
scene's local East/North/Up and the global MOON_ME X/Y/Z is computed with
the standard topocentric-frame formula (same construction as Earth's
ECEF<->ENU transform), parameterised by latitude `φ` and longitude `λ`:

```
East  = (-sin(λ),          cos(λ),          0)
North = (-sin(φ)*cos(λ),  -sin(φ)*sin(λ),   cos(φ))
Up    = ( cos(φ)*cos(λ),   cos(φ)*sin(λ),   sin(φ))
```

(all expressed as components in the global MOON_ME frame; South = -North is
the scene's local Z axis). At this latitude, local Up is only ≈5.95°
(co-latitude) from the global -Z (south pole) direction, while global +Z
(the actual rotational pole) points almost straight down through the ground
from here (≈174° from local Up) — because the terrain sits only ~6° of
latitude from the pole itself. This was cross-checked two ways: against the
polar-stereographic projection's known "grid convergence = longitude −
central meridian" property (an earlier, narrower version of this correction
that handled only compass bearing), and via an independent end-to-end test
using the project's actual three.js build (see section 7) — both agree.

`view-gizmo.js`'s `computeGlobalAxisOrientationQuaternion(latitudeDegrees,
longitudeDegrees)` (`view-gizmo.js:330`) builds the rotation matrix whose
columns are the global +X/+Y/+Z axes expressed in the scene's local
East/Up/South basis (via `THREE.Matrix4.makeBasis`), and returns it as a
quaternion. Two call sites apply it:

- `setViewGizmoGlobalAxisOrientation(viewHelper, latitudeDegrees,
  longitudeDegrees)` (`view-gizmo.js:409`) — for the corner gizmo. The
  underlying `ViewHelper` (three.js addon) overwrites its own world rotation
  from the camera every frame, so the rotation can't be applied to the
  gizmo object itself; instead its axis-arm and label children are
  regrouped into a rotatable sub-group once, and that sub-group's
  quaternion is set directly.
- `axesHelper.quaternion.copy(computeGlobalAxisOrientationQuaternion(...))`
  (`main.js:2472`) — for the in-scene axis helper. This object is a plain
  `THREE.Group` added directly to `scene` (not a `ViewHelper`), so its
  quaternion can just be set directly with no extra workaround.

`main.js` calls both once the terrain's centre latitude/longitude are known
(inside `updateStatusPanel()`, `main.js:2463`/`2435`).

### 4.4 In-scene axis helper and gizmo caption

`view-gizmo.js`'s `createSceneAxisHelper(size)` (`view-gizmo.js:117`)
replaces the built-in `THREE.AxesHelper` (which only draws +X/+Y/+Z with no
labels) with a custom `THREE.Group`: a bright line + a dimmed line per axis
(covering both the positive and negative direction), plus six labelled
sprites (+X/-X/+Y/-Y/+Z/-Z, red/green/blue) at the same style as the corner
gizmo. `main.js` toggles it with the `A` key (unchanged) and sizes it so
each arm extends to `0.6 x` the terrain's largest horizontal dimension —
deliberately longer than the terrain extent itself, so the axes are
visually distinguishable from the ground rather than being hidden inside
or barely reaching the terrain's edge.

Because both the corner gizmo and the in-scene axis helper now show the
*global* frame rather than local compass directions, a small fixed caption
("全域坐標系 MOON_ME (Global Frame)" / "MOON_ME Global Frame") is anchored
directly above the corner gizmo (`main.js:289`) so it isn't mistaken for a
compass. It's set via `element.innerHTML` with manually-written
`lang-zh`/`lang-en` spans rather than `wrapBilingualText()`'s automatic
Chinese/English detection, because that regex requires the parenthesised
English text to immediately follow the Chinese run with no intervening
Latin text — the literal identifier "MOON_ME" in the middle of the caption
breaks that pattern.

### 4.5 Screen-space picking (cursor -> terrain point)

Turning a cursor position into a point on the terrain does **not** raycast
the terrain mesh. The DEM is 2000x2000, so `THREE.PlaneGeometry` yields
7,992,002 triangles, and `Raycaster.intersectObject()` is a brute-force
triangle scan — a single pick measured ~429 ms on this geometry. Since
`pickTerrainPoint()` runs on every `pointermove` while a waypoint or a
route-line insertion is being dragged, that capped dragging at roughly two
updates per second.

`pickTerrainPointByHeightmapMarch()` (`main.js:3841`) instead marches along
the ray over the height field:

1. `intersectTerrainBoundsRange()` clips the ray to the terrain's bounding
   box with a slab test, so sampling only happens where a hit is possible.
2. The ray is stepped at one DEM pixel (5 m) so a narrow ridge cannot be
   stepped over, up to `TERRAIN_PICK_MAX_MARCH_STEPS`.
3. `signedHeightAboveTerrain()` gives the ray's height above the surface at
   each step; a sign change brackets the crossing.
4. `refineTerrainCrossingDistance()` binary-searches that bracket for
   `TERRAIN_PICK_REFINE_ITERATIONS` rounds.

Measured on the real DEM this is **~429 ms -> ~0.022 ms** per pick, from
2567% of a 60 fps frame budget down to 0.13%. It was verified against the
old mesh raycast at twelve sample points (no disagreement; worst deviation
1.4 cm, far below the 5 m DEM pixel) and across ten edge cases including a
camera below the terrain, grazing rays, corners, and rays that miss
entirely.

This also removed a redundancy: all five `pickTerrainPoint()` call sites
already discarded the raycast's Y and re-sampled the DEM through
`rebuildPointUsingDemHeight()`, so height now comes from one interpolation
scheme instead of two (mesh-triangle interpolation vs. DEM bilinear).

## 5. Route Planning and Slope-Safety Analysis

- Users click the terrain to add waypoints (`waypoints` array); the route is
  sampled at `ROUTE_SAMPLE_INTERVAL_METERS` (5 m) intervals with DEM
  bilinear interpolation for elevation.
- `analyzeRoute()` (`main.js:5243`) computes, per sample, the **segment**
  slope — `atan2(elevationDifference, thatSegment'sOwnHorizontalDistance)` —
  along with cumulative ascent/descent, horizontal and surface-path distance,
  and the location of maximum slope/ascent/descent/sudden elevation change.
  (An earlier version of this function divided by the *cumulative* distance
  from the route start instead of each segment's own distance, which made
  slope readings shrink toward 0° as the route got longer; this has been
  fixed and re-verified.)
- `classifySlope()` (`main.js:4635`) buckets slope into Safe (≤10°) /
  Warning (>10° and ≤15°) / Unsafe (>15°) — a **terrain-slope-only**
  preliminary classification. It does not yet account for rocks, small
  craters, cross-slope, rover geometry/centre of gravity, soil conditions,
  energy budget, illumination, or Earth-communication visibility (see
  section 10 for the full list).
- The 3D route line can optionally colour each segment by this slope
  classification, toggled from the Cross Section panel; by default it
  renders as a single flat colour. `createEnhancedColoredRoute()`
  (`main.js:5481`) writes every segment into one indexed
  `THREE.BufferGeometry` and carries the slope colours as **vertex
  colours**, so the whole route is a single mesh and a single draw call.
  It previously built a separate `TubeGeometry` + `MeshBasicMaterial` +
  `Mesh` per sample, which at a 5 m sample interval meant ~2000 meshes and
  ~2000 draw calls for a 10 km route; construction dropped from ~24 ms to
  ~1.6 ms for the same 31,984 triangles. The material is unlit
  (`MeshBasicMaterial`), so the rotation of each ring around its segment
  axis is invisible and the vertices can be emitted directly instead of
  going through `TubeGeometry`.

### 5.1 Editing, undo, and live safety feedback

Every code path that changes `waypoints` — clicking the terrain, dragging a
waypoint, inserting after a selected point, deleting, pressing `R` to reset,
and loading a saved route — goes through a single setter, `setWaypoints()`
(`main.js:2848`), instead of assigning/`push`/`splice`-ing the array
directly. `setWaypoints()` pushes a clone of the *current* array onto
`waypointUndoStack` (capped at `MAX_WAYPOINT_UNDO_STEPS` = 50,
`main.js:160`) before applying the change, so `undoLastWaypointChange()`
(`main.js:2890`, bound to **Ctrl+Z**) can always pop the most recent
snapshot back. `refreshRouteAfterWaypointChange()` (`main.js:2865`)
centralises the "rebuild markers, rebuild the route if there are ≥2 points,
otherwise clear it" sequence every one of those call sites needs afterward.

A waypoint can also be inserted by dragging directly on the white route
line, not just by selecting an existing waypoint first. `buildAndAnalyzeRoute()`
stamps each dense route sample with `waypointSegmentIndex` — which pair of
waypoints it falls between (`main.js:7629`) — and `createEnhancedColoredRoute()`
(`main.js:5481`) records that per segment in the parallel
`routeSegmentWaypointIndices` array. Because the whole route is now one
merged mesh, there is no per-segment object to hang `userData` on; instead
each segment occupies a fixed 16 triangles, so `pickRouteLineSegmentIndex()`
(`main.js:3449`) raycasts the single route mesh, divides the hit's
`faceIndex` by that fixed count to recover the segment ordinal, and looks
the waypoint index up in the array. `finishRouteInsertPointerInteraction()`
(`main.js:3220`) then splices a new waypoint in at `segmentIndex + 1` on
release — so the insert position always lands between the correct pair of
waypoints regardless of how many dense samples make up the visual line.

While dragging either an existing waypoint or a point being pulled out of
the route line, the orange marker (`clickMarker`, otherwise used for the
last click/search location) follows the cursor and recolours live via
`updateDragSafetyPreview()` (`main.js:3543`), using `sampleLocalSlopeDegrees()`
(`main.js:4506`) — a bilinear-interpolated finite-difference slope estimate
at the exact drag position (step size = one DEM pixel) — fed through the
same `getEnhancedRouteSlopeColorHex()` safe/warning/unsafe palette the route
line itself uses. This gives a safety read on where the point would land
*before* release, rather than only after the route is rebuilt.

### 5.2 Saved routes and export

**Named route storage** (`saveRouteToLocalStorage()` / `loadRouteByName()` /
`deleteRouteByName()`, `main.js:8017`/`7484`/`7567`): routes are stored as a
JSON array under one `localStorage` key (`SAVED_ROUTES_STORAGE_KEY`,
`main.js:7923`), each entry `{ name, savedAt, points }` where `points` holds
only latitude/longitude (elevation, distance, and slope are recomputed on
load by re-sampling the currently-loaded terrain). Saving under a name that
already exists overwrites that entry; anything else is added as a new
entry — so, unlike the single-slot scheme this replaced, an arbitrary
number of named routes can coexist and be loaded/deleted individually from
a dropdown. This means: (a) storage is entirely client-side — nothing is
sent to a server; (b) saved routes are scoped to that specific browser (and
origin/URL) — they will not appear on a different device, browser, or
hostname; (c) if the terrain currently loaded doesn't cover a saved route's
coordinates, loading fails gracefully (partial coverage shows a "some
points were outside range and skipped" message) rather than showing
garbage. Exporting to CSV/GeoJSON (`exportRouteAsCsv()` /
`exportRouteAsGeoJson()`, `main.js:7792`/`7234`) is unrelated to this
storage and produces a downloadable file with the full computed route data
instead.

## 6. On-Screen Data Attribution

The DEM Status panel now cites the source dataset (region name, NASA GSFC
PGDA product, DOI, and citation) directly in the running app — see
`DATA_SOURCES.md` for the full reference list.

## 7. Validation Methodology

There is no automated test suite (section 1), so each logic change described
above was checked directly against the real Nobile Rim 2 data before being
adopted, not just reasoned about in the abstract:

- **DEM cleaning (section 3):** a standalone Node.js script read the actual
  `public/heightmap_float32.bin`, ran the exact same detection logic proposed
  for `main.js`, and printed the specific pixels it would flag along with
  their surrounding value grid, so each candidate fix could be visually
  sanity-checked against real terrain before being written into the app.
  This is how the multi-pass spike removal and the prominent-peak detector's
  parameters (search radius, prominence threshold) were chosen — by checking,
  for the actual dataset, how many pixels each candidate threshold flagged
  and whether known-legitimate terrain (e.g. broad crater rims) was ever
  caught by mistake.
- **Global MOON_ME axis orientation (section 4.3):** the topocentric
  East/North/Up-in-global-frame formula was first validated the same way as
  the meridian-convergence approach it replaced — stepping one small
  distance due north/east in lat/lon and comparing the result numerically
  against the scene's raw local axes — confirming both approaches agree.
  The full 3×3 rotation (not just a single compass-bearing angle) was then
  verified end-to-end using the project's own three.js build in a
  standalone Node.js script: constructing the same
  `computeGlobalAxisOrientationQuaternion()` call used in the app, applying
  it to unit vectors representing each gizmo arm, and confirming the
  rotated directions exactly matched the hand-derived expected values
  (including the ≈174° angle between the rotated +Z arm and local Up,
  matching the independently-computed co-latitude).
- **Route slope fix (section 5):** the corrected segment-slope formula was
  re-derived and cross-checked against sample route data before being
  shipped.
- **UI/rendering changes** (panel layout, gizmo label sizing, marker scale,
  etc.) were verified by running a production build (`npm run build`) after
  each change to catch integration errors, since there is currently no way
  to capture and inspect the live rendered page from outside a browser in
  this environment — such changes rely on manual visual confirmation in the
  browser rather than automated screenshot testing.
- **Route-editing interaction changes (section 5.1)** — undo, drag-to-insert
  on the route line, and the live slope-safety preview — were only checked
  this way (production build succeeds, code paths reasoned through by
  reading them back) as of this document's last-verified date; unlike some
  earlier changes in this section, the actual pointer-drag feel (hit-testing
  accuracy, preview responsiveness) had not yet been manually exercised in a
  real browser at that point, since no headless-browser tooling
  (`chromium-cli`, Playwright, etc.) was available in the authoring
  environment. Treat this specific feature as build-verified but not yet
  interaction-tested until someone confirms it by hand.

## 8. Tech Stack and Deployment

- **Rendering:** [three.js](https://threejs.org/) (WebGL), including the
  `OrbitControls` and `ViewHelper` addons. `OrbitControls.maxPolarAngle` is
  set to `Math.PI` (full range) so the camera can orbit completely around
  and underneath the terrain rather than being capped near the horizon.
- **Lighting:** ambient + hemisphere + two directional lights from above,
  plus one dim upward-facing directional light. The terrain material is
  `THREE.DoubleSide`, so orbiting under the terrain shows its backside with
  flipped normals; with every light above it, that view collapsed into a
  flat grey slab with no readable relief. The upward light only meaningfully
  reaches downward-facing normals, leaving the lit top surface unchanged.
- **Build tool:** [Vite](https://vitejs.dev/); `npm run dev` for local
  development, `npm run build` produces a static `dist/` bundle. `base` is
  set to `"./"` so the emitted `<script>`/`modulepreload` paths are relative
  and the same build works at a site root or under any subpath. The two DEM
  files and the two moon textures are likewise requested through
  `import.meta.env.BASE_URL` rather than root-absolute paths, which
  previously 404'd whenever the app was served from anywhere but `/`.
- **Runtime:** pure client-side static site — no backend server, no
  database, no build-time or runtime API keys. The only server-side
  component is the offline `QGISDEM.py` pre-processing script (Python,
  `rasterio` + `scipy` + `numpy`), which is run once per landing site to
  produce the two static data files the app fetches at runtime.
- **Browser requirements:** any modern browser with WebGL support (the app
  targets desktop Chromium/Firefox; it has not been specifically tuned for
  mobile/touch input).
- **Deployment:** since it is a static site, `dist/` can be hosted from any
  static file host (e.g. GitHub Pages, S3, a plain web server). Because the
  build now uses relative asset paths, **the whole contents of `dist/`**
  (`index.html`, `assets/`, `heightmap_float32.bin`,
  `heightmap_metadata.json`, `moon/`) must be copied into the directory the
  site is served from — the data files can no longer live at the server root
  while the app is served from a subpath.

## 9. Error Handling and Failure Modes

- **Terrain data fails to load** (`loadTerrainData()`, `main.js:1556`
  catch block) — e.g. the network request fails, or `heightmap_float32.bin`
  is corrupt/mismatched with its metadata: the error is logged to the
  browser console, the DEM Status panel shows the raw error message, and
  the full-screen loading overlay is switched into an explicit error state
  (`showLoadingOverlayError()`, red "Failed to Load Map" text) rather than
  being hidden — the user is left on a clear failure screen instead of a
  blank or broken 3D scene. That error state is translucent and sets
  `pointer-events: none`: the overlay spans the viewport at `z-index 9999`,
  and only its `is-hidden` class used to release pointer events, so a failed
  load left an invisible layer swallowing every click and drag — the camera
  could not be rotated or zoomed at all, with nothing on screen suggesting
  the overlay was the cause.
- **Route creation with insufficient elevation data** — if the clicked/added
  waypoints don't yield at least 2 valid terrain samples (e.g. points fall
  outside the loaded DEM's coverage, or land entirely on invalid/NoData
  cells), the Mission panel shows "Traverse Creation Failed / Insufficient
  Valid Elevation Data Along the Traverse" instead of attempting to render a
  route with missing data.
- **`localStorage` unavailable or full** — `writeSavedRoutesList()`
  (section 5.2, `main.js:7946`) wraps the write in a `try`/`catch` and
  returns `false` on failure; `saveRouteToLocalStorage()` then shows an
  explicit "Save Failed — Browser Storage May Be Full" message rather than
  failing silently (this also covers private-browsing modes where
  `localStorage` writes can throw). `getSavedRoutesList()` (`main.js:7926`)
  similarly falls back to an empty list rather than throwing if the stored
  JSON is missing or corrupt.
- **General pattern:** the app favors showing a specific, human-readable
  bilingual error/status message in the relevant panel over throwing an
  unhandled exception or leaving stale/blank UI state — but this is applied
  per-feature as issues were found, not enforced by a single global
  error-boundary mechanism (there is no top-level `try`/`catch` around the
  whole app; an error outside one of the handled paths above could still
  surface as an uncaught console error with no on-screen indication).

## 10. Known Limitations and Future Work

The slope-safety classification (section 5) is a **terrain-slope-only**
preliminary filter, useful as a first-pass screen but not a complete
traverse-safety assessment on its own. It does not yet account for:

- **Rocks and small craters** below the DEM's resolution (5 m/pixel) — a
  hazard smaller than one pixel is invisible to the elevation model
  entirely, regardless of how the slope threshold is tuned.
- **Cross-slope** (side-to-side tilt across the direction of travel) — only
  slope *along* the direction of travel is currently computed; a route that
  looks safe along-track could still traverse a dangerous side-tilt.
- **Rover geometry and centre of gravity** — there is no vehicle-specific
  tip-over, high-centering, or wheel-clearance model; the 10°/15° thresholds
  are generic, not derived from a specific rover design.
- **Soil/regolith bearing strength and trafficability** — the DEM carries
  only elevation, no information about surface material, so loose regolith
  or bearing-capacity hazards are not distinguished from solid terrain.
- **Energy budget** — no traverse-time or power-consumption estimate is
  computed from the route.
- **Illumination** — no sun-angle/shadow analysis for a specific mission
  date/time, which matters near the south pole where permanently-shadowed
  regions and very low sun angles are common.
- **Earth-communication visibility** — no line-of-sight/Earth-occlusion
  analysis along the route.

These are documented as known scope boundaries of the current prototype —
see section 5 for exactly what the slope analysis does compute today. Beyond
the slope-safety model specifically, section 1.1 also notes the deferred
`main.js` state-centralisation work, and section 1 notes the lack of an
automated test suite, both of which are open engineering items rather than
correctness bugs.

Two rendering-performance items are known but not yet addressed. The
terrain is drawn every frame as ~8 M triangles with a
`MeshStandardMaterial`; since it is configured `roughness: 1, metalness: 0`
it is already close to Lambert shading in effect, so a `MeshLambertMaterial`
would look near-identical while running a much cheaper fragment shader, and
this is currently the largest per-frame GPU cost. Separately, the animation
loop renders unconditionally at 60 fps even when nothing on screen is
changing; rendering on demand (camera moved, data changed) would cut idle
GPU load and battery use without affecting responsiveness during
interaction. Reducing the terrain mesh below the DEM's native 2000x2000
would cut triangle count fourfold but is a genuine
detail-vs-performance trade-off rather than a free win, so it has been left
as a deliberate decision for whoever needs it.
