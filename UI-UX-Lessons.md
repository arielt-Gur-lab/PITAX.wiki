# UI/UX Lessons

Closed traps that must stay closed when changing UI.

## DataTables

Horizontal scroll builds a separate header copy from the body. Past misalignment came from:

- CSS forcing `width:100% !important`  
- Inconsistent `table-layout` between header and body  
- Tables built in a hidden tab before a measurable width  

Rules:

- Do not restore a global forced width rule  
- Every table with `scrollX = TRUE` needs `autoWidth = TRUE`  
- After tab open, render, draw, or resize: `columns.adjust()`  
- Sync `scrollLeft` of header and body  
- New scrollable tables must join the DataTables contract tests  

## Chromatograms and plots

Static image regeneration on every zoom felt laggy. Plotly is preferred for interactive display; set trace type and mode explicitly to avoid empty-state warnings.

“Visible bases” must change the actual view range. Horizontal scroll/zoom must keep bases readable and avoid input–slider feedback loops.

## Visual summary vs table

For BLAST, Taxonomy, and Multi-locus:

- Show conclusion and recommended action visually first  
- Keep full evidence tables underneath  
- Multiple isolates via an explicit selector  
- Filter by the `Isolate` field—not by parsing names  

## Small startup warnings

- Do not use unrecognized Font Awesome names such as `file-code-o`  
- Empty Plotly states must be valid components  
- One-shot Shiny callbacks must not read `rv` / `input` outside a reactive consumer—pass arguments or use `isolate()` appropriately  

## Canonical logo

- `www/logo.png` is the only brand asset  
- Do not restore an old logo during refactor, recovery, or packaging  
- Replace only on explicit product instruction; structure tests guard the approved file  

## Sources

- `docs/PITAX_MASTER.md` §11
