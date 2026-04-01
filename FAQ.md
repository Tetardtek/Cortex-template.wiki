# FAQ

## Questions generales

### C'est quoi un brain ?
Un systeme de fichiers structure qui donne a Claude Code une memoire persistante, des agents specialises, et une architecture cognitive. Sans brain, chaque session repart de zero. Avec brain, Claude sait qui tu es et ou tu en es.

### C'est gratuit ?
Le tier free est complet et fonctionnel — 19 agents, 4 typpes de sessions, BSI, dashboard. Pas de cle API requise. Les tiers superieurs (featured, pro, full) debloquent des agents et capacites supplementaires.

### Ca marche sur Mac/Windows ?
Claude Code tourne sur Mac, Windows et Linux. Le brain est teste principalement sur Linux (Ubuntu/Debian). Mac devrait fonctionner sans probleme. Windows avec WSL.

### C'est quoi la difference avec un simple prompt systeme ?
Un prompt systeme c'est un texte statique. Le brain c'est un **ecosysteme** : 56 agents qui se chargent selon le contexte, des sessions typees, un systeme de tracabilite (BSI), des zones protegees, et une memoire qui persiste via brain.db.

## Installation

### J'ai une erreur au setup
Verifier les prerequis : git, python3, python3-venv, nodejs, claude-code. Le script `brain-setup.sh` affiche les erreurs si quelque chose manque.

### Le brain-engine ne demarre pas
```bash
cd ~/Dev/Brain
bash scripts/brain-engine.sh status
bash scripts/brain-engine.sh start
```
Verifier que python3-venv est installe et que le port 5001 est libre.

### Le dashboard ne s'affiche pas
```bash
cd ~/Dev/Brain/brain-ui
npm install
npm run dev
```
Verifier que nodejs est installe et que le port 5173 est libre.

## Utilisation

### Comment je commence une session ?
```
brain boot                    → exploration libre
brain boot work/mon-projet    → travailler sur un projet
```

### Comment je cree un projet ?
Cree un fichier `projets/mon-projet.md` avec l'etat de ton projet. Le brain le chargera automatiquement quand tu fais `brain boot work/mon-projet`.

### Les agents se chargent tout seuls ?
Oui. Le brain detecte le domaine de ta demande et charge les agents pertinents. Tu peux aussi les charger manuellement : `Charge l'agent testing`.

### Comment je ferme une session ?
Dis "on wrappe" ou "on ferme". Le brain execute la close sequence : metriques, todos, coach bilan, BSI close.

### Comment je cree mon propre agent ?
Voir la page [Agents](Agents) — section "Creer ton propre agent".

## Architecture

### C'est quoi le BSI ?
Brain Session Index — un systeme de tracabilite. Chaque session ouvre un "claim" qui identifie ce que tu fais. Ca empeche les conflits multi-sessions et trace l'historique.

### C'est quoi les tiers ?
4 niveaux d'acces : free (19 agents), featured (26), pro (48), full (56). Chaque tier debloque des agents et des sessions. Voir [Architecture](Architecture).

### Mes donnees sont ou ?
Sur ta machine. Rien dans le cloud, rien chez un tiers. Le brain c'est des fichiers markdown + une base SQLite. Tu peux tout lire avec un editeur de texte.

### Je peux utiliser plusieurs instances ?
Oui. Le BSI gere les sessions paralleles. Les peers se configurent dans brain-compose.local.yml.

## Communaute

### Ou poser des questions ?
[Discord — Le Brain](https://discord.gg/nqAVHMphXc)

### Comment contribuer ?
Le template est sous BSL 1.1. Usage libre pour un usage personnel et interne. Pour contribuer : ouvre une issue ou une PR sur GitHub.
