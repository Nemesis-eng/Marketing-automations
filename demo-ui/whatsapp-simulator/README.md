# Simulateur WhatsApp & Console CRM (AdsToSales)

Interface de démonstration autonome à deux volets (`index.html`) permettant de présenter et tester le workflow **01 — Accueil & Qualification WhatsApp** sans envoyer de messages réels sur WhatsApp ni polluer la feuille Google Sheets de production.

## Ce que montre l'interface

* **Volet gauche — Simulateur WhatsApp (côté prospect)**

  * Scénarios rapides en un clic : *Texte*, *Lien d'article*, *Vocal simulé*, *Image + légende*, *Demander un humain*, *Envoyer STOP*.
  * Interrupteur `Simuler Hors Horaires (Africa/Lome)` pour vérifier le comportement de l'accueil hors horaires ouvrés.
  * Rendu fidèle aux contraintes du prompt : messages courts, aucune donnée interne ni score affiché au prospect.

* **Volet droit — Console interne AdsToSales (côté commercial)**

  * Fiche prospect mise à jour en direct (`Prénom`, `Projet`, `Zone`, `Budget`, `Délai`, `Étape`, `Hors horaires`).
  * Badge de scoring interne calculé dynamiquement : `Chaud (P1)`, `Tiède (P2)`, `À qualifier (P3)`.
  * Trace multimodale montrant les données extraites avant le passage à `AI Agent1`.
  * Aperçu de l'e-mail d'alerte `notifier_commercial1`.

## Utilisation

### 1. Mode démo local (par défaut)

Ouvrez simplement `index.html` dans votre navigateur. Aucune installation, dépendance ni clé API n'est requise.

### 2. Mode Webhook n8n (optionnel)

Renseignez l'URL d'un webhook **n8n** dédié dans le champ **Mode Webhook n8n** en bas à droite. L'interface envoie une requête `POST` JSON :

```json
{
  "dry_run": true,
  "simulatedType": "text",
  "simulatedText": "Bonjour, je cherche un terrain à Agoè...",
  "horsHoraires": false
}
```

Réponse JSON attendue du webhook :

```json
{
  "reply": "Réponse de l'agent WhatsApp...",
  "notify": false
}
```

> **Conseil sécurité** : si vous branchez un webhook n8n de test, désactivez l'envoi WhatsApp réel et l'écriture en base de production lorsque `dry_run` vaut `true`.