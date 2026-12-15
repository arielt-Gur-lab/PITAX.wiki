# Stage History

Condensed historical gate summaries. Full narrative lives under [`docs/stages/`](https://github.com/arielt-Gur-lab/PITAX/tree/main/docs/stages). These pages may describe earlier app states; current behavior is defined by code/tests and the master guide.

---

## Stage 1 — Read evidence foundation

**Gate closed:** `3.0.0-alpha.4`

Purpose: validate the AB1 evidence model before changing trim or building consensus. v2.14.2 processing path remained authoritative for biological decisions.

What the corrected audit captures (when available): ABIF basecaller quality (`PCON.2` / `PCON.1`), raw primary call positions (`PLOC.2 + 1`), established PITAX primary positions, canonical A/C/G/T `traceMatrix` evidence, inferred vs canonical channel map, per-base called/alternative ratios, and auto-trim quality summaries.

alpha.4 also moved **Rename before QC**, carried resolved names into QC display, and simplified the chromatogram navigator—without changing trimming, curation, BLAST, or taxonomy decision rules.

---

## Stage 2 — Isolate / locus / read architecture

**Gate closed:** `3.0.0-alpha.6`

Purpose: make the sequencer filename/barcode an immutable technical identifier and make biological identity an **explicit operator assignment**.

Visible contract:

**Upload & assign → Assay → Rename review → Trim & QC → Export**

| Field | Meaning |
| --- | --- |
| Isolate | Laboratory isolate/sample code |
| Gene / locus | Sequenced marker |
| Direction | Forward or Reverse |

Generated name: `<Isolate>_<Locus>_<F/R>` (output label only). Project → Isolate → Locus → Read architecture is additive; it does not merge F/R reads or reinterpret Stage 1 evidence. Schema migration from v2 projects was part of the gate.

---

## Stage 3 — Forward / Reverse consensus

**Accepted for continued development:** retained through `3.0.0-alpha.9.1`

Purpose: one downstream sequence per Isolate–Locus without destroying source reads. Consensus is an evidence object, not a text merge.

Contract highlights:

- Reverse reverse-complemented only in derived alignment view  
- Pairing only from explicit Isolate, Locus, Direction  
- Single reads valid as single-read representatives  
- Minimum overlap / identity gates; weak overlaps block downstream  
- Quality-asymmetric mismatch may auto-resolve; otherwise IUPAC + review  
- Per-column provenance, revisions, Undo/Redo, staleness, downstream gating  

Default review thresholds in alpha.8 (application settings, not universal biological constants): min overlap 40 bp, min overlap identity 85%, strong basecaller quality 20, min quality advantage 10.

A real independently sequenced paired-AB1 truth set remains deferred biological validation, not a Stage 4 blocker.

---

## Stage 4 — Multi-locus isolate profile

**Foundation + visual review:** documented at `3.3.0` (and later Alpha increments)

Purpose: combine locus evidence at isolate level without concatenating genes or treating loci as votes.

Input contract: `.sangerproject` schema 4+; analysis sequences current; Isolate from explicit field only; unique Isolate/Locus across sources; ≥2 loci for a multi-locus profile.

### Profile states

| State | Meaning |
| --- | --- |
| `CONCORDANT_SPECIES` | Same species-level call supported by ≥2 loci |
| `CONCORDANT_GENUS` | Same genus on ≥2 loci; species unresolved or locus-dependent |
| `SPECIES_CONFLICT` | Species calls differ; conflict retained |
| `GENUS_CONFLICT` | Genera differ; no combined ID |
| `PARTIAL_EVIDENCE` | Required locus taxonomy missing/insufficient |
| `NO_TAXONOMY` | Sequences exist but no completed taxonomy |
| `SINGLE_LOCUS` | Only one locus—not yet multi-locus |

A 2:1 split across genera remains `GENUS_CONFLICT`. Literature-backed marker recommendations and curated fungal scenario gates remain open.

---

## Sources

- `docs/stages/V3_STAGE1.md`
- `docs/stages/V3_STAGE2.md`
- `docs/stages/V3_STAGE3.md`
- `docs/stages/V3_STAGE4.md`
- `docs/V3_ROADMAP.md`
