# Edge Bundling: How It Works and How It Was Built

This file explains the Stage 2 edge-bundling view in `pcp-stage1/` from top to bottom. It is written so a new person can understand what the bundling panel does, how it connects to the Stage 1 Parallel Coordinates Plot (PCP), and where each part is implemented.

The current implementation is not a separate visualization with its own data load. It is a linked second panel that reuses the same rows, axes, scales, brushes, hidden-axis state, flipped-axis state, and export workflow as the Stage 1 PCP.

## 1. Files Involved

| File | Purpose |
|------|---------|
| `pcp-stage1/index.html` | Defines the page structure, toolbar, Stage 1 PCP panel, Stage 2 edge-bundling panel, legend, and insight box. |
| `pcp-stage1/app.js` | Starts the app, initializes bundling, loads data, and wires toolbar buttons to exported functions. |
| `pcp-stage1/js/shared.js` | Stores shared data, axis order, hidden axes, flipped axes, brushes, row selection, scales, and common helpers. |
| `pcp-stage1/js/pcp-render.js` | Draws the Stage 1 straight PCP, creates the category filters, handles export, row highlight, layout reset, and calls Stage 2 redraws. |
| `pcp-stage1/js/bundling.js` | Builds and renders the Stage 2 polygonal-strip edge-bundling view. |
| `pcp-stage1/styles.css` | Styles both panels, the toolbar, the legend, brushes, axes, and the bundling panel. |
| `adult_preprocessed_for_pcp (1).csv` | Source data file. Only the first `MAX_ROWS` rows are loaded. |
| `codebooks/*.csv` | Maps encoded numeric category values to readable labels. |

## 2. Big Picture

Stage 1 draws one polyline per data row across all visible axes. Stage 2 groups those row-to-row movements into wider strips.

Instead of drawing 5,000 individual bundled lines, Stage 2 does this:

1. Read the same visible axes as the PCP.
2. Read the same selected rows from the shared brush/filter state.
3. For each visible axis, group rows into clusters.
4. For each neighboring pair of visible axes, count how many rows move from each cluster on the left axis to each cluster on the right axis.
5. Convert those counted flows into strip polygons.
6. Draw darker strips for bigger flows.
7. Allow hover/click on axes, clusters, and strips to explain what the user is seeing.

The result is easier to read than thousands of overplotted lines when many rows share similar movements.

## 3. Startup Order

The app starts in `pcp-stage1/app.js`.

Step by step:

1. `init()` runs when the module loads.
2. `initBundling()` from `bundling.js` finds the Stage 2 canvas and SVG overlay.
3. `loadData()` from `pcp-render.js` loads the CSV and codebooks.
4. `loadData()` stores rows through `setRows(data)` in `shared.js`.
5. `rebuildDomainCodesCache()` discovers the available category codes for nominal axes.
6. `renderAll({ immediate: true, skipBundling: true })` draws the Stage 1 PCP first.
7. Category filters are built.
8. Codebooks finish loading and labels are updated.
9. `deferBundlingAfterPcp()` schedules the Stage 2 edge-bundling render.

This order matters because the bundling panel needs loaded rows, visible dimensions, code domains, and scales before it can build strips.

## 4. Shared State

The most important shared values live in `pcp-stage1/js/shared.js`.

| Shared item | Meaning |
|-------------|---------|
| `rows` | Loaded row objects from the CSV. |
| `MAX_ROWS` | Number of rows loaded from the source CSV. Current value: `5000`. |
| `DEFAULT_ORDER` | Initial left-to-right order of PCP axes. |
| `visibleOrder` | Current saved/reordered axis order. |
| `hidden` | Set of axes that are currently hidden. |
| `flipped` | Per-axis boolean map for flipped vertical direction. |
| `brushByDim` | Per-axis brush/filter state. |
| `layoutGeneration` | A counter bumped when layout changes, used to invalidate cached bundling geometry. |
| `CONTINUOUS` | Set of continuous axes. All other axes are treated as nominal encoded axes. |
| `codebooks` | Maps encoded values to readable labels. |

