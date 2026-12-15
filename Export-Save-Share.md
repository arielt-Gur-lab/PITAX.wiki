# Export, Save, and Share

## Snapshot principle

Every export should be traceable to app version, settings, names, and the sequences used. Packages are checkpoints, not mere convenience files.

From 3.4.0 onward, result export uses a **shared engine**:

- Explicit component **catalog** (`R/export/catalog.R`) — not automatic table scanning  
- Frozen **snapshot** when the dialog opens  
- File **plan** before write, with per-component status  
- ZIP write with selected Excel/FASTA/PNG plus mandatory **`RUN_INFO.txt`**  
- **Save project** (`.sangerproject`) and blank assignment-key template stay **outside** this result-export path  

Covered layers include assignment/architecture, QC evidence, consensus/analysis, BLAST, taxonomy, multi-locus, and comprehensive packages.

## Custom FASTA headers (Export)

Intended path: **Choose fields → Drag and reorder → Save profile → Populate isolate metadata → Preview → Export compatible FASTA.**

Highlights:

- Field library groups (first-class / Notes-folded / Custom)  
- Profiles round-trip in `.sangerproject`; browser storage holds layouts only—never per-record biological values  
- Empty optional tags are omitted; required missing values and duplicate primary IDs block export  
- Headers never change sequences, QC, assignments, or original identifiers  

## Upstream change → export safety

When base, trim, assignment, or consensus changes:

- Raise the appropriate revision  
- Record audit  
- Invalidate or filter stale BLAST/taxonomy  
- Block exports that would mix inconsistent versions  

## Share Project

Share creates an **immutable server snapshot** with a `?share=TOKEN` link (expiry windows such as 1/3/7 days). There is **no live session sharing** and **no collaborative editing**. Exact hosting details follow deployment capabilities.

## Sources

- `docs/PITAX_MASTER.md` §12 (and export notes in §§8–9)
- `README.md` (Custom FASTA Header Builder; Stage 4 export)
