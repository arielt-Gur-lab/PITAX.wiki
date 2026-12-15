# PITAX Wiki

**PITAX** is an R/Shiny tool for processing, reviewing, and interpreting Sanger sequencing traces for taxonomic identification—with emphasis on fungi and real laboratory workflows.

Current documented app version: **3.12.0** (`VERSION.txt`). Project schema: **6**.

> Doc drift note: [`docs/PITAX_MASTER.md`](https://github.com/arielt-Gur-lab/PITAX/blob/main/docs/PITAX_MASTER.md) is the development compass, but its header may lag the live version. When sources disagree, **code and tests win**, then MASTER, then `CHANGELOG.md`, then historical stage docs under `docs/stages/`.

## What this wiki is for

A navigable, high-level English knowledge base for continuing development and onboarding. It summarizes decisions, scientific contracts, workflow, data model, and engineering rules from the repository docs—not a full dump of every changelog entry.

## Start here

| Topic | Page |
| --- | --- |
| Product update screenshots | [Updates](Updates) |
| Terms | [Glossary](Glossary) |
| Product intent | [Vision and Scope](Vision-and-Scope) |
| Rules you must not break | [Scientific Principles](Scientific-Principles) |
| Stage flow | [Workflow](Workflow) |
| Staleness rules | [Dependencies and Invalidation](Dependencies-and-Invalidation) |
| `.sangerproject` / schema 6 | [Data Model](Data-Model) |
| Repo layout | [Architecture](Architecture) |
| Export, save, share | [Export, Save, and Share](Export-Save-Share) |
| UI traps already solved | [UI/UX Lessons](UI-UX-Lessons) |
| Tests and versioning | [Testing and Release](Testing-and-Release) |
| Posit Connect Cloud | [Deployment](Deployment) |
| Where development is going | [Roadmap](Roadmap) |
| Closed stage gates | [Stage History](Stage-History) |
| Before you change code | [Developer Checklist](Developer-Checklist) |

## Source-of-truth order

1. Behavior proven in code and tests of the current version  
2. [`docs/PITAX_MASTER.md`](https://github.com/arielt-Gur-lab/PITAX/blob/main/docs/PITAX_MASTER.md) — direction and non-negotiable principles  
3. [`CHANGELOG.md`](https://github.com/arielt-Gur-lab/PITAX/blob/main/CHANGELOG.md) — when and why behavior changed  
4. [`docs/stages/`](https://github.com/arielt-Gur-lab/PITAX/tree/main/docs/stages) — historical stage documentation (may describe earlier states)

## Quick links (repository)

- [README](https://github.com/arielt-Gur-lab/PITAX/blob/main/README.md)
- [Master development guide](https://github.com/arielt-Gur-lab/PITAX/blob/main/docs/PITAX_MASTER.md)
- [V3 roadmap](https://github.com/arielt-Gur-lab/PITAX/blob/main/docs/V3_ROADMAP.md)
- [Deployment](https://github.com/arielt-Gur-lab/PITAX/blob/main/docs/DEPLOYMENT.md)
- [Changelog](https://github.com/arielt-Gur-lab/PITAX/blob/main/CHANGELOG.md)
- Live app (Posit Connect Cloud): see the repository description / Connect publish URL

## Direction sentence

Every change in PITAX should advance a process where a taxonomic result is not only a name at the bottom of a table, but a conclusion that can be traced back to the AB1 file—so you can see what supported it, what limits it, and exactly when it stopped being current.

## Sources

- `VERSION.txt`
- `docs/PITAX_MASTER.md` §§1, 3, 20
- `README.md`
- [Updates](Updates)
