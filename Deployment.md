# Deployment

## Recommended path: Posit Connect Cloud

PITAX is an R/Shiny app, so GitHub Pages cannot run it. The simplest GitHub-centered path is **Posit Connect Cloud**: code stays on GitHub; Connect Cloud runs the Shiny server.

### Prepare the repository

1. Confirm PITAX runs locally.  
2. From the project root:

```r
source("scripts/prepare_connect_cloud.R")
```

This creates `manifest.json` with R and package dependencies for Connect Cloud.

3. Commit and push `manifest.json` (and related scripts/docs as needed).

### Publish

1. Sign in to Posit Connect Cloud  
2. **Publish** → **Shiny**  
3. Authorize the Posit Connect Cloud GitHub App when prompted  
4. Select repository `arielt-Gur-lab/PITAX`  
5. Select branch `main`  
6. Select `app.R` as the primary file  
7. Publish  
8. Leave automatic republish-on-push enabled if production should follow `main`  

The deployed app gets a normal web URL usable without installing R locally.

## Data behavior

Each browser session is working state. Users upload AB1 files and download results/projects. **Do not** rely on the host instance filesystem as permanent laboratory storage. `.sangerproject` Save/Load remains the portable persistence mechanism.

## Development vs production

Keep the stable online deployment on `main`. Develop disruptive work on a separate branch and merge only after testing, so unfinished changes do not replace the live app.

## External dependencies note

NCBI is a shared external service: respect rate limits, keep RIDs and timestamps, treat WAITING as not ERROR, and avoid resubmitting an identical current job. Multi-user production needs a **global NCBI scheduler** (Stage 5 / before stable)—per-session reactives alone are not enough.

Local Alpha convenience may install missing packages at startup; production should prefer fixed manifest/setup provisioning.

## Sources

- `docs/DEPLOYMENT.md`
- `docs/PITAX_MASTER.md` §15
