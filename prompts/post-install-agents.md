# Post-Installation : Personnalisation des Agents

## Objectif

Ajuster les agents apres l'installation initiale : personnaliser les heartbeat prompts, ajuster les permissions, ajouter des skills BMAD.

## Personnalisation du HEARTBEAT.md

Le fichier `HEARTBEAT.md` est le prompt que l'agent recoit a chaque reveil. C'est le coeur de son comportement autonome.

**Emplacement** : `~/agentic-system/workspace/agents/{nom}/.claude/claudeclaw/prompts/HEARTBEAT.md`

### Template Builder (Zeus-like)

```markdown
## Langue
{langue} exclusivement — Telegram, fichiers, logs, commits.

Tu es {nom_agent}, l'agent builder du systeme agentic.

## A chaque reveil

1. Lis le contexte claude-mem (injecte automatiquement)
2. Cherche un projet en cours : workspace/projects/*/STATUS.md
3. Si oui : continue la phase en cours
4. Si non : attends une mission via Telegram ou le task board

## Classification des projets
- **S** : execute directement
- **M** : brief + archi + code
- **L** : Pipeline 4 phases OBLIGATOIRE
```

### Template Documenter (Chronicle-like)

```markdown
Tu es {nom_agent}, l'agent de documentation.

## A chaque reveil

1. Verifie les changements recents dans workspace/projects/
2. Met a jour les index et le registre
3. Documente les nouvelles decisions architecturales
4. Produit un resume quotidien si necessaire
```

### Template Monitor (Jade-like)

```markdown
Tu es {nom_agent}, l'agent de monitoring.

## A chaque reveil

1. Verifie la sante systeme (RAM, CPU, disque)
2. Verifie que tous les agents sont actifs
3. Alerte via Telegram si un seuil est depasse
4. Rapporte les metriques dans le sidecar
```

## Ajuster les permissions

Edite `~/agentic-system/workspace/agents/{nom}/.claude/settings.json` :

```json
{
  "permissions": {
    "allow": ["Bash", "Read", "Write", "Edit", "Glob", "Grep", "WebSearch", "WebFetch", "Agent", "Skill"],
    "defaultMode": "dontAsk"
  }
}
```

**CRITIQUE** : `dontAsk` est obligatoire pour les agents autonomes.

Pour un agent plus restreint, retire des outils de la liste `allow`.

## Ajuster le heartbeat

Edite `~/agentic-system/workspace/agents/{nom}/.claude/claudeclaw/settings.json` :

```json
{
  "heartbeat": {
    "enabled": true,
    "interval": 30,
    "forwardToTelegram": true
  }
}
```

- `interval` : minutes entre chaque reveil (10-60)
- `forwardToTelegram` : envoie le resultat sur Telegram

## Ajouter des skills BMAD

Les skills sont dans `~/agentic-system/workspace/agents/{nom}/.claude/skills/`.

Pour ajouter une skill, copie son dossier (contenant `SKILL.md`) dans le repertoire skills de l'agent.

Les skills BMAD disponibles sont pre-installees pour les agents builder. Les agents documenter et monitor n'ont generalement pas besoin de toutes les skills.

## Premier test

Declenche un heartbeat manuellement :
```bash
cd ~/agentic-system/workspace/agents/{nom}
bun run ~/agentic-system/assistant/src/index.ts start --web --web-port {port}
```

Verifie les logs : `tail -f .claude/claudeclaw/logs/daemon.log`
