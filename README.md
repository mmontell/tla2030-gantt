# TLA2030 Gantt

A Gantt chart editor in a single page, with no build step and no dependencies. It opens with the 22 deliverables from the TLA2030 roadmap already loaded.

**Run it:** open `index.html` in a browser, or serve the repo with GitHub Pages.

## What it does

- **Edit on the chart**
  - Drag a bar to move it, or drag its ends to resize it.
  - Click a label or a bar to edit its name, workstream, dates, progress, dependencies and notes.
- **Workstreams**
  - Workstreams are collapsible groups with a colour and a coordinating group.
  - Each group header shows a summary bar.
- **Dependencies, milestones and markers**
  - Dependency arrows are finish → start.
  - Milestones are drawn as diamonds.
  - Markers are vertical lines. LS3 start (July 2026) and HL-LHC startup (June 2030) are included.
  - A today line shows the current date.
- **Tentative dates**
  - Bars with tentative dates are dashed. All default dates are placeholders, because the roadmap gives none.
  - Moving a bar marks its dates as planned.
- **Views**
  - Zoom: week, month, quarter, year, or fit to the window.
  - You can also set the time range by hand.
- **Undo and saving**
  - Undo and redo; your edits are saved in the browser automatically.
- **Export**
  - PNG at 1×, 2× or 3×, SVG (editable vectors in PowerPoint and Keynote), or PDF through the print dialog.
  - Size presets: 1920×1080, 1600×900, 1280×720, 4:3, A4, or a custom size.
  - **Slide mode** draws one band per workstream, with each deliverable as a thin line and no task text, for talks.
- **Data**
  - Save and open the chart as JSON.
  - Export and import CSV, with columns `id, workstream, name, start, end, progress, type, tentative, deps, notes`.
  - A share link carries the whole chart in the URL, compressed; nothing is stored on a server.

## Shortcuts

| Key | Action |
| --- | --- |
| Ctrl/⌘+Z | Undo |
| Ctrl/⌘+Shift+Z | Redo |
| Delete | Remove the selected task |
| N | New task |
| Esc | Clear the selection |