Stage 1 and Stage 2 both call the same helper functions:

| Helper | Used for |
|--------|----------|
| `visibleDims()` | Returns axes in `visibleOrder` excluding hidden axes. |
| `buildYScaleMap(dims, innerHeight)` | Builds matching y-scales for all visible dimensions. |
| `yPixelFromScale(scales, dim, row)` | Converts a row value into a y-position on an axis. |
| `computeSelectionMask()` | Computes which rows are selected after all active brushes and filters. |
| `applyBrushFromSelection(dim, yScale, selection)` | Converts a visual D3 brush range into data-domain filter state. |
| `domainCodes(dim)` | Returns the known category codes for a nominal axis. |
| `labelFor(dim, val)` | Turns encoded values into human labels where codebooks exist. |

Because both panels share these functions, the bundling endpoints line up with the PCP axes and the selection count stays the same in both views.

## 5. HTML Structure

The Stage 2 panel is defined in `pcp-stage1/index.html`.

It has two layers:

```html
<canvas id="lines-bundle" width="1180" height="420"></canvas>
<svg class="overlay overlay-bundle" id="overlay-bundle" width="1180" height="420"></svg>
```

The canvas draws the dense strip polygons. The SVG overlay draws axes, ticks, labels, flip/hide controls, brush rectangles, dashed bundling axes, and transparent interaction targets.

This split is intentional:

| Layer | Why it is used |
|-------|----------------|
| Canvas | Fast for drawing many filled polygons. |
| SVG | Easier for axes, labels, brushes, and pointer interactions. |

The Stage 2 insight box is also in `index.html`:

```html
<div id="bundle-insight" class="insight-box" aria-live="polite">
```

`bundling.js` updates that box when the user clicks or hovers a meaningful object.

## 6. Constants That Control the Bundling

The current constants are at the top of `pcp-stage1/js/bundling.js`.

| Constant | Value | Meaning |
|----------|-------|---------|
| `CONT_BINS` | `26` | Continuous axes are grouped into 26 vertical bins. |
| `CLUSTER_SCALE` | `0.15` | Cluster bands are compressed when they enter the internal bundling axes. |
| `BUNDLE_FRAC_A` | `0.22` | First internal bundling axis is placed 22% across a span between two data axes. |
| `BUNDLE_FRAC_B` | `0.78` | Second internal bundling axis is placed 78% across a span between two data axes. |
| `BEZIER_SAMPLES` | `20` | Number of samples used to approximate curved boundaries and center curves. |
| `B_ITERATIONS` | `16` | Number of attraction iterations applied to center curves. |
| `MAX_STRIPS_PER_SPAN` | `36` | Maximum number of strips drawn between any two neighboring axes. Smaller flows are merged. |
| `MIN_CLUSTER_PX` | `4` | Minimum visual height for a cluster band. |
| `DEBOUNCE_MS` | `120` | Delay used to avoid recomputing strips too often during interactions. |
| `FIXED_BUNDLING_STRENGTH` | `0.65` | Internal fixed strength for center-curve attraction. |
| `FIXED_STRIP_GAMMA` | `0.55` | Internal fixed gamma used for grayscale density mapping. |

There are no user-facing sliders for bundling strength or strip gamma. Those controls were removed because they were not working reliably. The values are fixed in code so the visualization remains stable and reproducible.

## 7. What Is a Cluster?

Stage 2 does not draw a separate strip for every row. It first groups rows into clusters on each axis.

The helper is:

```js
function clusterBin(dim, row)
```

For continuous axes:

1. Read the normalized value from the row.
2. Clamp it between 0 and 1.
3. Multiply it by `CONT_BINS`.
4. Floor the result to get an integer bin.
5. Keep the maximum bin at `CONT_BINS - 1`.

For nominal axes:

