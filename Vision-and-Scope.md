# Vision and Scope

## Idea

PITAX turns a scattered lab path—open AB1, trim, rename, FASTA, BLAST, collect hits, judge identification—into **one continuous, auditable, reproducible process**.

The vision is not “give a name at any cost.” The vision is to:

- Keep evidence from the raw signal through to the conclusion  
- Separate computational output from scientific decision  
- Surface uncertainty and conflict instead of hiding them  
- Support a simple single-read path and a full Forward/Reverse path  
- Identify an isolate across multiple loci without erasing each locus’s limits  
- Produce artifacts that can be transferred, checked, and reopened  
- Later: alignment, annotation, and phylogenetic trees on sequences that already passed review  

## What PITAX is not (current stage)

- A full laboratory information system  
- A substitute for taxonomic judgment  
- A system that guarantees species ID from a single Identity percentage  
- A complex permissions / collaborative-editing platform  
- A complete phylogenetics toolkit  

## Primary user

A laboratory worker who receives AB1 files, knows what was amplified and which primers were used, and needs to move quickly from raw results to a controlled sequence and an explained identification.

Implications:

- The UI must be clear without R programming knowledge  
- Correct scientific terms beat code-centric wording  
- Do not re-explain BLAST in every action message; deeper explanations belong in Help  
- Full audit tables must remain even when a visual summary is added  
- Heavy operations must show clear status, not look frozen  
- **Never infer biological identity from the filename**—the user confirms it explicitly  

See also: [Scientific Principles](Scientific-Principles), [Workflow](Workflow).

## Sources

- `docs/PITAX_MASTER.md` §§3–4
- `README.md`
