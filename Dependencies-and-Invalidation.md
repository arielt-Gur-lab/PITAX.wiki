# Dependencies and Invalidation

Screens are not independent. Each layer depends on the previous one:

```text
AB1
  → Assay settings
  → Explicit read assignment
  → Trimmed / QC read
  → Analysis sequence or consensus revision
  → BLAST job and accession evidence
  → Taxonomic interpretation
  → Multi-locus isolate profile
```

## Central rule

An **upstream change must invalidate or mark stale** every downstream product that no longer matches.

Examples:

| Change | Effect |
| --- | --- |
| Isolate / Locus / Direction after processing | May change naming, grouping, and consensus |
| Base edit or trim boundary | Raises revision; invalidates old BLAST/taxonomy |
| Rebuild analysis sequences | Must re-check every RID for match |
| Change in a source project | Requires rebuild of the multi-locus profile |

Do **not** leave an old result attached to a new sequence just to avoid resubmitting BLAST.

When the current session is included in Stage 4, PITAX compares sequence, consensus revision, taxonomy status, recommendation, and RID against the stored profile. Any mismatch marks the profile stale and blocks Stage 4 downloads until rebuild. Imported projects are immutable snapshots; re-import after changing an external locus project.

See also: [Workflow](Workflow), [Scientific Principles](Scientific-Principles), [Export, Save, and Share](Export-Save-Share).

## Sources

- `docs/PITAX_MASTER.md` §7
- `docs/stages/V3_STAGE4.md` (staleness)