1. Read the encoded category value.
2. Use that number directly as the cluster id.

Example:

| Axis type | Row value | Cluster result |
|-----------|-----------|----------------|
| Continuous | `0.42` | Bin around `floor(0.42 * 26) = 10` |
| Nominal | `occupation_encoded = 4` | Cluster `4` |

The function:

```js
function clusterKey(dim, bin)
```

turns a dimension and bin into a unique key like:

```text
age|10
occupation_encoded|4
```

This avoids mixing clusters from different axes.

## 8. Building Axis Bands

The main model builder is:

```js
function buildStripModel(dims, scales, mask)
```

It starts by building `axisBands`.

For each visible dimension:

1. Find the x-position of that axis.
2. Get the matching y-scale from `buildYScaleMap()`.
3. Loop through all rows.
4. If there is an active brush/filter, skip rows outside the current selection.
5. Compute the row's cluster bin.
6. Store the row index and y-position inside that cluster.

After rows are grouped, each cluster becomes an axis band:

```js
{
  dim,
  bin,
  key,
  count,
  rows,
  x,
  y0,
  yMinus,
  yPlus
}
```

Field meanings:

| Field | Meaning |
|-------|---------|
| `dim` | Axis name. |
| `bin` | Continuous bin number or nominal code. |
| `key` | Unique cluster key such as `age|10`. |
| `count` | Number of selected rows in the cluster. |
| `rows` | Row indices in the cluster. |
| `x` | X-position of the real data axis. |
| `y0` | Center y-position of the cluster band. |
| `yMinus` | Top or lower bound of the cluster band in pixels. |
| `yPlus` | Bottom or upper bound of the cluster band in pixels. |

If a cluster would be too thin to interact with, the code expands it to at least `MIN_CLUSTER_PX`.

## 9. Building Pair Flows

After axis bands are known, Stage 2 loops through every adjacent pair of visible axes.

For example, if the visible axes are:

```text
age, sex_encoded, race_encoded
```

then the adjacent pairs are:

```text
age -> sex_encoded
sex_encoded -> race_encoded
```

For each pair:

1. Compute the real axis x-positions: `xA` and `xB`.
2. Compute the internal bundling-axis positions:
   - `xAp = xA + spanW * BUNDLE_FRAC_A`
   - `xBp = xA + spanW * BUNDLE_FRAC_B`
3. Add those internal x-positions to `bundlingAxisXs` so the SVG overlay can draw dashed bundling axes.
4. Loop through selected rows.
5. Find the source cluster on the left axis.
6. Find the target cluster on the right axis.
7. Count the flow from source cluster to target cluster.

A flow object looks like:

```js
{
  ca,
  cb,
  count,
  rows
}
```

Field meanings:

| Field | Meaning |
|-------|---------|
| `ca` | Source cluster/bin on the left axis. |
| `cb` | Target cluster/bin on the right axis. |
| `count` | Number of selected rows moving through this source-target pair. |
| `rows` | Row indices belonging to the flow. |

The flows are sorted largest first. If there are more than `MAX_STRIPS_PER_SPAN`, the smaller flows are merged into one fallback flow. This keeps the panel readable and protects performance.

## 10. Internal Bundling Axes

Between every pair of real PCP axes, Stage 2 creates two internal dashed axes.

They are not data dimensions. They are construction guides used to shape strips:

```text
real axis A -> internal bundling axis A' -> internal bundling axis B' -> real axis B
```

The real data cluster can be tall because many rows may occupy slightly different y-positions. Before the strip enters the middle bundled area, the band is compressed with:

```js
function scaleClusterTriple(y0, yMinus, yPlus, s = CLUSTER_SCALE)
```

This keeps the center bundle narrower while still showing the full data-axis band at the endpoints.

With `CLUSTER_SCALE = 0.15`, only 15% of the original cluster height is used around the cluster center on the internal bundling axis.

## 11. Center Curves

Each flow gets a center curve between the two internal bundling axes.

