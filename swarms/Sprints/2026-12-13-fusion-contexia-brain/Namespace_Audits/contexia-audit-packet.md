# Namespace Audit Packet: contexia

- Target namespace: `contexia`
- Profile: `doctrine` (`canon_posture: full`, `freshness_posture: review-on-edit`, `archive_posture: none`)
- Expected folders: `[INDEX.md, canon, concepts, decisions, playbooks, support, synthesis]`
- Rollout order: Run in Phase B after `contexia-service-operations` is completed in Phase A.

## Legacy Inventory in contexia-brain (before migration)

- `companies/`: 12 company pages plus `README.md`
- `concepts/`: 11 concept pages plus `README.md`
- `people/`: 3 person pages (`juan-david-pelaez.md`, `tatiana-barbosa.md`, `taty-contadora-amiga.md`) plus `README.md`
- `deals/`: 4 deal pages plus `README.md`
- `ideas/`: 1 foundational decisions page (`decisiones-estrategicas-fundacionales.md`) plus `README.md`
- `intake/processed/2026-11-11-business-map.md`: Strategic business map (preserved in place)
- `intake/processed/2026-11-17-business-map.md`: Operational business map (copied from infinite-brain-os, preserved in place)
- `knowledge/personal-operator/canon/ceo-master-paragraph.md`: Preserved intact in place, linked from `people/juan-david-pelaez.md`

## Migration Moves (Additive Only)

1. Leave `companies/`, `concepts/`, `people/`, `deals/`, `ideas/`, `raw/`, `media/`, `meetings/`, `sources/`, `archive/` in place so GBrain links and existing wikilinks never break.
2. Create `knowledge/contexia/` with `INDEX.md`, `canon/`, `concepts/README.md`, `decisions/README.md`, `playbooks/README.md`, `support/`, and `synthesis/`.
3. Author `knowledge/contexia/canon/core-doctrine.md` with `lifecycle_state: candidate`, `verified_by: operator-pending`, synthesizing both business maps, foundational strategic decisions, and legal boundaries (Entidad A vs B).
4. Author `knowledge/contexia/synthesis/mece-atlas.md` linking all existing MECE pages into the V2 knowledge graph.

## Retrieval Eval Queries

1. "¿cuál es el criterio de escalada de un lead?"
2. "¿qué pasa el día 3 si un cliente no responde?"
3. "¿cuál es el modelo dual Entidad A y Entidad B y los 6 clientes B2B de Contexia?"
