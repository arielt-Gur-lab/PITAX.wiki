# Testing and Release

## Acceptance gate

On Windows with R installed, `run_tests.bat` is the acceptance gate. A preflight `parse()` of app, test, and script R files runs before numbered groups; syntax failure stops the run before Test 1.

Documented group themes (suite size has grown beyond the early 15-group list; treat the runner as authoritative):

1. Taxonomy logic  
2. QC ambiguous-peak flags  
3. Manual curation and Undo/Redo  
4. AB1 evidence  
5. Workflow order and naming  
6. Stage 2 architecture/migration  
7. Stage 2 Shiny contract  
8. Stage 3 consensus algorithm  
9. Controlled AB1 pair fixtures  
10. Stage 3 app startup/integration  
11. Stage 4 multi-locus logic  
12. Stage 4 Shiny contract  
13. DataTables alignment contract  
14. Project structure and module-order contract  
15. Alpha 10 assay/schema-6 contract  
16+. Reflection follow-up, shared export engine, and later groups as added in the runner  

**Delivery rule:** a version is not green until all tests pass on a machine with R and the app passes a short manual startup check.

## When adding a feature

- Pure logic → unit test  
- Shiny wiring → integration or contract test  
- Regression fix → test that reproduces the original cause (not only a text marker)  
- File-structure change → update contract-test corpus  
- Scientific change → fixture/truth set + CHANGELOG explanation  

## Validation limit

Controlled fixtures under `tests/fixtures` prove algorithmic consistency. They are **not** a substitute for independently sequenced laboratory Forward/Reverse pairs. That biological validation remains open before stable.

## Versioning policy

- `VERSION.txt` is the app version source  
- Scheme `X.Y.Z`: dramatic product change / meaningful advance / fixes and hardening  
- Every delivery bumps version and updates `CHANGELOG.md`  
- Project **schema** rises only when stored shape changes—not on every UI tweak  
- Do not mix large file reorganization with a large scientific change in one acceptance point  
- Runtime sources under `app.R`, `R/`, and `www/` stay **ASCII**; non-ASCII UI text uses Unicode escapes  
- Release archives exclude `.git`; update over an existing working tree or pull from GitHub  
- `Git.BAT` fetches and refuses commit if remote advanced/diverged; no automatic merge/reset/force-push  
- Refresh `manifest.json` only after code/docs settle, then re-verify checksums  

See also: [Developer Checklist](Developer-Checklist), [Roadmap](Roadmap).

## Sources

- `docs/PITAX_MASTER.md` §§13–14
- `README.md`
- `CHANGELOG.md`
