# Roadmap

PITAX 3.0 is built as **five gated stages**. A stage advances only after its tests and manual acceptance checks are green. Historical gate detail: [Stage History](Stage-History).

## Stage status overview

| Stage | Goal | Status (docs) |
| --- | --- | --- |
| 1 — Read evidence foundation | Validate AB1 evidence model before changing biological decisions | **Closed** in v3.0.0-alpha.4 |
| 2 — Isolate / locus / read architecture | Isolate as primary biological object; explicit assignment | **Closed** in v3.0.0-alpha.6 |
| 3 — Forward / Reverse consensus | Auditable, quality-aware consensus | **Accepted** for continued development (alpha.9); real paired-AB1 truth set deferred |
| 4 — Multi-locus isolate profile | Combine loci at isolate level without flat voting | **Foundation + visual review** implemented; literature-backed marker profiles still open |
| 5 — Production validation / 3.0 stable | Multi-user hardening, schedulers, truth sets | **Open** |

## Alpha 10 / schema 6 (immediate product track)

Delivered direction includes: schema 6, controlled locus vocabulary, multiple Assay profiles in one project, explicit Isolate + Assay/Locus + Direction assignment, multi-locus from the same project, and minimal schema-5 conversion only.

## After Alpha 10

1. Stored reviewed alignment  
2. Gene annotation (initially ITS only: SSU/ITS1/5.8S/ITS2/LSU) with provenance-bearing methods  
3. Literature-backed marker profiles and curated fungal scenarios  
4. Production validation: load, concurrent sessions, global NCBI scheduler, lab truth sets  
5. Share final results via link (read-only snapshot)  

## Debts before stable 3.0

- Real independently sequenced Forward/Reverse pairs  
- Curated truth scenarios for major fungal groups  
- Marker limitations checked against literature, not only heuristics  
- Concurrency and session-isolation tests  
- Shared NCBI request scheduler  
- Project size / load / memory / large-export review  
- Fixed dependency provisioning for deployment  
- End-user documentation (beyond developer docs)  
- Schema freeze and backward-compatibility policy before wide use  

## PITAX 4 preparation (not part of the 3.0 gate)

1. **Alignment and gene annotation** — start with ITS; alignment alone is not biological annotation  
2. **Phylogenetic trees** — from the saved reviewed alignment, with explicit references, settings, and warnings when taxa are too divergent for a defensible shared ITS alignment  

## Current site-decision defaults

As of **3.12.0**, the software default engine is **`sqc050`** (SangerQC 0.5.0) with **`modified_mott`** trim. Legacy v1 and opt-in morph-v2.2 remain available. Morph-v2 scientific sign-off from the 3.11.x line remains pending historically; see `CHANGELOG.md` and [Updates](Updates).

## Sources

- `docs/V3_ROADMAP.md`
- `docs/PITAX_MASTER.md` §§16–18
- `CHANGELOG.md` (3.11.x)
- `README.md` (roadmap)
