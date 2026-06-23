# The details panel (the whole explorer)

There is no separate page any more: the entire explorer renders through a single
Mithril surface, the **details panel**
(`process_state_details_panel.ts`), which opens when you select a snapshot slice
on the timeline. It is a pure view over the shared
[`ProcessStateController`](02-controller.md). This page walks the panel, the
responsive split it uses to lay the graph against the detail tables, the snapshot
navigation, and the diff-column renderer.

## The panel surface

`ProcessStateDetailsPanel` implements `TrackEventDetailsPanel`. Its `load(sel)`
just points the controller at the clicked slice — `await
this.c.ensureLoaded(sel.eventId)` — relying on the fact that the
[slice id equals the snapshot id](01-architecture.md). `render()` returns a
`DetailsShell` titled "Process state", with a `description` of
`#i/n · <reason> · <k> procs` and the snapshot-nav + diff controls in the shell's
`buttons` slot. Everything is in this one shell; there is no "Open full
explorer" button, no `#!/process_state` route, and no "Back to timeline" button
— those were all removed when the explorer became panel-only.

## The responsive SplitPanel

Inside the shell, the graph and the detail tables are laid out by the real
`SplitPanel` widget (`ui/src/widgets/split_panel`) with its built-in
`ResizeHandle` — the same widget used elsewhere in the UI, so the plugin no
longer hand-rolls a draggable divider. The panel chooses the split **direction
responsively** from the drawer's height:

```ts
private measure(dom: HTMLElement) {
  const v = dom.clientHeight > window.innerHeight * VERTICAL_THRESHOLD;
  if (v !== this.vertical) {
    this.vertical = v;
    m.redraw();
  }
}
```

`VERTICAL_THRESHOLD = 0.5`. When the drawer is **short** (under half the
viewport height) the split is `horizontal` — graph beside the detail pane. When
the drawer is dragged **tall** (over half the viewport) the split flips to
`vertical` — graph stacked above the detail pane, like `HeapDumpExplorer`. The
measure runs on the split wrapper's `oncreate`/`onupdate`; because the box keeps
the same height across the flip, the choice is stable and doesn't oscillate. The
`SplitPanel` is given `initialSplit: {percent: 55}` and `minSize: 120`; its
`firstPanel` is the [`ProcessGraph`](04-process-graph-adapter.md), its
`secondPanel` is the tabbed detail region.

```mermaid
flowchart TD
  shell["DetailsShell (title + nav/diff buttons)"]
  shell --> wrap[".pf-ps-splitwrap (measures height)"]
  wrap --> split["SplitPanel (horizontal | vertical) + ResizeHandle"]
  split --> graph["firstPanel: ProcessGraph"]
  split --> bottom["secondPanel: tabs (Current / Process list)"]
```

## Snapshot navigation and diff controls

`renderControls(i, n)` builds the shell-header buttons, left to right:

- a **prev** chevron (`chevron_left`, disabled at the first snapshot);
- a **next** chevron (`chevron_right`, disabled at the last);
- a **Diff** toggle button (`active: c.diffOn`), shown only when `n >= 2`;
- when diffing, a **baseline `Select`** with a `vs previous (auto)` option
  (`value: 'prev'`, selected when `baselineFollowsPrev`) followed by one pinned
  option per other snapshot (`vs #k`); `onchange` routes to
  `c.followPrevBaseline()` or `c.setBaseline(Number(v))`.

The **snapshot scrubber was removed** — it was redundant once the explorer lived
entirely in the panel. Navigation is now purely the prev/next chevrons. Each
chevron calls `c.goToSnapshot(s.id)`, which does **two** things: it moves the
controller to that snapshot *and* re-selects the matching timeline slice (via
`selection.selectTrackEvent`), so the timeline highlight stays in lockstep with
the panel. The reverse direction works too: clicking a different snapshot slice
on the timeline re-opens the panel on that snapshot through `load(sel)`. The two
stay in sync because both read `c.snapshotId` off the shared controller.

## Tabs and the detail region

The `secondPanel` has two tabs, **Current** and **Process list**, wired through
`c.setTab`. The **Process list** tab renders a `DataGrid` over `c.procDs` with a
default column set, `DEFAULT_PROC_COLS` (`pid`, `name`, `uid`, `oom_score`,
`proc_state`, `capabilities`, `persistent`, `adj_source_pid`) filtered to columns
that exist; visible columns are persisted in `this.procColumns` across redraws.
In diff mode it installs `deltaRenderer`s on the diffed columns (`oom_score`,
`proc_state`, `capabilities`; see below). The **Current** tab renders the
selected process's full card stack (state card, hosted services, hosted providers
when present, outgoing / incoming / self bindings) or, for a selected edge, the
binding-detail cards — all via the shared `gridCard` helper from
[grid_helpers.ts](06-datagrid-enums-views.md). With nothing selected it shows a
hint pointing you at a node, an edge, or a Process-list row.

## Diff column rendering: `deltaRenderer`

In diff mode the controller rewrites a changed cell's value in place to an
`"old → new"` string (see [diff mode](07-diff-mode.md)). The panel paints those
cells with a tiny local `deltaRenderer`:

```ts
function deltaRenderer(value: unknown): m.Children {
  if (typeof value === 'string' && value.includes(' → ')) {
    return m('span.pf-ps-diff-changed', value);
  }
  return value === null || value === undefined ? '' : String(value);
}
```

When the cell value is a string containing `" → "` (the controller's encoded
`old → new`) it renders it in an amber `span.pf-ps-diff-changed`; otherwise it
stringifies the value as-is. The cleverness is that the diff is carried *in the
cell value itself*, so it survives the DataGrid's column projection without a
parallel diff map. Because the values already arrive as display strings from the
importer, `deltaRenderer` needs no enum conversion — it never inspects sibling
columns or maps integers. It is installed only on the three `DIFF_COLS`
(`oom_score` / `proc_state` / `capabilities`) and only while `c.diffOn` is true.
