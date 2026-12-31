# Check-list de sécurité avant chaque `git push`

Avant de publier ou de mettre à jour ce dépôt sur GitHub, vérifiez systématiquement les points suivants afin d'éviter toute fuite de clés API, d'identifiants internes ou de données personnelles (PII).

## 1. Clés API & jetons (Critique)

* \[ \] **Workflow 02 (`prospection-goafrica-airtable.json`)** : retirer toute clé **`tavilyApiKey`** en clair dans le nœud `Config`. Utiliser un placeholder (ex. `YOUR_TAVILY_API_KEY`) ou une variable d'environnement.
* \[ \] **Credentials n8n** : vérifier qu'aucun jeton OAuth, clé OpenAI, Anthropic, Airtable ou Google (Places / PageSpeed) n'apparaît dans les champs `parameters` ou `credentials`.
* \[ \] **Fichier `.env`** : confirmer qu'il est bien ignoré par `.gitignore` et que seul `.env.example` (sans valeurs réelles) est versionné.

## 2. Identifiants métier & données personnelles

* \[ \] **Workflow 01 (`whatsapp-qualification-template.json`)** :
  * \[ \] Remplacer l'e-mail destinataire codé en dur dans `notifier_commercial1` (`sendTo`) par un placeholder (`commercial@example.com`).
  * \[ \] Remplacer le `phoneNumberId` WhatsApp dans `Répondre au prospect1`.
  * \[ \] Remplacer l'ID de document Google Sheets dans `enregistrer_prospect1`.
  * \[ \] Renommer le préfixe de session mémoire (`test4_` → `session_`).
* \[ \] **Workflows 02 & 03** :
  * \[ \] Remplacer les IDs Airtable réels (`base` et `table`) : `app...` et `tbl...` par des placeholders génériques.
* \[ \] **Métadonnées d'export n8n** : nettoyer si besoin `meta.instanceId` et les IDs internes des credentials pour un export totalement neutre.

## 3. Sécurité des requêtes HTTP & données externes

* \[ \] **Workflow 01 (`Récupérer article`)** : ne pas envoyer d'authentification générique (`httpHeaderAuth`) sur des URLs externes arbitraires fournies par un prospect.
* \[ \] **Workflow 03 (`OpenAI` / `Scoring`)** : maintenir l'instruction système rappelant que le contenu des pages web analysées est une donnée non fiable (protection contre l'injection de prompt).
* \[ \] **Exemples (`examples/`)** : vérifier que tous les numéros WhatsApp, e-mails, noms de décideurs et fiches d'audit présents dans `examples/` sont anonymisés ou fictifs.

## 4. Vérification rapide en ligne de commande

Avant de pousser, lancez une recherche rapide dans le dépôt :

```bash
# Rechercher d'éventuelles clés API ou IDs Airtable oubliés
git grep -E "tvly-|sk-|app[A-Za-z0-9]{14}|tbl[A-Za-z0-9]{14}|@gmail\.com"
```

Si la commande ne retourne rien (hors `.env.example` et cette check-list), le dépôt est prêt pour le `git push`.