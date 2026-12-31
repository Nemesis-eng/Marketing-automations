# AdsToSales — Automations & Pipeline B2B (n8n)

Dépôt open-source / portfolio regroupant trois workflows **n8n** orientés acquisition, audit et qualification automatisée, conçus dans le cadre d'**AdsToSales** (*« De la publicité à la vente »*) pour des opérations B2B et multi-secteurs (avec exemples et prototypes ciblant l'immobilier et les établissements de formation à Lomé, Togo).

## Architecture du pipeline

```text
[02. Prospection Go Africa] ──► Airtable (Établissements)
              │
              ▼
   [03. Audit en ligne]     ──► Airtable (Audits WEB/MAP/PAR + revue FB)
              │
              ▼
[01. Qualification WhatsApp] ──► Google Sheets (CRM) + Gmail (Alerte P1/P2/P3)
```

## Contenu du dépôt

| Dossier | Rôle | Entrées / Sorties principales |
| :--- | :--- | :--- |
| `workflows/01-whatsapp-qualification/` | Accueil et qualification WhatsApp multimodale (audio, texte, image, lien) avec agent IA, règles `STOP` / transfert humain / hors horaires (`Africa/Lome`) et scoring interne (`P1` / `P2` / `P3`). | Déclencheur WhatsApp → Google Sheets + alerte e-mail Gmail. |
| `workflows/02-prospection-goafrica/` | Collecte par lots sur Go Africa Online, déduplication anti-doublons, enrichissement web (Tavily + Jina Reader) et double passe IA (décideurs/contacts + dates de rentrée). | Annuaire web → Airtable (`Établissements`). |
| `workflows/03-audit-etablissements/` | Audit de présence en ligne sur les fiches `À auditer` sans audit lié : accueil, inscription, tarifs/formations, PageSpeed mobile, Google Places, scoring déterministe (`WEB`/`MAP`/`PAR`) et brouillons IA (`FB1-FB6` laissés manuels). | Airtable (`Établissements`) → Airtable (`Audits`) + mise à jour fiche. |
| `demo-ui/whatsapp-simulator/` | Espace prévu pour le simulateur à deux volets (vue prospect WhatsApp + console interne CRM/scoring). | Mode mock / webhook n8n (`dry_run`). |
| `examples/` | Payloads anonymisés, extrait de feuille de prospects et exemple de sortie d'audit. | Données de démonstration sans PII. |
| `docs/` | Notes d'architecture et check-list de sécurité avant `git push`. | Documentation transverse. |

## Démarrage rapide

1. **Cloner le dépôt** et copier le modèle de variables :

   ```bash
   cp .env.example .env
   ```
2. **Importer les workflows** dans votre instance **n8n** depuis `workflows/` (les exports sont nettoyés : aucun secret, identifiant de base ou adresse personnelle en dur).
3. **Configurer les credentials** dans n8n :
   * **Workflow 01** : WhatsApp Trigger / WhatsApp Cloud API, OpenAI, Gmail OAuth2, Google Sheets OAuth2.
   * **Workflow 02** : Airtable Token, Anthropic, clé Tavily (injectée via configuration/variables).
   * **Workflow 03** : Airtable Token, Anthropic, OpenAI, Google Places (`X-Goog-Api-Key`) et Google PageSpeed (`key`).
4. **Lancer en mode test** (volumes réduits / `limiteTotale` ou `batchSize` bas) avant toute exécution complète.

## Sécurité et bonnes pratiques

Avant chaque commit ou publication, suivez `docs/security-checklist.md` : aucune clé API, jeton, numéro de production, ID de feuille/base réel ni donnée personnelle ne doit figurer dans les JSON versionnés.

## État du projet

* Workflows 01, 02 et 03 : bases fonctionnelles issues de tests et d'itérations terrain, en cours de standardisation multi-secteur.
* Interface `demo-ui/whatsapp-simulator/` : prochaine étape de la feuille de route.