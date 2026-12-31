# 03 — Audit de présence en ligne des établissements (Airtable) - v2

Workflow **n8n** d'audit automatisé de la présence digitale des établissements (`Statut = À auditer` sans audit lié dans **Airtable**), combinant vérifications techniques déterministes, APIs Google (**Places** + **PageSpeed**) et synthèse IA avec **vérification stricte des citations**.

## Fonctionnement

1. **Sélection sans doublons**
   * Recherche dans la table `Établissements` les enregistrements correspondant à la formule `AND({Statut}='À auditer', {Audits}=BLANK())`, limités par `Config.batchSize` (ex. `10` en test).
2. **Collecte technique multi-sources**
   * Télécharge la page d'accueil (`Accueil`), la page d'inscription (`Page inscription`) et la page tarifs/formations (`Page tarifs ou formations`) si disponibles.
   * Appelle **Google PageSpeed Insights** (`strategy=mobile`, `category=performance`).
   * Appelle **Google Places API (v1)** (`searchText`) avec correspondance stricte par téléphone ou `nom + distance <= 3 km`.
3. **Scoring déterministe & préparation du corpus (`Scoring`)**
   * Échelle : `0` (absent), `1` (partiel), `2` (satisfaisant), `-1` (non vérifiable / N/V).
   * Remplit automatiquement `WEB1`–`WEB6`, `MAP1`–`MAP4`, `PAR1`–`PAR4`.
   * Les critères **`FB1`–`FB6`** restent volontairement vides pour **audit Facebook manuel**.
4. **Analyse IA encadrée (`OpenAI` — `gpt-4.1`)**
   * Note uniquement `WEB2`, `PAR2`, `PAR4` si le site est lisible.
   * **Garde-fou anti-hallucination (`Assembler audit`)** : toute note `>= 1` exige une citation exacte retrouvée dans le corpus normalisé ; sinon la note retombe automatiquement à `-1`.
   * Produit un brouillon de restitution : *Point fort*, *3 constats*, *3 recommandations*, *prochaine étape*.
5. **Écriture dans Airtable**
   * Crée la fiche dans la table `Audits` (avec le champ texte long **`Preuves (auto)`**).
   * Met à jour la fiche `Établissements` si de nouvelles données fiables ont été détectées (ex. e-mail, WhatsApp, lien Facebook, bouton WhatsApp, site découvert via Google Maps).

## Grille de critères

* **Site web (`WEB1`–`WEB6`)** : adaptation mobile, clarté des formations (IA), contacts sur l'accueil, formulaire/démarche, vitesse mobile PageSpeed, fraîcheur des dates.
* **Google Maps (`MAP1`–`MAP4`)** : existence/revendication, complétude (horaires/téléphone/site), photos, réponses aux avis (non vérifiable via API).
* **Parcours d'inscription (`PAR1`–`PAR4`)** : lien d'inscription, tarifs connus (IA), canal rapide cliquable (WhatsApp/tél), prochaine étape claire (IA).
* **Facebook (`FB1`–`FB6`)** : laissé vide (revue humaine).

## Credentials requis dans n8n

* **Airtable Personal Access Token** (`airtableTokenApi`)
* **OpenAI API** (`openAiApi`) — modèle défini dans `Config.model` (par défaut `gpt-4.1`)
* **Google Places API** (`httpHeaderAuth` avec l'en-tête `X-Goog-Api-Key`)
* **Google PageSpeed API** (`httpQueryAuth` avec le paramètre `key`)

## Points de vigilance / Limites connues

* Dans Airtable (table `Audits`), créer le champ texte long **`Preuves (auto)`** avant le premier lancement.
* Les requêtes visant `https://aucun-site.invalid` échouent **volontairement** lorsqu'un établissement n'a pas de site web (ou pas de page inscription/tarifs) : ce comportement est normal et géré via `onError: continueRegularOutput`.
* Les constats et recommandations générés sont des **brouillons** à relire avant envoi à l'établissement.