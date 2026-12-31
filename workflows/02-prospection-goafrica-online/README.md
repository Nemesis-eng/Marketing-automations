# 02 — Prospection Go Africa Online → Airtable

Workflow **n8n** de collecte, déduplication et enrichissement IA d'établissements (écoles, instituts, centres de formation à Lomé, Togo) depuis **Go Africa Online**, avec stockage structuré dans **Airtable**.

## Fonctionnement en 4 étapes

1. **Collecte & anti-doublons**
   * Lit les fiches existantes dans Airtable (`Lien fiche source`) pour ignorer automatiquement les IDs déjà présents.
   * Parcourt les catégories de départ (configurées dans `Config`) + sous-catégories découvertes depuis la page parent (`/tg/annuaire/formations-education`), par lots de 3 pages (`Boucle catégories`).
   * Ne conserve jamais le HTML brut en mémoire : seuls les identifiants et URLs de fiches sortent.
2. **Extraction fiche + recherche web**
   * Télécharge chaque fiche (1 par 1), extrait nom, adresse, quartier, téléphones normalisés (`+228`), WhatsApp, site web, Facebook, GPS, horaires.
   * Filtre automatiquement les fiches hors `villeCible` (`Lomé`).
   * Lance une recherche **Tavily** et lit la page web/Facebook via **Jina Reader** pour construire un `contexte_web` léger.
3. **Double passe IA (Claude)**
   * **Agent IA 1 – Décideur et contacts** : vérifie s'il s'agit d'un établissement d'enseignement/formation, classe le `Type` et les `Domaines`, identifie le décideur (nom, fonction, niveau de confiance `haute`/`moyenne`/`faible`/`aucune` + source URL exacte), l'e-mail, Facebook et WhatsApp.
   * **Agent IA 2 – Rentrée et inscriptions** : recherche la prochaine date de rentrée/session et les inscriptions annoncées (avec source exacte et rejet des annonces périmées).
4. **Création dans Airtable**
   * Assemble les enregistrements par lots de 10 (`typecast: true`).
   * Assigne `Statut = À auditer` (ou `Hors cible` si l'Agent 1 détecte une entreprise hors éducation/formation).

## Paramètres principaux (`Config`)

| Paramètre | Rôle | Valeur conseillée |
| :--- | :--- | :--- |
| `airtableBaseId` | ID de la base Airtable | Via variable d'environnement / config |
| `airtableTableId` | ID de la table `Établissements` | Via variable d'environnement / config |
| `tavilyApiKey` | Clé API Tavily | Via variable / secret (ne **jamais** commiter en clair) |
| `villeCible` | Ville filtrée | `'Lomé'` |
| `limiteTotale` | Plafond de fiches (`> 0` = mode test rapide) | `10` ou `15` en test, `0` en prod |
| `decouverteAuto` | Active la découverte de sous-catégories | `true` |

## Credentials requis dans n8n

* **Airtable Personal Access Token** (`airtableTokenApi`)
* **Anthropic API** (`anthropicApi`) — pour `Claude (A1)` et `Claude (A2)`
* **Clé Tavily** (`tavily.com`) — à injecter dans `Config` (hors versionnage Git)

## Points de vigilance / Sécurité

* Retirer toute clé `tavilyApiKey` en clair ainsi que les IDs Airtable réels avant chaque `git push`.
* Le nœud `Lire fiche + recherche web` utilise `this.helpers.httpRequest` dans un Code node (autorisé par défaut dans n8n).