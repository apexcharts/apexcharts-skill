# apex-analyst: in-chart analysis toolbar

Verified against **apex-analyst 0.7.0** (published 2026-12-16), by reading its shipped code and running it against apexcharts 8.1.0 and 8.8.1, on 2026-12-16. Where this file and the package README disagree, this file follows the code.

`apex-analyst` is a **separate npm package**, not part of `apexcharts` and not in any apexcharts bundle (`apexcharts/full` included). It is a Weave plugin that puts an analysis toolbar above a chart: summary statistics, the latest figures (KPIs), the data table, trend and moving-average lines, control limits with run rules, anomalies, a running total, a forecast, a focus filter, cross-chart selection and a generated walkthrough. The **viewer** switches tools on and off from the toolbar. There is no option to switch a tool on from config.

Use it when the user wants the people looking at a chart to explore it. Do not use it to draw a line the chart must always show: compute that series yourself (or use `forecastDataPoints` / annotations).

---

## Install

```bash
npm install apex-analyst apexcharts
```

```js
import ApexCharts from 'apexcharts'
import 'apexcharts/features/weave'   // already in the default and full bundles; needed with apexcharts/core or a per-type entry
import { install } from 'apex-analyst'

install(ApexCharts)                  // once, before creating charts; idempotent

new ApexCharts(el, {
  chart: { type: 'line' },
  series: [{ name: 'MRR', data: [/* ... */] }],
  plugins: [{ name: 'analyst' }],    // the plugin name is 'analyst', not 'apex-analyst'
}).render()
```

**Every chart on the page:**

```js
import { installOnEveryChart } from 'apex-analyst'

const analystOptions = { tools: ['summary', 'data', 'trend'] }
installOnEveryChart(ApexCharts, analystOptions)  // BEFORE any chart is created
```

**Script tag** (global `ApexAnalyst`, loaded after apexcharts):

```html
<script src="https://cdn.jsdelivr.net/npm/apexcharts@8.8.1/dist/apexcharts.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/apex-analyst@0.7.0/apex-analyst.min.js"></script>
<script>
  ApexAnalyst.installOnEveryChart(ApexCharts)
</script>
```

**React / Vue / Angular wrappers:** call `install(ApexCharts)` once at module scope with the `apexcharts` import, then put `plugins: [{ name: 'analyst' }]` in the options object you pass to the wrapper. If you use a wrapper's tree-shaken `/core` entry (`react-apexcharts/core`, `vue3-apexcharts/core`), import `ApexCharts` from `apexcharts/core` for the `install` call as well (importing `apexcharts` loads the full default bundle, Weave included, which undoes the tree-shaking) and add `import 'apexcharts/features/weave'`, or no toolbar appears and nothing is logged.

**ESM only.** Import it with `import` (a bundler, an `.mjs` file, a `"type": "module"` project, or `await import('apex-analyst')` from CommonJS). `require('apex-analyst')` does not work in 0.7.0: Node loads the bundle as ESM, so the require returns an empty object (Node 22) or throws `ERR_REQUIRE_ESM` (older Node).

---

## Why no toolbar appears (check in this order)

