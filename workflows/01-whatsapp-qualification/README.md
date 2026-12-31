# 01 — Accueil & Qualification WhatsApp (Multimodal)

Workflow **n8n** d'accueil, de qualification et de pré-scoring de prospects entrants via **WhatsApp Cloud API**, basé sur un agent IA conversationnel (*« le robot accueille, l'humain conclut »*).

## Fonctionnalités

* **Routeur multimodal (`Switch1`)** : gère les messages `audio` (transcription OpenAI), `text` (détection d'URL + extraction `og:title` / `description`) et `image` (analyse visuelle `gpt-4o-mini`).
* **Agent IA (`AI Agent1`)** : mémoire de conversation par numéro (`contextWindowLength: 25`), adaptation automatique aux horaires ouvrés (`Africa/Lome`, lun-ven 8h-18h).
* **Règles métier intégrées** :
  * Gestion immédiate de `STOP` / désinscription.
  * Transfert immédiat vers un conseiller humain sur demande.
  * Collecte de 5 informations clés : *Projet*, *Zone*, *Budget (FCFA)*, *Délai*, *Prénom*.
  * Scoring de priorité interne (jamais affiché au prospect) : `Chaud (P1)`, `Tiède (P2)`, `À qualifier (P3)`.
* **Actions CRM & Alerte** :
  * `enregistrer_prospect1` : ajout / mise à jour dans Google Sheets (clé : `Numero`).
  * `notifier_commercial1` : alerte e-mail HTML envoyée au commercial via Gmail.

## Credentials requis dans n8n

* **WhatsApp Trigger API** (`whatsAppTriggerApi`) & **WhatsApp Cloud API** (`whatsAppApi`)
* **OpenAI API** (`openAiApi`) — modèles `gpt-4o-mini` (vision), Whisper (audio) et `gpt-5-mini` (agent)
* **Gmail OAuth2** (`gmailOAuth2`) — pour `notifier_commercial1`
* **Google Sheets OAuth2** (`googleSheetsOAuth2Api`) — pour `enregistrer_prospect1`

## Colonnes attendues dans Google Sheets

`Date` | `Numero` | `Prénom` | `Projet` | `Zone` | `Budget` | `Délai` | `Score Priorité` | `Hors horaires` | `Etape` | `Prochaine action`

## Points de vigilance / Correctifs avant mise en prod

1. **Sécurité & portabilité** : remplacer l'e-mail destinataire (`COMMERCIAL_ALERT_EMAIL`), le `phoneNumberId` WhatsApp (`WHATSAPP_PHONE_NUMBER_ID`), l'ID de feuille Google Sheets (`GOOGLE_SHEETS_DOCUMENT_ID`) et le préfixe de session mémoire (`test4_` → `session_`).
2. **Nœud `Récupérer article`** : ne pas envoyer d'authentification `httpHeaderAuth` sur des URLs externes arbitraires.
3. **Nœud `Code in JavaScript`** : utiliser une extraction défensive pour l'analyse d'image afin d'éviter une `TypeError` si le format de réponse OpenAI évolue.
4. **Nœud `Transcribe a recording1`** : vérifier dans n8n que le champ d'entrée binaire correspond bien au binaire produit par `HTTP Request audio` (généralement `data`).

## Fichiers du dossier

* `whatsapp-qualification-template.json` : export n8n nettoyé et paramétrable.
* `system-prompt.example.md` : prompt système de référence (adaptable multi-secteur).