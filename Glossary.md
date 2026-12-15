# Glossary

Short definitions used across PITAX. Expand an acronym here (or on first use); prefer correct scientific terms over code jargon in the UI.

| Term | Meaning |
| --- | --- |
| **AB1** | Applied Biosystems Sequencing Trace File — raw Sanger output with base calls, qualities, and chromatogram signals. |
| **QC** | Quality Control — read/signal quality, trimming, and suspicious-base review. |
| **BLAST** | Basic Local Alignment Search Tool — NCBI sequence comparison against sequence databases. |
| **NCBI** | National Center for Biotechnology Information — provider of sequence databases, BLAST, and taxonomy used by PITAX today. |
| **RID** | Request Identifier — ID of a BLAST job submitted to NCBI. |
| **HSP** | High-scoring Segment Pair — a local alignment segment inside a BLAST hit. Multiple HSPs for the same accession are not multiple organisms. |
| **IUPAC** | International Union of Pure and Applied Chemistry ambiguity codes for DNA (e.g. `M` for `A/C`). |
| **Locus** | A biological genetic region (e.g. `ITS`, `LSU`, `TEF1`, `RPB2`, `TUB2`). |
| **Assay** | A specific amplification/sequencing profile within a locus (primers, expected product). One locus may have more than one assay. |
| **Isolate** | The primary biological unit being identified. Multiple reads and loci can belong to the same isolate. |
| **Forward / Reverse** | Sanger read directions. Reverse is reverse-complemented before consensus. |
| **Snapshot** | A fixed picture of a result at a given time and application/project version. |
| **Source_ID** | Immutable upload/barcode identity derived from the filename; not biological identity. |
| **Final_Name** | Display/output name generated from explicit fields (approx. `<Isolate>_<Locus>_<F/R>`). Fields remain source of truth—never parse Final_Name back. |
| **Revision** | Monotonic version of an analysis/consensus sequence; BLAST and taxonomy bind to the revision they were computed on. |

## Sources

- `docs/PITAX_MASTER.md` §2, §5.2
