# Architecture — AdsToSales Automations (n8n)

Ce document décrit l'architecture globale des trois workflows **n8n** du dépôt, leurs dépendances externes et le flux de données entre la collecte B2B, l'audit automatisé et la qualification WhatsApp.

## Vue d'ensemble du pipeline

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    02. PROSPECTION (Go Africa Online)                   │
│  Config → Lecture Airtable (anti-doublons) → Scraping par lots          │
│         → Enrichissement (Tavily + Jina Reader)                         │
│         → Double passe IA (Claude A1 : décideur / Claude A2 : rentrée)  │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │ Lots de 10 (Statut = "À auditer")
                                    ▼
                         ┌─────────────────────┐
                         │  Airtable           │
                         │  (Établissements)   │
                         └──────────┬──────────┘
                                    │ AND(Statut='À auditer', Audits=BLANK())
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    03. AUDIT DE PRÉSENCE EN LIGNE                       │
│  Accueil / Inscription / Tarifs → PageSpeed Mobile → Google Places      │
│  → Scoring déterministe (WEB / MAP / PAR)                               │
│  → Analyse IA (OpenAI gpt-4.1) + Vérification stricte des citations     │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │ Création fiche Audit + maj Établissement
                                    ▼
                         ┌─────────────────────┐
                         │  Airtable (Audits)  │◄── Revue manuelle (FB1–FB6)
                         └─────────────────────┘

───────────────────────────────────────────────────────────────────────────

┌─────────────────────────────────────────────────────────────────────────┐
│               01. ACCUEIL & QUALIFICATION WHATSAPP                      │
│  WhatsApp Trigger → Switch1 (audio | text | image)                      │
│    ├─ audio : Download → Whisper (OpenAI)                               │
│    ├─ text  : Détection URL → Extraction og:title / description         │
│    └─ image : Download → Vision (gpt-4o-mini)                           │
│  → AI Agent1 (gpt-5-mini + mémoire 25 msgs + règles STOP/Humain/P1-P3)  │
└──────────────┬───────────────────────────────────────────┬──────────────┘
               │                                           │
               ▼                                           ▼
    ┌─────────────────────┐                     ┌─────────────────────┐
    │  Google Sheets CRM  │                     │  Gmail (Alerte      │
    │  (enregistrer)      │                     │  P1 / P2 / P3)      │
    └─────────────────────┘                     └─────────────────────┘
```

## Détail des briques et flux de données

### 1. Prospection (`workflows/02-prospection-goafrica/`)

* **Entrée** : annuaire Go Africa Online (catégories configurées + découverte auto depuis la page parent).
* **Déduplication** : extraction des IDs déjà enregistrés dans Airtable avant tout scraping détaillé.
* **Sortie** : enregistrements créés dans la table `Établissements` avec `Statut = À auditer` (ou `Hors cible`).

### 2. Audit (`workflows/03-audit-etablissements/`)

* **Entrée** : fiches Airtable `Établissements` filtrées sur `Statut = À auditer` et sans audit lié.
* **Scoring hybride** :
  * **Déterministe** : `WEB1`, `WEB3`–`WEB6`, `MAP1`–`MAP4`, `PAR1`, `PAR3` (code JS + PageSpeed + Google Places).
  * **IA vérifiée** : `WEB2`, `PAR2`, `PAR4` notés par `gpt-4.1`, avec contrôle automatique que chaque citation existe mot pour mot dans le corpus normalisé.
  * **Manuel** : `FB1`–`FB6` (laissés vides pour revue humaine Facebook).
* **Sortie** : fiche créée dans `Audits` (avec champ `Preuves (auto)`) et enrichissement éventuel de la fiche `Établissements`.

### 3. Qualification WhatsApp (`workflows/01-whatsapp-qualification/`)

* **Entrée** : webhook **WhatsApp Cloud API** (texte, lien, vocal, image).
* **Traitement** : normalisation multimodale puis passage à `AI Agent1` avec contexte horaire (`Africa/Lome`) et mémoire de session par numéro.
* **Sortie** :
  * Réponse WhatsApp courte et adaptée au prospect (aucune donnée interne exposée).
  * Mise à jour Google Sheets (`enregistrer_prospect1`) et alerte commerciale Gmail (`notifier_commercial1`) avec scoring interne (`P1` / `P2` / `P3`).

## Couche interface (prévue)

Le dossier `demo-ui/whatsapp-simulator/` accueillera un simulateur à deux volets (vue prospect WhatsApp à gauche, console interne CRM/scoring à droite) capable de fonctionner en mode mock ou via un webhook n8n dédié (`dry_run: true`).