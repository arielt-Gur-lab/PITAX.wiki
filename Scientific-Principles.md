# Scientific Principles

Non-negotiable contracts. Changing any of these requires explicit scientific justification, fixtures/tests, and changelog documentation.

## Raw evidence before interpretation

AB1 processing is based on:

- `primarySeq` for base calls  
- `traceMatrix` for A/C/G/T signals  
- `peakPosMatrix[,1]` and matching ABIF fields for audit  

Do **not** return to `PHD.1` as the evidence model foundation.

Chromatogram channel mapping is not assumed. PITAX evaluates A/C/G/T permutations and ranks them by match to the called base. Changing this mechanism requires real AB1 checks and regression tests.

## Filename is not biological identity

Keep separately:

| Field | Role |
| --- | --- |
| `Source_ID` | Upload barcode from filename; immutable |
| `Isolate` | Operator-assigned isolate code |
| `Locus` | Explicitly assigned locus |
| `Direction` | Forward or Reverse |
| `Final_Name` | Generated label ≈ `<Isolate>_<Locus>_<F/R>` |

Never parse `Final_Name` to recover identity. Explicit fields are the source of truth.

## Trimming and QC

Window size, peak ratios, and consecutive bad windows are usually **project-level algorithmic defaults**. Minimum/maximum length, primers, and expected product may vary by **Assay**.

Do not assume every trim parameter belongs to a gene, and do not blindly duplicate all settings per locus. Shared defaults plus point overrides only.

### Guided Review — Peak Position Offset

Peak Position Offset, Signal Strength, and Peak Morphology are **supporting evidence in Guided Review only**.

- Do not auto-prefer the strongest channel when its apex is displaced from the base position  
- Do not auto-correct bases from these metrics without separate scientific validation  
- Original AB1 coordinates, qualities, and automatic calls are not mutated  

**Defaults (v3.12.0):** software default site-decision engine is **`sqc050`** (SangerQC 0.5.0 independent-apex triage) with default trim **`modified_mott`**. Legacy **v1** intensity triage and opt-in **v2** morph-v2.2 remain selectable. Morph-v2 scientific sign-off remains pending per earlier `CHANGELOG.md` notes; see [Updates](Updates) for the Assay Advanced settings screenshot.

## Forward / Reverse consensus

- Reverse is reverse-complemented before alignment, including IUPAC pair swaps (`W↔W`, `R↔Y`, `M↔K`, …)  
- Consensus comes from **overlap alignment**, not arbitrary end concatenation  
- Weak / unreliable overlap is **blocked**; no concatenation “to finish” a sequence  
- Automatic resolution only when evidence is asymmetric enough  
- Strong contradiction stays conflict or IUPAC until review  
- Manual decisions are audited and support Undo/Redo  
- Each consensus has a rising **revision**; BLAST/taxonomy bind to that revision  
- Valid IUPAC codes are preserved in editing, save/load, consensus, BLAST prep, and FASTA export—do not strip them in analysis `sanitize_dna` (primer matching stays a separate ACGTN path)

## BLAST and taxonomy

- A taxonomic evidence row should represent a biological **accession**, not every HSP separately  
- Query coverage uses the **union** of covered segments (no double-counting)  
- Prefer authoritative NCBI record metadata over guessing organism from accession or short titles  
- Identity, query coverage, bit score, and E-value are **evidence**, not a standalone ID rule  
- Near-best windows in code are **PITAX heuristics**, not published species cutoffs  
- Temporary taxonomy-service failure must not erase an organism label already obtained from BLAST  
- Changing the active sequence/consensus makes old BLAST **stale** and removes mismatched taxonomic interpretation  

## Multi-locus

- Evidence unit is `Isolate + Locus` (via Assay assignment in schema 6 / Alpha 10)  
- Each locus keeps its own sequence, revision, RID, ID, reference quality, and limits  
- **No flat majority vote** across loci  
- Genus- or species-level conflict is retained; a 2:1 majority does not erase conflict  
- Missing BLAST/taxonomy on one locus is **partial evidence**, not negative evidence  
- An isolate visual profile shows **only that isolate’s loci**—never mix isolates  

## Sources

- `docs/PITAX_MASTER.md` §5
- `CHANGELOG.md` (v3.11.1–3.11.2 engine / sign-off notes)
- `README.md` (scientific contract)
