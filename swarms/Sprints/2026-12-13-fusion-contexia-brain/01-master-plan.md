# Master Plan: Fusion contexia-brain + infinite-brain-os

## Phases (Waves)

### Wave A (Phase A): Finish Approved Work in infinite-brain-os
- Fix `.agents/` prune rule in `_system/validate.sh`
- Author `tools/chatwoot.md` and `tools/supabase.md`
- Complete `swarms/Runs/2026-11-19-contexia-service-ops-namespace.md`
- Complete Waves 1 to 3 of `2026-11-19-lead-escalation-bridge` and pre-prod artifacts for
  `2026-11-19-cierre-documental-auto` (holding production waves for operator confirmation)
- Register all 3 projects in `projects/INDEX.md` and pass `bash _system/validate.sh`

### Wave B (Phase B): Merge Architecture and Knowledge into contexia-brain
- Remove empty placeholder folders (`_system/`, `entities/`, `data/`, `workflows/`)
- Port `_system/`, migration workflow and skills, tools, automations, projects, swarms,
  and `knowledge/contexia-service-operations/` into `contexia-brain`
- Adapt `contexia-brain/_system/validate.sh` for hybrid MECE + V2 graph validation
- Execute additive legacy migration for `knowledge/contexia/` and link `ceo-master-paragraph.md`
- Pass `bash _system/validate.sh` with exit code 0

### Wave C (Phase C): Re-index and Verify GBrain
- Confirm symlink `/home/contexia/contexia-brain` and `gbrain-autopilot.service`
- Run `gbrain sync` on `contexia-brain`
- Execute 3 retrieval verification queries and log results

### Wave D (Phase D): Package for Tauret and Push
- Update root `contexia-brain/README.md` with Tauret clone and env setup instructions
- Publish sprint closeout with pending operator approvals and Tauret env checklist
- Commit and push `origin main` in both repositories