The function:

```js
function sampleBundlingCenter(x0, y0, x1, y1)
```

builds a cubic Bezier from the left internal bundling point to the right internal bundling point.

Control points:

| Point | Meaning |
|-------|---------|
| `p0` | Start point on internal axis A'. |
| `p1` | One-third across, same y as start. |
| `p2` | Two-thirds across, same y as end. |
| `p3` | End point on internal axis B'. |

The curve is sampled into `BEZIER_SAMPLES + 1` points.

## 12. Bundling Attraction

After center curves are sampled, they are passed through:

```js
function bundleCenterCurves(curves)
```

This is a simplified attraction step:

1. Copy all center curves.
2. For each iteration:
3. For each interior point index on the curves:
4. Compute the mean y-position across all curves at that same point index.
5. Move every curve's point slightly toward that mean.

The movement amount is:

```js
step = FIXED_BUNDLING_STRENGTH * 0.12
```

With `FIXED_BUNDLING_STRENGTH = 0.65`, nearby flow paths are gently pulled toward a shared center. This creates the visible bundled effect without needing a user-facing strength slider.

Important detail: the first and last points are not moved. Endpoints stay anchored to their clusters.

## 13. Turning a Center Curve Into a Strip

The function:

```js
function buildPolygonalStrip(xA, xAp, xBp, xB, bandA, bandB, bundledCenter)
```

builds the full polygon for one flow.

It has three parts:

1. A fan from the real left data axis to the left internal bundling axis.
2. A middle offset strip around the bundled center curve.
3. A fan from the right internal bundling axis to the real right data axis.

### 13.1 Left Fan

The left fan is built by:

```js
bezierFanPolygon(xA, dataA.yPlus, dataA.yMinus, xAp, bunA.yPlus, bunA.yMinus)
```

It connects the full data-axis cluster band to the smaller compressed band on the internal bundling axis.

### 13.2 Middle Offset Strip

The middle strip is built by:

```js
offsetCenterStrip(bundledCenter, halfW0, halfW1)
```

For every sampled point on the center curve:

1. Estimate the local curve direction.
2. Compute a perpendicular normal vector.
3. Move one point to one side of the curve.
4. Move another point to the other side.
5. Interpolate the half-width from left cluster size to right cluster size.

This creates a filled ribbon around the curve.

### 13.3 Right Fan

The right fan mirrors the left fan:

```js
bezierFanPolygon(xBp, bunB.yPlus, bunB.yMinus, xB, dataB.yPlus, dataB.yMinus)
```

It expands from the compressed internal band back to the full data-axis cluster band.

### 13.4 Merging the Three Parts

The function:

```js
mergeStripLegs(leg1, leg2, leg3)
```

stitches the left fan, middle offset strip, and right fan into one closed polygon. That polygon is what gets drawn on the canvas.

## 14. Strip Model Output

At the end of `buildStripModel()`, the returned model is:

```js
{
  strips,
  axisBands,
  bundlingAxisXs,
  maxCount,
  gen
}
```

| Field | Meaning |
|-------|---------|
| `strips` | All strip polygons for all adjacent axis pairs. |
| `axisBands` | Cluster bands on real axes. |
| `bundlingAxisXs` | Dashed internal bundling-axis x-positions. |
| `maxCount` | Largest strip count in the current model. Used for density shading. |
| `gen` | Layout generation number for cache validation. |

This model is stored in `pickData` so hover/click can inspect the same geometry that was drawn.

## 15. Caching

Strip geometry is cached in:

```js
const stripCache = new Map();
```

The cache key includes:

1. Visible dimensions.
2. Layout generation.
3. Selection signature.

The selection signature is built by:

```js
function selectionSignature(mask)
```

If there is no brush, the signature is simply:

```text
all
```

If rows are selected, the code creates a lightweight hash from selected row indices. This makes it possible to reuse strip geometry when nothing important changed.

The cache is cleared when layout or data meaning changes, for example:

