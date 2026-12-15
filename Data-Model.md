# Data Model

## Portable project file

A `.sangerproject` is a compressed RDS object of type `SangerSequencePipelineProject`. It includes:

- `format`, `schema_version`, `app_version`  
- Save time and active tab  
- Full session `state`  

The `.sangerproject` is the **portable persistence** mechanism. Do not treat the Shiny host filesystem as permanent lab storage.

## Schema 6 (current)

Among other fields, schema 6 stores:

| Area | Contents |
| --- | --- |
| `results` | Per-read outcomes: sequence, metrics, evidence, curation |
| `settings` | Global Assay/trim settings for the project |
| `assay_profiles` | Explicit assays with controlled locus, primers, length limits; `Name_Source` chooses `locus` or `assay` for generated names |
| `locus_vocabulary` | Project locus list (fixed IDs + editable display names); older schema-6 projects without the field use the built-in list |
| `project_defaults` | Project-wide trim defaults not owned by a specific assay |
| `read_assignments` | Explicit identities and assignments |
| `fasta_header_config` | Optional structured header profiles (`header_schema = 2`) with ordered fields and metadata by stable `Record_Key` |
| `architecture` | Project → Isolate → Locus → Read view |
| `consensus_set` | Analysis records and review history |
| `blast_jobs` / `blast_raw` / `blast_hits` | BLAST layer |
| `taxonomy_*` | Taxonomy summaries, hits, counts |
| `multilocus_profile` | Isolate-level multi-locus profile |

## Target object model (multi-assay project)

| Level | Holds |
| --- | --- |
| Project | Simple/Paired mode, shared trim defaults, assay list |
| Locus | Canonical ID (e.g. `ITS`, `TEF1`) + display name |
| Assay | Locus, primer names/sequences, expected product, required trim overrides |
| Read | Source ID, Isolate, Assay/Locus, Direction, Primer, Final Name |
| Analysis record | `Isolate + Locus` with single-read representative or consensus |

Locus is chosen from a **controlled vocabulary**, not free text. From 3.5.0+, operators can add a locus via Assay setup; there is no silent `Other` → `ITS` defaulting for new work. Canonical IDs stay fixed after creation; display-name edits do not change biological identity.

Separate **Locus** from **Assay**: two primer pairs can amplify different regions of the same TEF1. They share a locus for the isolate profile but are not necessarily the same alignment unit.

## Backward compatibility policy (Alpha)

- Schema 6 is the required structure  
- Minimal direct conversion from schema 5 (legacy settings → one assay; reads linked to it)  
- No investment in full migration chains for schemas 1–4  
- Older projects get a clear message instead of speculative conversion  

## Sources

- `docs/PITAX_MASTER.md` §§8–9
- `README.md`
