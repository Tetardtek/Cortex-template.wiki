# Getting Started

Tu as 5 minutes ? Tu auras un brain fonctionnel.

## Prerequis

```bash
# Ubuntu / Debian
sudo apt install -y git python3 python3-pip python3-venv
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash - && sudo apt install -y nodejs
npm install -g @anthropic-ai/claude-code
```

Optionnel mais recommande :
- **Ollama** — active la recherche semantique et le RAG au boot

## 1. Cloner le template

```bash
git clone https://github.com/Tetardtek/Cortex-template.git ~/Dev/Cortex-template
cd ~/Dev/Cortex-template
```

## 2. Creer ton brain

```bash
bash scripts/brain-setup.sh mon-brain ~/Dev/Brain
```

Le script copie le template, clone les satellites, configure CLAUDE.md et PATHS.md.
Ton brain personnel est dans `~/Dev/Brain/` — le template reste intact.

## 3. Lancer brain-engine

```bash
cd ~/Dev/Brain
bash scripts/brain-engine.sh start
```

## 4. Premier boot

Ouvre Claude Code dans le dossier brain :

```bash
cd ~/Dev/Brain
claude
```

Et tape :

```
brain boot
```

Le brain charge le contexte, fait le briefing, et te demande ce que tu veux faire.

## Qu'est-ce qui se passe au boot ?

```
1. Claude lit CLAUDE.md → charge les regles de base
2. helloWorld s'active → lit brain-compose, detecte le tier
3. Briefing → etat du systeme, projets actifs, todos
4. Claim BSI ouvert → la session est tracee
5. Question ouverte → "Quelle session aujourd'hui ?"
```

A partir de la, tu parles normalement. Le brain fait le reste.

## Premiers pas recommandes

```
brain boot explore         → naviguer, decouvrir, poser des questions
brain boot work/mon-projet → travailler sur un projet specifique
brain boot explore/coach   → session coaching avec le coach
```

## Structure de ton brain

```
~/Dev/Brain/
  agents/          → 56 agents specialises
  contexts/        → types de session
  projets/         → tes projets (a toi de les creer)
  intentions/      → tes objectifs
  todo/            → tes taches
  wiki/            → concepts et vocabulaire du brain
  profil/          → ton identite, tes regles de collaboration
  brain-engine/    → moteur local (API, search, embeddings)
  brain-ui/        → dashboard web Svelte
  scripts/         → outils (BSI, setup, engine)
```

## Le dashboard

```bash
cd ~/Dev/Brain/brain-ui
npm install
npm run dev
```

Ouvre `http://localhost:5173` — documentation interactive, Cosmos 3D, et overview du brain.

## Besoin d'aide ?

- Tape `brain boot explore` et pose tes questions — le brain est fait pour ca
- [Discord — Le Brain](https://discord.gg/nqAVHMphXc) — support et discussions
- [Wiki](Home) — documentation complete