1. **apexcharts is older than 7.2.0.** npm 7 or later refuses the install with `ERESOLVE` (the peer range is `apexcharts >=7.2.0`). If it was forced (`--force`, `--legacy-peer-deps`) or a package manager only warned, an apexcharts 6.x to 7.1.x chart logs `[apexcharts] plugin "analyst" targets Weave API v2, host is v1; skipped.` and draws no toolbar. Below 6.0, `install()` throws a TypeError because `ApexCharts.registerPlugin` does not exist. Upgrade apexcharts.
2. **Weave is not loaded.** From `apexcharts/core` or a per-type entry, add `import 'apexcharts/features/weave'`.
3. **The chart was created before `install` / `installOnEveryChart` ran.** Plugins are resolved when the chart is built, and again only when its `plugins` array is replaced; `updateSeries`, or `updateOptions` without `plugins`, does not attach it. A chart that listed `{ name: 'analyst' }` itself logs `[apexcharts] plugin "analyst" is not registered.`; one that relied on `installOnEveryChart` logs nothing. Install before creating charts, or call `chart.updateOptions({ plugins: [{ name: 'analyst', options: analystOptions }] })` on the existing chart, which attaches the toolbar without recreating it (repeat the options and any other plugins the chart lists: the array replaces, and the entry does not inherit `installOnEveryChart`'s options).

These console messages come only from builds that keep console output (the npm entries, `dist/apexcharts.js`, `dist/apexcharts.full.min.js`). The default script-tag file `dist/apexcharts.min.js` strips them, so there both failures are silent: load `dist/apexcharts.js` while debugging.
4. **The chart has its own top-level `plugins` array while `installOnEveryChart` is in use.** A chart's array **replaces** the global default rather than merging with it, so it must list `{ name: 'analyst', options }` itself, repeating the options given to `installOnEveryChart`: the chart's entry does not inherit them.
5. **`enabled: false`** was passed. The toolbar waits for `page()` (from `apex-analyst`), which attaches it to every chart that carries the plugin.

## Why one tool's button is missing

A tool that cannot read this chart, or that the licence does not cover, is **absent** from the toolbar rather than disabled. A menu with no applicable tools is not drawn at all (a pie has no Overlay menu). Check, in order:

- **A misspelled id in `tools`.** Unknown ids are **dropped silently**, with no console message. Use the exact ids below (`movingAverage` is camelCase).
- **The licence** (see Licensing). With no key, only `summary`, `data` and `trend` appear.
- **The chart type and the data** (the "Shown when" column below). Many tools need each value to be the whole observation, which means **line, area, scatter, bar or column**; and no drawing or projecting tool appears on **horizontal bars**.
- **The apexcharts version** (see Version requirements).

---

## Options

Passed per chart as `plugins: [{ name: 'analyst', options: { ... } }]`, or once as the second argument of `installOnEveryChart`. These are the only three.

| Option | Type | Meaning |
|---|---|---|
| `tools` | `string[]` | Narrow **and order** the toolbar by tool id. Omit for every tool. Menus are laid out in the order their first tool appears in the list. |
| `enabled` | `boolean` | `false` keeps the plugin loaded but renders no toolbar until `page()` is called. |
| `label` | `string` | What another chart's Selection readout calls this chart. Defaults to the chart's `title.text` (apexcharts 7.5.0 or later), then to the container's `id`. Display only. |

## Tool ids

19 tools, in toolbar order. The `tools` option accepts every id below. "Whole-observation charts" means line, area, scatter and bar/column, where each value is the plotted observation.

| id | Menu | Plan | Shown when |
|---|---|---|---|
| `summary` | Inspect | every plan | Any chart with values. The Trend and Fit columns appear only on line, area, bar, column, scatter, bubble, candlestick and boxPlot, and need 6 or more observations per series. |
| `kpis` | Inspect | Premium | Whole-observation charts. Per series: the latest value (rightmost on the x axis), the change on the point before it, and a sparkline. The percentage is shown only on a positive base. |
| `data` | Inspect | every plan | Any chart with values, except where value readouts are withheld (see below), where it is not offered. Pointing at a row marks the point only on upright axis charts (line, area, vertical bar/column, scatter, bubble, candlestick, boxPlot, rangeArea, streamgraph, and vertical rangeBar, waterfall and dumbbell; a `dumbbell` chart is horizontal unless `plotOptions.bar.horizontal` is `false`); never on horizontal bars (horizontal rangeBar, waterfall and dumbbell included) or on pie, donut, polarArea, radialBar, gauge, waffle, heatmap, treemap, radar, violin, raincloud, funnel, pyramid, sunburst or icicle. |
| `trend` | Overlay | every plan | A drawing tool (see below). Draws from 2 points. Also offered on bubble, candlestick and boxPlot, where it fits the y value, the close or the third quartile. |
| `movingAverage` | Overlay | Premium | Drawing tool on whole-observation charts; a series with 6 or more points. |
| `ema` | Overlay | Premium | Drawing tool on whole-observation charts; a series with 6 or more points. |
| `bands` | Overlay | Premium | Drawing tool on whole-observation charts; a series with 6 or more points. |
| `limits` | Overlay | Premium | Drawing tool on whole-observation charts; not when every series is flat. A 3-sigma band plus three run rules (8 points in a row on one side of the mean, 6 in a row each rising or falling, 2 of 3 beyond 2 sigma on one side), read along the x axis. Run rules catch level shifts and drifts, not single outliers. |
| `anomalies` | Overlay | Premium | Drawing tool on whole-observation charts; a series with 5 or more points and spread in its middle half. Uses Tukey fences, so it can disagree with `limits` (3 sigma) on purpose. The tool for a single outlier. |
| `contribution` | Inspect | Premium | Amounts, not levels: bar and column (either orientation), pie, donut, polarArea, funnel, pyramid, waffle and treemap. Not line, area, scatter, radialBar or gauge. |
| `correlations` | Inspect | Premium | Whole-observation charts (horizontal bars included) with 2 or more visible series. Pairs are matched on x and need 5 shared points. |
| `distribution` | Inspect | Premium | A series with 8 or more observations. |
| `cumulative` | Transform | Premium | Vertical bar and column charts only (not horizontal), with a visible series of 2 or more values. |
| `forecast` | Transform | Premium | Whole-observation charts (not horizontal bars) when a visible series has 6 or more points **and its data carries numeric x**: `{ x: timestamp, y }` or `[timestamp, y]` (epoch ms, or Date objects). It reads the first datum, not `xaxis.type`: date strings, bare values with `xaxis.categories`, or `labels` get no Forecast even on a datetime axis. **Never write x as a numeric string** (`{ x: '2021', y }`): it passes the test, but the chart treats it as a category, so Forecast projects from slot numbers. Pressing it rescales the x axis to cover only the projected points, and your own series drops off the plot (its line, area or bars are no longer drawn) until Forecast is switched off. A straight least-squares line projected about a tenth of the series ahead (at least 1, at most 12 points); no seasonality, no interval. On a bar chart the projection is a second series, so bars get narrower while it is on. |
| `focus` | Transform | Premium | Isolates one series (2 or more series), and on an upright axis chart dims rows outside a value range per series (where values are comparable) or outside ticked categories. Category boxes appear only when every visible series sits on the chart's category slots (x positions exactly 1, 2, ..., n): line, area, scatter, rangeArea, streamgraph, boxPlot and candlestick on a category x axis. A category-axis bar or column chart gets the value range only. A datetime axis gets no boxes, and a numeric axis gets them only when its x values are exactly 1, 2, ..., n, with the boxes labelled by those numbers. Past 100 categories a note replaces the boxes. Dimming draws on the plugin's layer and never removes data. |
| `selection` | Inspect | Premium | The chart is coordinated with another chart on the page (apexcharts 7.3.0 or later). |
| `register` | Inspect | Premium | apexcharts 7.5.0 or later (7.5.1 recommended, see Version requirements). Lists what is drawn and who drew it. |
| `narrative` | Inspect | Premium | The other tools produced 2 or more findings. English only. |
| `present` | its own button | Premium | 2 or more findings. Steps through them with the chart in each finding's state. |

**Search** is not a tool id: a Search button appears at the end of any toolbar with five tools or more, and **Ctrl+K / Cmd+K** opens it while focus is in that chart's toolbar or pane.

**How does this work?** The statistical readouts (Summary, KPIs, Contribution, Correlations, Distribution) end in a collapsed block naming their conventions (sample standard deviation, interpolated quartiles, the bin rule). Present explains the tool behind the current slide and Narrative every tool behind its findings, which is the only place the Trend, Anomalies, Limits and Forecast explanations appear. Data, Focus, Selection and Register have no such block, and the Moving average, EMA, Bands and Cumulative explanations are never shown (those tools are not readouts and report no findings).

**Drawing tools** (`trend`, `movingAverage`, `ema`, `bands`, `limits`, `anomalies`) are **absent on horizontal bars**, where the value runs along x. A vertical bar or column chart gets them whether its x axis holds categories, dates or numbers (the package README's statement that category-axis bars lose them is out of date). They also need some visible series with at least two distinct x values. Range, dumbbell, waterfall, streamgraph, heatmap, radar and histogram charts get no overlay tool.

**Value readouts are withheld** on `histogram`, and on a `sunburst` or `icicle` whose data nests `children`, because the chart hands the plugin bin counts or only the roots of the tree. The tree rule depends on the data: a sunburst or icicle given flat data keeps its readouts. On cores that report the raw sample (`observations`), a boxPlot or violin derived from a sample is treated like a histogram, while one you precomputed keeps its readouts. `register` stays on all of them.

**Treemap** is not withheld (the host reports its leaves), but it is an axis-less encoded type: it gets Summary, Data, Contribution and Register, Distribution when a visible series has 8 or more leaves, Narrative and Present once the tools reach 2 findings, Focus with 2 or more series (isolate only, never dimming), and never the drawing tools, KPIs, Correlations, Forecast or Cumulative.

---

## Version requirements

Each feature is detected at runtime, so an older core loses only that feature.

| Needs apexcharts | Feature |
|---|---|
| 7.2.0 | The plugin at all (Weave API v2), and the docked readout pane (`api.reserve`). |
| 7.3.0 | Selecting by pointing at or clicking a chart (`api.pointer`), so making a selection across coordinated charts and `shareSelection()` writing a clicked one to the URL. On 7.2.x related charts still group, the `selection` button appears and a shared link still restores and marks, but hover and click select nothing. |
| 7.4.0 | The Forecast series drawn dashed (the core reports `stroke.dashArray` to plugins). On 7.2.x and 7.3.x it is solid, told apart by its name and a muted colour. |
| 7.5.0 | A chart's `title.text` naming it in readouts. Derived series stop writing your `dataLabels.enabledOnSeries` / `stroke.dashArray` (claimed instead). Below 7.5.0 they are written, then restored once no derived series remain: `dataLabels.enabledOnSeries` on every supported version when data labels are on, and `stroke.dashArray` on 7.4.x only, when Forecast (the one dashed derived series) is turned on. The `register` tool. |
| 7.5.1 | `register` drops another plugin's overlay once that plugin clears it (on 7.5.0 a cleared overlay can stay listed). |
| 8.1.0 + `import 'apexcharts/features/highlight-filter'` | `cumulative` drawn inside each bar instead of added as a series. |

---

## Licensing

- **One family key.** apex-analyst reads the key registered with `ApexCharts.setLicense(key)`. It has no key of its own, and it does **not** read a per-chart `chart.license` or `window.Apex.license`: register the key with `setLicense`.
- **`summary`, `data` and `trend` come with every plan**, and also show with no key at all.
- **The other sixteen tools, coordinated charts and `shareSelection()` need a `premium`, `embedded` or `oem` plan** (a legacy `enterprise` key counts as `oem`). With a `community` or `pro` key, or no valid key, those tools are absent from the toolbar. A valid key whose plan name is unrecognised is let through with a one-time console warning.
- **One core-licence catch:** with an `embedded` or `oem` key on a page that loads `apexcharts/features/highlight-filter` (`apexcharts/full` includes it), switching Cumulative on draws through the core's highlight filter, which apexcharts licenses only for `premium` (and legacy `enterprise`) keys, so the chart shows the core's trial watermark until Cumulative is switched off.
- With no valid key (or an expired one) the chart shows the `APEXCHARTS` trial watermark, even when only the free tools are in use.
- Distributing it inside a product, or in a hosted product where users build or configure charts, needs an OEM licence. Plans: https://apexcharts.com/pricing/

---

## What it does and does not change on the chart

- **Overlay and Inspect tools write nothing.** Overlays draw on the plugin's own layer inside the chart's SVG, through the chart's scales, so they follow zoom, pan and resize and are included in `dataURI()` and the PNG/SVG exports. They carry no pointer events and are hidden from screen readers.
- **`forecast` adds a series, and so does `cumulative` unless the core draws parts.** On apexcharts 8.1.0 or later with `apexcharts/features/highlight-filter` loaded (`apexcharts/full` includes it), `cumulative` draws each running total inside its bar and adds no series: nothing in the legend, tooltip or export, and no `(cumulative)` series to look up. It falls back to a series on a combo chart, when the chart's series already carry their own highlight parts, or without the feature. Added series are named like `Revenue (cumulative)` / `Revenue (forecast)` and declared as derived, so `resetSeries()` restores the caller's own data and never bakes the added series into it (a tool still on adds its series back after the reset). Switching the tool off removes its series or parts. On the series route a tool declines if a series with its output name already exists.
- **`focus` changes series visibility** through the legend's own mechanism, and draws its dimming on the plugin's layer.
- **The readout pane** docks to the right of the chart when the container is at least 720px wide (the chart gives up a third of the container, 260 to 380px), and sits under the chart otherwise. While docked it sets `position: relative` on a container with no inline `position`, and restores it on teardown.

## Coordinated charts (Premium, apexcharts 7.3.0 or later)

Pointing at or clicking a category on one chart marks it on every related chart. Nothing is filtered or recomputed. Charts relate automatically when they share **at least two category labels covering at least half of the smaller label list**; relations are transitive. A chart whose category labels are all numbers never coordinates: that covers datetime and numeric axes, and also a category axis labelled only with numbers such as years (`'2021'`, `'2022'`). Use non-numeric labels (`'FY2021'`) if those charts should coordinate. A pie can select but is not marked itself. A horizontal bar chart joins the group and can select, but in 0.7.0 the mark drawn on it lands off its bars, so keep charts that should show the mark upright.

```js
import { shareSelection } from 'apex-analyst'
shareSelection()        // keep a clicked selection in the URL hash; shareSelection(false) stops
```

It writes `#apex-analyst=<containerId>,...:<category>` with `replaceState` (no `hashchange`, so hash routers do not navigate) and keeps every other fragment segment. **Give each chart container an `id`**: links name charts by it, and a chart without one gets an id that only lasts the session.

## Theming

The toolbar and pane follow the chart's `theme.mode` when the chart has one. apexcharts' default `theme.mode` is `''`, which draws the chart light without following the OS, while the toolbar then falls back to `prefers-color-scheme`: on a device in dark mode it turns dark over a light chart. **Set `theme: { mode: 'light' }` (or `'dark'`) explicitly, or `theme: { follow: 'os' }`**, to keep them in step. Override colours with CSS custom properties on `.apexcharts-analyst` and `.apexcharts-analyst-panel`: `--apx-analyst-bg`, `--apx-analyst-fg`, `--apx-analyst-muted`, `--apx-analyst-border`, `--apx-analyst-accent`, `--apx-analyst-accent-fg`, `--apx-analyst-hover`, `--apx-analyst-radius`, `--apx-analyst-font`. Each property overrides both modes at once; to theme one mode, scope it to the `data-mode` attribute, which the plugin sets only while the chart reports a light or dark mode (an explicit `theme.mode: 'light'` or `'dark'`, or `theme: { follow: 'os' }`); with the default `theme.mode: ''` there is no attribute and such a rule never matches. For example `.apexcharts-analyst[data-mode='dark'], .apexcharts-analyst-panel[data-mode='dark'] { --apx-analyst-bg: #10151a; }`.

---

## TypeScript

From **0.7.0** the types work as written: `install(ApexCharts)` and `installOnEveryChart(ApexCharts, options)` take the real `apexcharts` import with **no cast**, under `moduleResolution` `bundler`, `node16` or `nodenext`, with `skipLibCheck` on or off (off needs `"dom"` in `lib`, even in a Node script that imports only `summarize`). The `plugins: [{ name: 'analyst', options }]` entry typechecks in `ApexOptions`, but apexcharts types plugin options as `Record<string, any>`, so a typo such as `tool:` compiles: write `options: { tools: ['trend'] } satisfies AnalystOptions` (`import type { AnalystOptions } from 'apex-analyst'`) to have them checked. Under `node16` / `nodenext` the importing file must be an ES module (`"type": "module"`, or an `.mts` file): the package ships ESM-only typings, so a CommonJS-mode `.ts` or `.cts` file fails with TS1479. In a CommonJS project use `bundler` resolution or `await import('apex-analyst')`.

On **0.6.0** the declarations were broken: they needed `skipLibCheck: true`, `moduleResolution: "bundler"`, and `install(ApexCharts as unknown as Parameters<typeof install>[0])`. Upgrade instead of carrying those.

---

## Statistics without a chart

The descriptive statistics and the fit are pure functions, usable in the browser and in Node through ESM `import` (not `require`, see Install):

```js
import { summarize, finite, linearFit } from 'apex-analyst'

summarize([12, null, 19, 7, 15, 11])
// a Summary object: count 5, missing 1, min 7, max 19, range 12, sum 64, mean 12.8,
// median 12, q1 11, q3 15, iqr 4, variance 20.2, stdDev 4.494...
summarize([])          // null, not a row of zeros (also null when every value is a gap)

finite([1, null, NaN, undefined, 3])   // [1, 3]

const fit = linearFit([{ x: 1, y: 2 }, { x: 2, y: 4.1 }, { x: 3, y: 5.9 }])
// a LinearFit: slope 1.95, intercept 0.1, r2 0.998, n 3, and predict(x)
fit.predict(4)          // 7.9
linearFit([{ x: 1, y: 2 }])   // null: fewer than two points (also null when every x is the same)
```

`linearFit` takes `{ x, y }` objects, not `[x, y]` tuples. Other exports (the chart model, capability predicates, tool and Weave host types) are documented in the package README: https://www.npmjs.com/package/apex-analyst

---

## Common mistakes

| Wrong | Right |
|---|---|
| `plugins: [{ name: 'apex-analyst' }]` | `plugins: [{ name: 'analyst' }]` |
| `installOnEveryChart(ApexCharts)` after the charts were created | Call it before the first `new ApexCharts(...)`, or give existing charts `updateOptions({ plugins: [{ name: 'analyst', options: analystOptions }] })` |
| A chart with `plugins: [{ name: 'myPlugin' }]` on a page using `installOnEveryChart(ApexCharts, analystOptions)` | `plugins: [{ name: 'myPlugin' }, { name: 'analyst', options: analystOptions }]`: the chart's entry does not inherit the global options |
| `tools: ['moving-average', 'Trend', 'search']` (dropped silently) | `tools: ['movingAverage', 'trend']` (Search is not a tool id) |
| Expecting `forecast` from `xaxis.type: 'datetime'` with date strings or `xaxis.categories` | Numeric x in the data itself: `{ x: timestamp, y }` or `[timestamp, y]`, with 6 or more points |
| Expecting trend / limits / anomalies on a horizontal bar chart | Use an upright bar/column (a category x axis is fine) or a line chart |
| Expecting `limits` run rules to flag one spike | Use `anomalies` for a single outlier |
| Expecting category boxes in Focus on a category-axis bar chart | They appear on line, area and scatter; a bar chart gets the value range |
| Leaving `theme.mode` unset on a page whose OS may be in dark mode | `theme: { mode: 'light' }` (or `follow: 'os'`), so the toolbar matches the chart |
| Licensing with `chart: { license }` only | `ApexCharts.setLicense(key)` with a premium, embedded or OEM plan |
| `const { install } = require('apex-analyst')` | `import { install } from 'apex-analyst'` (ESM only in 0.7.0) |
| `install(ApexCharts as unknown as ...)` on 0.7.0 | `install(ApexCharts)`: the cast is no longer needed |
| `linearFit([[1, 2], [2, 4]])` | `linearFit([{ x: 1, y: 2 }, { x: 2, y: 4 }])` |
