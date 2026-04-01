# Dashboard (brain-ui)

> Interface web Svelte avec documentation interactive et Cosmos 3D.

## Demarrage

```bash
cd ~/Dev/Brain/brain-ui
npm install
npm run dev
```

Ouvre `http://localhost:5173`

## Ce que tu y trouves

### Documentation interactive
Toute la documentation du brain, navigable et searchable. Les docs se mettent a jour automatiquement avec `git pull` — zero rebuild necessaire.

### Cosmos 3D
Visualisation 3D de l'ecosysteme du brain — agents, connexions, zones. Un moyen intuitif de comprendre comment les pieces s'assemblent.

### Vue par tier
- Ce qui est disponible en free, featured, pro, full
- Comparaison des agents par tier
- Les features qui se debloquent a chaque niveau

### Brain-engine status
- Etat du moteur local (API, search, embeddings)
- Metriques de session (BSI claims actifs)

## Technos

- **Svelte** — framework frontend
- **Cosmos** — visualisation 3D de graphes
- **brain-engine** — API backend (FastAPI, Python)

## brain-engine

Le dashboard se connecte au brain-engine local :

```bash
cd ~/Dev/Brain
bash scripts/brain-engine.sh start
```

Le brain-engine fournit :
- API REST locale
- Recherche semantique (embeddings)
- RAG (Retrieval Augmented Generation)
- MCP endpoints pour Claude Code

Sans brain-engine, le dashboard affiche la documentation statique. Avec brain-engine, il devient interactif.
