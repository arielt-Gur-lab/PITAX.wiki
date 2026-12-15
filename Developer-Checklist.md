# Developer Checklist

## Before coding

- Is the change UI, domain, service, export, or schema?  
- Which entity is the source of truth?  
- Which downstream products become stale?  
- Does it affect single-read, paired, multi-locus, or all?  
- Does it wrongly assume the whole project is one locus?  
- Is the question already closed in the master guide / this wiki?  

## While coding

- Keep scientific logic out of the server layer when feasible  
- Do not read `rv` inside a pure helper  
- Use explicit fields—never filename parsing for biological identity  
- Preserve provenance, revision, and audit  
- Define a valid empty state for every output  
- Keep audit tables alongside visual summaries  

## Before shipping

- Update `VERSION.txt` and `CHANGELOG.md`  
- Bump schema only if stored information shape changed  
- Run the full automated suite and new tests  
- Manually open Simple and Paired  
- Check Save/Load of `.sangerproject`  
- Check Rename → QC → Analysis → Export  
- Check BLAST/taxonomy staleness after sequence edit  
- Check horizontal scroll alignment on any new table  
- Check multiple isolates on the multi-locus screen  
- Update the master guide (and wiki summary) if a foundational rule changed  

## Rejected or deferred decisions (do not reopen casually)

- Over-engineering share permissions at planning time (share is a future read-only result view)  
- Splitting every locus into a separate project after Alpha 10 (that was a temporary bridge)  
- Free-text gene names  
- Inferring Isolate/Locus/Direction from filenames  
- Flat voting across loci  
- A single Identity threshold as species identification  
- Concatenating Forward and Reverse without reliable overlap  
- Full migration chains for ancient schemas  
- Removing evidence tables when adding visual summaries  
- Returning large CSS/JS into `app.R`  

## Direction sentence

A taxonomic result must remain a conclusion that can be traced back to the AB1—what supported it, what limits it, and when it stopped being current.

## Sources

- `docs/PITAX_MASTER.md` §§17, 19–20
