# Sessions

> Le brain ne charge pas tout a chaque fois. Il charge ce qu'il faut, quand il faut.

## Les 6 types de session

| Type | Posture | Quand l'utiliser |
|------|---------|-----------------|
| **work** | Je produis | Coder, deployer, debugger, ops |
| **explore** | Je reflechis | Naviguer, brainstormer, coacher, auditer |
| **brain** | Je construis le brain | Modifier les agents, le kernel, l'architecture |
| **pilote** | Je copilote | Sessions longues, bifurcations, supervision |
| **edit-brain** | J'edite le kernel | Modifications critiques (KERNEL.md, agents/) |
| **kernel** | Je lis le kernel | Lecture seule du kernel, pas d'ecriture |

## Comment demarrer une session

```bash
brain boot                          # → explore (lobby, navigation)
brain boot work                     # → session de travail
brain boot work/mon-projet          # → travail sur un projet precis
brain boot explore                  # → exploration libre
brain boot explore/brainstorm       # → brainstorm
brain boot explore/coach            # → session coaching
brain boot brain                    # → modifier le brain
```

## Ce qui se charge automatiquement

Chaque type de session a un **manifest** (`contexts/session-<type>.yml`) qui definit quels agents et fichiers sont charges :

### work
- debug, coach-boot, metabolism
- Projet cible si declare (projets/, todo/)
- ~25% contexte au boot

### explore
- now.md, focus.md, coach-boot, BRAIN-INDEX
- Selon le scope : brainstorm → patterns, coach → metabolism, audit → security
- ~18% contexte au boot

### brain
- coach complet, wiki, patterns
- Agents brain (architecture-scribe, session-orchestrator)
- ~30% contexte au boot

### pilote
- Coach en mode copilote, proactif
- Tout le contexte projet
- ~35% contexte au boot

## Le claim BSI

Chaque session ouvre un **claim BSI** au demarrage :

```
claim: sess-20260401-0830-work-mon-projet
scope: work/mon-projet
type: work
status: open
opened_at: 2026-04-01T08:30:00
```

Le claim :
- Identifie la session de facon unique
- Empeche les conflits multi-sessions
- Mesure la duree de travail
- Se ferme proprement au wrap (close sequence)

## La close sequence

Quand tu dis "on wrappe" ou "on ferme" :

1. Metriques mises a jour
2. Todos mis a jour
3. Coach fait son bilan (si pertinent)
4. now.md ecrit (bridge vers la prochaine session)
5. Claim BSI ferme
6. Session terminee

Chaque session laisse une trace. La suivante sait ou reprendre.
