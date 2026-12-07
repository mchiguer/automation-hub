# n8n-automation-hub

A collection of personal automation workflows.

## Gmail Draft Replier (n8n)

Watches an inbox and prepares an answer, without sending anything on its own.

![Gmail Draft Replier](Gmail%20Draft%20Replier.png)

| Node | What it does |
|---|---|
| Gmail Trigger | Fires on a new message |
| Filtre Anti-Spam | Branches; only the `true` side continues |
| OpenAI (Message Model) | Writes the reply |
| Gmail — Créer Brouillon | Saves it as a **draft**, so nothing leaves the account unreviewed |
| Telegram — Notification | Tells me a draft is waiting |

## Geneva buildings and zones (CARTO Workflows)

A separate workflow, built in CARTO rather than n8n: it joins `geneva_buildings`
with `noms_champ` through a custom SQL select, saves the result as a table and
renders it as a Builder map.

![CARTO workflow](workflow.png)
