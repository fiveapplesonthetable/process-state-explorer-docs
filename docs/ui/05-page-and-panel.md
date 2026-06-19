# Page and panel

The explorer renders through two Mithril surfaces, both pure views over the
shared [`ProcessStateController`](02-controller.md): a light **details panel**
(`process_state_details_panel.ts`) that opens when you select a snapshot slice on
the timeline, and the **full page** (`page.ts`) at `#!/process_state`. This page
walks both, then explains the one piece of non-trivial UI machinery they share —
the redraw-suppressed, direct-DOM draggable splitter — and the page's snapshot
scrubber and diff-column renderers.

## The details panel (light surface)

`ProcessStateDetailsPanel` implements `TrackEventDetailsPanel`. Its `load(sel)`
just points the controller at the clicked slice — `await
this.c.ensureLoaded(sel.eventId)` — relying on the fact that the
[slice id equals the snapshot id](01-architecture.md). `render()` returns a
`DetailsShell` titled "Process state snapshot", with a description of the process
count and one primary button, **"Open full explorer ↗"**, which deep-links to
`#!/process_state/<id>` (the `<id>` becomes the page's `subpage`, so the full
page opens on the same snapshot).

Inside the shell is a horizontal split (`.pf-ps-panelsplit`): a
[`ProcessGraph`](04-process-graph-adapter.md) on the left, a vertical resize
handle, and a properties pane on the right. The panel is deliberately
minimal — `renderDetail()` shows only the selected process's **state card** (or,
for a selected edge, the binding-detail cards), with a hint pointing to the full
explorer for the process list and full binding tables. It never renders the
hosted/incoming/outgoing tables; that depth lives on the page. Crucially the
panel passes `processes: c.processes` to the graph (not `graphProcesses`) and no
diff props — the timeline peek is always non-diffed.

## The full page

`ProcessStatePage` is a `ClassComponent`. In `oninit` it parses `subpage` (a
leading-slash-stripped number) into a snapshot id and calls `ensureLoaded(id)`.
Its `view()` is a vertical stack: a page bar, the graph wrapper, a resize
handle, and a bottom region with tabs.

### The page bar

`renderBar()` (`page.ts:179`) lays out, left to right:

- the title "Process state";
- a **prev** chevron (`chevron_left`, disabled at the first snapshot);
- the snapshot **scrubber** (`renderSeek()`, below);
- a **next** chevron (`chevron_right`, disabled at the last);
- a **fixed-width position text** `#i/n · <reason> · <k> procs` — its width is
  pinned in CSS so that as the snapshot/reason/process-count text changes it
  never reflows the scrubber to its left;
- a **Diff** toggle button (`active: c.diffOn`), shown only when `n >= 2`;
- when diffing, a **baseline `Select`** with a `vs previous (auto)` option
  (`value: 'prev'`, selected when `baselineFollowsPrev`) followed by one pinned
  option per other snapshot (`vs #k · <reason>`); `onchange` routes to
  `c.followPrevBaseline()` or `c.setBaseline(Number(v))`;
- a **Timeline** button on the right (`arrow_back`) calling `c.backToTimeline()`.

### The scrubber

`renderSeek()` (`page.ts:260`) draws a horizontal line with a tick per snapshot
positioned by time (`pct(ts) = (ts - t0) / span * 100`) and a head at the
current snapshot; the current tick gets `--on`. It returns a plain
`span.pf-ps-grow` when there are fewer than two snapshots (nothing to scrub).

Two behaviors are deliberate:

- **Click-to-scrub only, no hover-scrub.** `onpointerdown` sets `this.seeking`,
  captures the pointer, and seeks. `onpointermove` seeks *only* while held —
  it guards on both `this.seeking` and `e.buttons === 0`, resetting `seeking`
  if the button isn't down. So merely hovering across the bar never moves the
  head; you must press (and may drag).
- **Nearest snapshot by time.** `onSeek` converts the pointer x within the
  bar's `getBoundingClientRect()` into a fraction, maps it to a target `ts`
  between the first and last snapshot, then linearly scans for the snapshot with
  the smallest `|ts - target|` and calls `setSnapshot` on it (only if it
  changed). Because snapshots are spaced by time, dragging snaps to the closest
  capture rather than interpolating.