| Action | Why cache must clear |
|--------|----------------------|
| Flip an axis | Y-positions change. |
| Hide an axis | Visible dimension pairs change. |
| Reset layout | Axis order and visibility change. |
| Brush/filter update | Selected rows and cluster counts change. |

Hover-only changes can use `repaintOnly`, so the geometry is not recomputed just to change highlight colors.

## 16. Rendering the Bundling Panel

The main drawing function is:

```js
function redrawBundling(styleOpt)
```

It does this:

1. Stop early if the canvas, context, or rows are not ready.
2. Read visible dimensions.
3. Resize the canvas for device pixel ratio.
4. Fill the bundling canvas background.
5. If fewer than two axes are visible, draw only axes and stop.
6. Build y-scales using `buildYScaleMap(dims, bundleInnerH)`.
7. Compute the current selection mask.
8. Get the strip model from cache or rebuild it.
9. Store the model in `pickData`.
10. Draw the SVG axes with `renderBundleAxes()`.
11. Sort strips smallest to largest.
12. Draw every strip to canvas.

The strips are sorted by count so smaller strips are drawn first and larger strips can remain visible on top.

## 17. Density Shading

The fill color for a strip comes from:

```js
function grayForCount(count, maxCount)
```

Steps:

1. Convert the strip count into a ratio:

```js
t = count / maxCount
```

2. Apply fixed gamma:

```js
g = Math.pow(t, FIXED_STRIP_GAMMA)
```

3. Convert it into a grayscale value:

```js
v = Math.round(255 * (1 - g * 0.88))
```

4. Return:

```js
rgb(v, v, v)
```

Large flows get smaller `v`, so they become darker. Small flows stay lighter.

## 18. Hover and Click Interaction

The SVG overlay listens for mouse movement and click events.

Registered in `initBundling()`:

```js
overlay
  .on("mousemove", onOverlayMove)
  .on("mouseleave", ...)
  .on("click", onOverlayClick)
```

The hit-testing function is:

```js
function findBundleHit(mx, my)
```

It checks in this order:

1. Axis cluster bands.
2. Strip polygons.
3. Axis area.

For strip hit-testing, it uses:

```js
function pointInPoly(x, y, poly)
```

When hover state changes:

1. `hoverAxisDim`, `hoverClusterKey`, or `hoverStripId` is updated.
2. `scheduleBundleRedraw({ repaintOnly: true })` redraws the same model with highlight styling.

When the user clicks:

1. `onOverlayClick()` finds what was clicked.
2. It updates `#bundle-insight`.
3. It explains the selected axis, cluster, or strip.

## 19. Bundling Axis Rendering

The function:

```js
function renderBundleAxes(dims, scales, axisBands, bundlingAxisXs)
```

draws all SVG overlay elements:

1. Clears old SVG content.
2. Draws dashed internal bundling axes.
3. Draws each real data axis.
4. Draws ticks and labels.
5. Adds axis title text.
6. Adds `flip` and `hide` text controls.
7. Adds D3 vertical brushes.
8. Adds transparent cluster hit rectangles.

The real data axes use the same scale logic as the Stage 1 PCP:

| Axis type | Scale |
|-----------|-------|
| Continuous | `d3.scaleLinear()` from 0 to 1, flipped if needed. |
| Nominal | `d3.scalePoint()` using encoded category codes, flipped if needed. |

The dashed internal bundling axes are drawn only as construction guides.

## 20. Brushing in the Bundling Panel

The bundling panel has its own D3 brush on each visible axis, but it writes to the same shared `brushByDim` map used by Stage 1.

Brush flow:

1. User drags on a Stage 2 axis.
2. D3 brush creates a pixel selection.
3. `applyBrushFromSelection(dim, yScale, ev.selection)` converts pixels to data filters.
4. `brushByDim` is updated.
5. `stripCache.clear()` clears old geometry.
6. `requestFullRerender()` dispatches a shared event.
7. `pcp-render.js` listens for that event and redraws Stage 1.
8. Stage 1 redraw then schedules Stage 2 redraw.

