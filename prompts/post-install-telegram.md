# Post-Installation : Configuration Telegram

## Objectif

Creer les bots Telegram necessaires pour le systeme agentic et configurer la communication bidirectionnelle (alertes agents → utilisateur, commandes utilisateur → agents).

## Bots a creer

Pour un systeme a 3 agents, il faut **4 bots** :
1. Bot systeme (alertes infra, approbations)
2. Un bot par agent (heartbeat, messages, commandes)

## Procedure pas-a-pas

### Etape 1 — Ouvrir @BotFather

1. Ouvre Telegram sur ton telephone ou desktop
2. Cherche `@BotFather` dans la barre de recherche
3. Demarre une conversation avec lui

### Etape 2 — Creer le bot systeme

1. Envoie `/newbot` a @BotFather
2. Choisis un **nom** : `Agentic System` (ou le nom de ton choix)
3. Choisis un **username** : `mon_systeme_agentic_bot` (doit finir par `_bot`)
4. BotFather te donne un **token** au format : `1234567890:ABCdefGhIjKlMnOpQrStUvWxYz`
5. **Copie ce token** — c'est le `system_bot_token`

### Etape 3 — Creer les bots agents

Repete l'etape 2 pour chaque agent :

| Agent | Nom suggere | Username suggere |
|-------|------------|-----------------|
| Builder | Zeus Agent | `zeus_agent_bot` |
| Documenter | Chronicle Agent | `chronicle_agent_bot` |
| Monitor | Jade Agent | `jade_agent_bot` |

Garde tous les tokens.

### Etape 4 — Trouver ton chat_id

1. Envoie un message a **chacun** de tes bots (juste `/start`)
2. Ouvre cette URL dans ton navigateur (remplace TOKEN par le token du bot systeme) :
   ```
   https://api.telegram.org/bot{TOKEN}/getUpdates
   ```
3. Dans la reponse JSON, cherche `"chat":{"id":123456789,...}`
4. Le nombre `123456789` est ton **chat_id**

### Etape 5 — Fournir les informations a l'agent DO

Donne a l'agent installateur :
- **Token bot systeme** : `...`
- **Token bot agent 1** : `...`
- **Token bot agent 2** : `...`
- **Token bot agent 3** : `...`
- **Chat ID** : `...`

### Fichier genere

L'agent DO ecrira `~/.config/agentic/telegram.json` :

```json
{
  "chat_id": "TON_CHAT_ID",
  "bots": {
    "system": {
      "name": "Agentic System",
      "username": "mon_systeme_agentic_bot",
      "token": "TOKEN_SYSTEME"
    },
    "zeus": {
      "name": "Zeus Agent",
      "username": "zeus_agent_bot",
      "token": "TOKEN_ZEUS"
    },
    "chronicle": {
      "name": "Chronicle Agent",
      "username": "chronicle_agent_bot",
      "token": "TOKEN_CHRONICLE"
    },
    "jade": {
      "name": "Jade Agent",
      "username": "jade_agent_bot",
      "token": "TOKEN_JADE"
    }
  }
}
```

### Script de test

```bash
bash ~/agentic-system/workspace/scripts/telegram-send.sh system "Hello from ASS!"
```

Si tu recois le message sur Telegram, la configuration est correcte.
