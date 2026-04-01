# Architecture

> Comment les pieces s'assemblent.

## Vue d'ensemble

Le brain c'est 3 couches :

### 1. Le kernel — l'identite
- Les regles qui ne changent pas (KERNEL.md, constitution, PATHS.md)
- Les 56 agents specialises
- Le profil de collaboration
- Le brain-compose.yml (config, tiers, modes)

### 2. Les satellites — la memoire
- `todo/` — les intentions et taches
- `progression/` — ta progression, tes skills, ton metabolisme
- `toolkit/` — les patterns valides en prod, reutilisables
- `profil/` — ton identite, tes objectifs

Chaque satellite est un repo Git independant. Le kernel les ignore (gitignore). Ils vivent leur vie.

### 3. L'instance — le runtime
- `claims/` — quelle session est active, sur quoi
- `workspace/` — les sprints en cours, checkpoints
- `brain-compose.local.yml` — config machine (tier, cle API, peers)
- `brain.db` — base SQLite pour BSI et etat live

---

## Les 4 couches de chargement

Le brain ne charge pas tout. Il utilise 4 couches, du plus leger au plus complet :

| Couche | Quand | Contexte | Contenu |
|--------|-------|----------|---------|
| **L0** | Toujours | ~5% | Kernel, paths, config — l'identite |
| **L1** | Selon la session | ~15% | Agents pertinents pour le type de session |
| **L2** | Selon le projet | ~10% | Fichiers projet (projets/, todo/) |
| **L3** | Sur demande | 0% au boot | Tout le reste — charge explicitement |

**Resultat** : ~25% du contexte au boot, pas 80%. Le brain demarre vite.

---

## Les zones — qui ecrit ou

| Zone | Protection | Exemples | Qui ecrit |
|------|-----------|----------|-----------|
| **Kernel** | Maximale | KERNEL.md, agents/, CLAUDE.md | Humain + session edit-brain |
| **Satellites** | Standard | todo/, toolkit/, progression/ | Scribes librement |
| **Instance** | Runtime | claims/, brain.db, workspace/ | Agents systeme |
| **Projet** | Code externe | Tes repos, ton code | Session work/debug |

> Regle : une feature grandit dans un satellite → elle peut etre promue dans le kernel. Le kernel ne derive jamais vers un satellite.

---

## Les 4 couches cognitives

Le brain structure l'information en 4 couches complementaires :

```
vision    (workspace/backlog/X/vision.md)  → POURQUOI + OU
intention (intentions/X.yml)               → QUOI
todo      (todo/X.md)                      → COMMENT
projet    (projets/X.md)                   → ETAT
```

- Pas de checkboxes dans une intention — c'est le role du todo
- Pas de design detaille dans une intention — c'est le role de la vision
- Le projet reflète l'etat reel — jamais un objectif ou un souhait
- Chaque couche pointe vers les autres, jamais ne les duplique

---

## Les tiers — qui a acces a quoi

| Tier | Agents | Ce que ca debloque |
|------|--------|-------------------|
| 🟢 **free** | 19 | Debug, brainstorm, scribes, protection secrets |
| 🔵 **featured** | 26 | Coach complet, documentation, progression, content |
| 🟠 **pro** | 48 | Review, securite, tests, deploy, perf, infra |
| 🟣 **full** | 56 | Modification kernel, pilotage long, supervision |

---

## Comment une session fonctionne

```
Tu tapes "brain boot mode work/mon-projet"
          |
    helloWorld lit ta config
          |
    Charge L0 (kernel + paths + config)
          |
    Lit le manifest (contexts/session-work.yml)
          |
    Charge L1 (agents pertinents)
          |
    Charge L2 (projet si declare)
          |
    Ouvre un claim BSI
          |
    "Pret." → tu travailles
          |
    Close sequence → metriques → todos → coach → BSI close
```

---

## Multi-instance

Le brain peut tourner sur plusieurs machines et sessions en parallele :

- Chaque session a un **claim BSI** — les sessions se voient entre elles
- Les **peers** se declarent dans brain-compose.local.yml
- La **synchronisation** passe par Git et brain.db

---

## Pour aller plus loin

- [Agents](Agents) — les 56 agents et leurs familles
- [Sessions](Sessions) — les 6 types de session
- [Getting Started](Getting-Started) — installation en 5 minutes