This is why brushing in either panel updates both panels.

## 21. Flip and Hide in the Bundling Panel

Each Stage 2 axis has text controls:

```text
flip
hide
```

When `flip` is clicked:

1. `flipped[dim]` is toggled.
2. Any brush on that dimension is removed.
3. `layoutGeneration` is bumped.
4. The strip cache is cleared.
5. A full rerender is requested.

When `hide` is clicked:

1. The dimension is added to `hidden`.
2. Any brush on that dimension is removed.
3. `layoutGeneration` is bumped.
4. The strip cache is cleared.
5. A full rerender is requested.

Hidden axes are removed from both the PCP layout and the Stage 2 bundling layout.

## 22. How Stage 1 Triggers Stage 2

Stage 1 calls Stage 2 from `pcp-stage1/js/pcp-render.js`.

The important function is:

```js
function redrawCanvasAndStatus(styleOpt)
```

After Stage 1 redraws its canvas and status, it does:

```js
if (styleOpt && styleOpt.immediate) renderBundlingImmediate(styleOpt);
else scheduleBundleRedraw();
```

So the normal render flow is:

```text
Stage 1 redraw -> update status -> schedule Stage 2 redraw
```

Immediate rendering is used for export or first load. Scheduled rendering is used for ordinary interactions so rapid changes do not cause repeated expensive rebuilds.

## 23. Debounced Redraws

Stage 2 redraws are scheduled by:

```js
export function scheduleBundleRedraw(styleOpt)
```

It waits `DEBOUNCE_MS` unless the redraw is immediate or repaint-only.

Then it calls:

```js
runBundleJob(styleOpt)
```

`runBundleJob()`:

1. Increments `bundleComputeGen`.
2. Optionally updates the status text to `Building polygonal strips...`.
3. Uses `requestAnimationFrame()`.
4. Skips stale jobs if a newer one has started.
5. Calls `redrawBundling()`.
6. Dispatches the `pcp-bundle-done` event.

This keeps the app responsive during brush and hover interactions.

## 24. Export Behavior

PNG export is handled in `pcp-stage1/js/pcp-render.js` by:

```js
export function exportPNG()
```

It includes both panels:

1. Re-render Stage 1 in high-contrast mode.
2. Re-render Stage 2 immediately.
3. Create a new export canvas.
4. Draw the Stage 1 canvas.
5. Draw the Stage 2 canvas below it.
6. Serialize and draw the Stage 1 SVG overlay.
7. Serialize and draw the Stage 2 SVG overlay.
8. Save the result as `pcp-edge-bundling.png`.
9. Restore normal rendering.

CSV and JSON exports use `computeSelectionMask()` and therefore export the same selected rows that both panels show.

## 25. What Happens During Common User Actions

### 25.1 Initial Load

```text
app.js init
-> initBundling
-> loadData
-> draw Stage 1 PCP
-> load labels
-> draw Stage 2 strips
```

### 25.2 Brush an Axis in Stage 1

```text
D3 brush in pcp-render.js
-> applyBrushFromSelection
-> redraw Stage 1
-> schedule Stage 2
-> compute selected rows
-> rebuild strips from selected rows
```

### 25.3 Brush an Axis in Stage 2

```text
D3 brush in bundling.js
-> applyBrushFromSelection
-> clear strip cache
-> requestFullRerender
-> pcp-render.js redraws Stage 1
-> Stage 1 schedules Stage 2
```

### 25.4 Hover a Strip

```text
mousemove on SVG overlay
-> findBundleHit
-> set hoverStripId
-> repaint same strip model
-> hovered strip becomes colored
-> unrelated strips fade
```

### 25.5 Click a Strip

```text
click on SVG overlay
-> findBundleHit
-> read strip details from pickData
-> update bundle insight box
```

