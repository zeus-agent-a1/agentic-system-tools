# Post-Installation : Claude Code CLI

## Objectif

Connecter Claude Code CLI a un compte Anthropic sur la machine cible. Ceci est requis pour que les agents fonctionnent.

## Prerequis

- Un abonnement Anthropic actif (Pro ou Max recommande)
- Un navigateur web accessible depuis la machine cible (ou device flow)

## Procedure

### Etape 1 — Lancer le login

Sur la machine cible :
```bash
claude login
```

### Etape 2 — Authentification

Claude Code va afficher un lien d'authentification. Deux scenarios :

**A. Machine avec navigateur** :
- Le navigateur s'ouvre automatiquement
- Connecte-toi a ton compte Anthropic
- Autorise Claude Code

**B. Machine headless (SSH)** :
- Claude Code affiche un URL + un code
- Copie l'URL et ouvre-le dans un navigateur sur ton PC
- Entre le code affiche
- Autorise Claude Code

### Etape 3 — Verification

```bash
claude --version
# Devrait afficher la version sans erreur d'auth

claude -p "Say hello" --output-format text
# Devrait retourner une reponse
```

### Etape 4 — Plugins

Les plugins sont installes automatiquement au premier heartbeat de chaque agent via `preflight.ts`. Pas d'action manuelle requise.

## Abonnement recommande

| Plan | Tokens/jour | Recommandation |
|------|-------------|----------------|
| Pro | ~45M tokens | 1-2 agents legers |
| Max | ~225M tokens | 3+ agents actifs, projets L |

Avec le fallback Gemini configure, les agents continuent meme quand les tokens Claude sont epuises.