Because the scrubber reads `c.snapshotId` straight off the shared controller, it
stays in sync with the timeline panel and the chevrons automatically.

### Tabs and the bottom region

Below the resize handle, `.pf-ps-bottom` has two tabs, **Current** and
**Process list**, wired through `setTab`. The process-list tab renders a
`DataGrid` over `c.procDs` with a default column set
(`DEFAULT_PROC_COLS` filtered to columns that exist); visible columns are
persisted in `this.procColumns` across redraws. In diff mode it installs
`deltaRenderer`s on the diffed columns (below). The Current tab renders the
selected process's full card stack (state, hosted services/providers, outgoing /
incoming / self bindings) or, for a selected edge, the binding-detail cards —
the same `gridCard` helper the panel uses, just more of them.

### Diff column rendering: `baseRender` and `deltaRenderer`

In a normal grid, a cell value is rendered by `baseRender(col, value)`
(`page.ts:52`): if the column has an entry in `ENUM_RENDERERS` (e.g.
`cur_proc_state`), it renders the enum *name*; otherwise it stringifies the
value. Diff mode wraps this. `deltaRenderer(col)` (`page.ts:61`) returns a
renderer that, when the cell value is a string containing `" → "` (the
controller's encoded `old → new`), renders it in an amber `span.pf-ps-diff-
changed`; otherwise it falls through to `baseRender`. The cleverness is that the
diff is carried *in the cell value itself*, so it survives the DataGrid's column
projection without a parallel diff map — see [diff mode](07-diff-mode.md).

## The seamless splitter (shared technique)

Both surfaces let you drag the graph/details divider. The panel's is horizontal
(`.pf-ps-vresize`, `graphFrac` default `0.62`); the page's is vertical
(`.pf-ps-resize`, `graphFrac` default `0.55`). The implementation is identical
in spirit and is the most subtle UI code in the plugin:

```ts
onpointermove: (e: MithrilEvent<PointerEvent>) => {
  if (!this.resizing || this.pageH <= 0) return;
  // Resize by writing the flex-basis straight to the DOM and telling
  // Mithril not to redraw: the SVG keeps its DOM and just rescales
  // (like the timeline canvas) instead of being torn down each frame.
  e.redraw = false;
  const f = Math.max(0.25, Math.min(0.8,
    this.rsFrac + (e.clientY - this.rsY) / this.pageH));
  this.graphFrac = f;
  if (this.graphWrapEl !== undefined) {
    this.graphWrapEl.style.flex = `0 0 ${(f * 100).toFixed(1)}%`;
  }
},
```

The mechanics: on `pointerdown` it records the start coordinate, the start
fraction, and `setPointerCapture` (so the drag keeps tracking even if the
pointer leaves the 1px handle). On every `pointermove` it computes the new
fraction, clamps it to `[0.25, 0.8]`, **writes the new `flex` basis directly to
the captured graph element** (`this.graphWrapEl.style.flex = ...`), and sets
`e.redraw = false`.

### Why direct DOM + no redraw beats a Mithril redraw

`e.redraw = false` (the `MithrilEvent` escape hatch) tells Mithril *not* to run
its auto-redraw after this DOM event. If we instead let Mithril redraw, the
graph wrapper's `view()` would re-run and the `ProcessGraph` would re-evaluate —
and an SVG graph isn't free to rebuild: it re-fits its layout to the new size on
every frame, which both costs work and can make the layout twitch mid-drag.
Writing the flex-basis straight to the existing element instead lets the browser
*rescale the already-rendered SVG* via plain CSS layout, with no virtual-DOM diff
and no relayout of the graph. The result is a seamless resize — the same approach
the main Perfetto timeline canvas uses, and the reason both the comment and the
code call it out. `oncreate`/`onupdate` on the split container cache its current
pixel size (`splitW` / `pageH`) so the fraction math stays correct as the window
resizes. The clamped fraction is kept in `graphFrac`, so the next real Mithril
redraw (e.g. a selection change) restores the same split from the stored
fraction.