### 25.6 Hide an Axis

```text
click hide
-> add axis to hidden set
-> remove that axis brush
-> bump layoutGeneration
-> clear strip cache
-> redraw both panels
```

### 25.7 Flip an Axis

```text
click flip
-> toggle flipped[dim]
-> remove that axis brush
-> bump layoutGeneration
-> clear strip cache
-> rebuild scales
-> redraw both panels
```

## 26. Why Canvas Plus SVG Is Used

Canvas is used for strip drawing because a bundling panel can contain many filled polygons, and canvas is faster for repeated bulk drawing.

SVG is used for:

1. Axis ticks.
2. Axis labels.
3. D3 brushes.
4. Flip/hide controls.
5. Invisible cluster hit rectangles.
6. Pointer event capture.

This hybrid approach keeps drawing fast while preserving clear interactions.

## 27. Important Implementation Guarantees

The bundling panel is expected to preserve these rules:

1. It must use the same loaded data rows as Stage 1.
2. It must use the same visible axes as Stage 1.
3. It must use the same y-scale semantics as Stage 1.
4. It must use the same brush/filter selection as Stage 1.
5. Hidden axes must be removed from both panels.
6. Flipped axes must affect both panels.
7. Brushing in either panel must update both panels.
8. Export PNG must include both panels.
9. Export CSV/JSON must reflect the current shared selection.
10. Removed tuning controls must stay removed unless deliberately rebuilt.

## 28. Debugging Checklist

If the bundling panel does not look right, check these in order:

1. Open the browser console and look for `Strip bundling failed`.
2. Confirm the CSV loaded and the status shows `Selected ... / 5000 rows`.
3. Confirm `visibleDims()` returns at least two axes.
4. Confirm `buildYScaleMap(dims, bundleInnerH)` is returning scales for every visible axis.
5. Confirm `computeSelectionMask()` is not selecting zero rows unless the brushes really exclude everything.
6. Confirm `stripCache.clear()` is called after flip, hide, brush, or reset changes.
7. Confirm `layoutGeneration` is bumped after layout changes.
8. Confirm `renderBundleAxes()` is called after the model is built.
9. Confirm the canvas has nonzero width and height after device-pixel-ratio scaling.
10. Confirm the SVG overlay is not blocking canvas visibility with an opaque fill.

## 29. Where to Change Things Safely

| Desired change | File/function to edit |
|----------------|-----------------------|
| Change number of continuous bins | `CONT_BINS` in `bundling.js` |
| Change how strongly center curves bundle | `FIXED_BUNDLING_STRENGTH` in `bundling.js` |
| Change density contrast | `FIXED_STRIP_GAMMA` in `bundling.js` |
| Change maximum strips per axis pair | `MAX_STRIPS_PER_SPAN` in `bundling.js` |
| Change panel size | `bundleHeight`, `bundleInnerH`, and related CSS/layout in `shared.js` and `styles.css` |
| Change axis order | `DEFAULT_ORDER` in `shared.js` |
| Change class colors | `CLASS_COLORS` in `shared.js` and CSS variables in `styles.css` |
| Change tooltip/insight wording | `setBundleInsight()` calls in `bundling.js` |
| Change export composition | `exportPNG()` in `pcp-render.js` |

If a change affects geometry, clear `stripCache` and bump `layoutGeneration` where appropriate.

## 30. Mental Model Summary

Think of the Stage 2 panel as a grouped version of the Stage 1 PCP.

Stage 1 says:

```text
Here are individual rows moving across axes.
```

Stage 2 says:

```text
Here are the main groups of rows moving between neighboring axes.
```

The core pipeline is:

```text
shared rows
-> visible axes
-> shared scales
-> shared selection mask
-> axis clusters
-> adjacent-axis flows
-> internal bundling axes
-> bundled center curves
-> offset strip polygons
-> grayscale density rendering
-> hover/click insight
```

That is the whole edge-bundling build in one line.

