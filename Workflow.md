# Workflow

## Current stage flow

The UI stages form one gated pipeline. Rename before QC is intentional: identity is set before results so names, plots, FASTA, and exports stay consistent from the start.

| Stage | UI name | Main input | Main output | Gate / note |
| --- | --- | --- | --- | --- |
| 1 | Upload | AB1 files / project mode | Source read list | Valid files required |
| 2 | Assay settings | Locus, primers, product, trim settings | `settings` and assignment draft | Multi-assay profiles in schema 6 |
| 3 | Rename & Assign | Source IDs + operator fields | Isolate / Locus / Direction / Final Name | Full unique identity before trim |
| 4 | QC Overview | AB1, settings, assignments | Trimmed sequences, metrics, Automatic Resolution Audit | Explicit `Start trimming`; default engine **`sqc050`** (v1 and morph-v2 still selectable) |
| 4b | Quick Review | `PENDING` from site triage | Manual decisions + regional clusters | No silent rewrite of old projects; no bulk-confirm of originals |
| 5 | Analysis Sequence | QC results | Independent sequence or consensus | Simple bypasses pair review; Paired requires gate |
| 6 | Export | Active sequences | FASTA, CSV, Excel, ZIP checkpoints | Only current products |
| 7 | NCBI BLAST | Active analysis sequence | RID, hits, raw result | Bound to current revision |
| 8 | Taxonomic summary | Normalized hits | Evidence summary and ID recommendation | Complete, current BLAST |
| 9 | Multi-locus | Completed locus evidence | Isolate multi-locus profile | Same-project multi-assay and/or imported projects |

## Stage 3 retained behavior (summary)

- Simple projects orient each read and can bypass the Consensus screen  
- Paired projects build an auditable Forward/Reverse consensus  
- Weak overlaps are blocked rather than concatenated  
- Unresolved mismatches keep IUPAC ambiguity until reviewed  
- Manual consensus decisions, Undo/Redo, and BLAST stay revision-bound  

## Stage 4 operator path (summary)

1. Process and save each Gene/Locus (or use multi-assay in one project)  
2. Open **9 · Multi-locus**  
3. Include the current session and/or add completed `.sangerproject` files  
4. Build the profile; join only by the explicit **Isolate** field  
5. Compare locus cards, combined status, and Identity/query-coverage plot  
6. Review retained profile and per-locus audit tables  
7. Export CSV, FASTA, or Checkpoint F ZIP  

## Controlled Stage 3 fixtures

- `tests/fixtures/Stage3_synthetic_pair` — clean trace-aware mirror pair  
- `tests/fixtures/Stage3_conflict_pair` — one C/A conflict at Forward-oriented position 400 (IUPAC `M`)  

These prove algorithmic consistency; a real independently sequenced F/R pair remains deferred biological validation before stable.

See also: [Dependencies and Invalidation](Dependencies-and-Invalidation), [Data Model](Data-Model), [Export, Save, and Share](Export-Save-Share).

## Sources

- `docs/PITAX_MASTER.md` §6
- `README.md`
