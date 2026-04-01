# Agents

> 56 specialistes IA. Chacun fait une chose bien.

## Comment ca marche

Les agents se chargent **automatiquement** selon ce que tu fais :
- Tu parles de "bug" → `debug` arrive
- Tu dis "deploy" → `vps` + `ci-cd` se chargent
- Tu mentionnes "securite" → `security` arrive

Tu peux aussi les appeler explicitement :
```
Charge l'agent testing
Charge les agents security et code-review
```

Chaque agent a :
- Un **boot-summary** (~25 lignes) — charge au demarrage, leger
- Un **detail** (le reste) — charge quand l'agent est actif

Les agents se delegent entre eux. Chaque agent connait ses limites :
- `debug` detecte un probleme infra → passe a `vps`
- `code-review` trouve une faille → passe a `security`
- `optimizer` identifie un goulot DB vs backend → adapte son diagnostic

## Les 4 familles

### Code & Qualite
Review, securite, tests, refacto, optimisation, API design.

### Infra & Deploy
VPS, pipelines CI/CD, monitoring, process manager, mail, Docker.

### Brain & Systeme
Coach, scribes, orchestration, protection secrets, kernel guardian.

### Metier & Creatif
Game designer, content writer, product strategist, i18n, documentation.

## Agents par tier

| Tier | Nombre | Exemples |
|------|--------|----------|
| 🟢 free | 19 | debug, brainstorm, coach-boot, scribe, onboarding-guide, game-designer |
| 🔵 featured | +7 = 26 | coach complet, doc, content-writer, mentor, progression |
| 🟠 pro | +22 = 48 | code-review, security, testing, vps, ci-cd, optimizer, migration |
| 🟣 full | +8 = 56 | brain-guardian, session-orchestrator, pilote, kernel agents |

## Premier fork

L'`onboarding-guide` detecte le fresh fork et te guide — 5 etapes, zero friction. Il disparait quand tu es autonome.

## Creer ton propre agent

Le brain est fait pour etre etendu. Creer un agent :

```markdown
---
name: mon-agent
type: agent
context_tier: byTask
domain: mon-domaine
status: active
---

# Agent : mon-agent

## boot-summary
Ce que l'agent fait, en 25 lignes max.

## detail
Le reste — regles, exemples, composition.
```

Place le fichier dans `agents/mon-agent.md` et le brain le detectera automatiquement.
