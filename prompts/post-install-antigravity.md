# Post-Installation : Antigravity IDE + Claude Proxy

## Objectif

Configurer le fallback Gemini pour que les agents continuent de fonctionner quand les tokens Claude sont epuises. Antigravity fournit un acces gratuit aux modeles Gemini 3.1 Pro et Claude via un compte Google.

## ATTENTION — Risque ToS

Google peut bannir les comptes utilisant le proxy antigravity-claude-proxy.
**Utilise un compte Google secondaire/burner, PAS ton compte principal.**

## Procedure

### Etape 1 — Antigravity IDE est deja installe

L'agent DO l'a installe pendant la phase 2. Verifie :
```bash
antigravity --version
```

### Etape 2 — Connexion au compte Google

1. Si la machine a un ecran/browser :
   - Lance `antigravity` (l'IDE s'ouvre)
   - Connecte-toi avec ton **compte Google burner**
   - Ferme l'IDE une fois connecte

2. Si la machine est headless (SSH seulement) :
   - Pas d'IDE disponible en headless
   - Alternative : genere une API key sur https://aistudio.google.com/apikey
   - Configure : `export GEMINI_API_KEY="ta_cle"` dans `~/.bashrc`

### Etape 3 — Le proxy est deja installe

L'agent DO l'a installe. Verifie :
```bash
antigravity-claude-proxy --version
```

### Etape 4 — Demarrer le proxy

```bash
antigravity-claude-proxy start
```

### Etape 5 — Verifier

```bash
# Health check
curl http://localhost:8080/health

# Voir les quotas
curl "http://localhost:8080/account-limits?format=table"
```

Tu devrais voir ton compte avec 100% de quota sur tous les modeles (Gemini + Claude).

### Etape 6 — C'est tout !

Le fallback est deja configure dans les settings ClaudeClaw de chaque agent :
```json
{
  "fallback": {
    "model": "gemini-3.1-pro-high",
    "api": "antigravity"
  }
}
```

Quand Claude est rate-limited, les agents basculent automatiquement sur Gemini via le proxy.

## Modeles disponibles

| Modele | Tier | Usage |
|--------|------|-------|
| gemini-3.1-pro-high | Meilleur | Fallback principal |
| gemini-3-flash | Rapide | Sub-agents, taches simples |
| claude-sonnet-4-6 | Via Antigravity | Alternative Claude |
| claude-opus-4-6-thinking | Via Antigravity | Taches complexes |
