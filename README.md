# 🛍️ Assistant IA Multimodal & Automatisation de Stock (Chic & Style)

> Un pipeline automatisé sous **n8n** combinant **Agent IA conversationnel (DeepSeek)**, **Transcriptions vocales (Whisper)**, **Synthèse vocale (OpenAI TTS)** et **Google Sheets** pour la gestion intelligente des stocks d'une boutique de prêt-à-porter.

---

## 📸 Aperçu du Workflow

![Architecture du Workflow n8n]![alt text](image.png)

---

## 🌟 Fonctionnalités Principales

- **🤖 Agent IA Assistant (Léa) :**
  - Traitement du langage naturel via **DeepSeek V4 Flash**.
  - Mémoire conversationnelle contextuelle (*Buffer Window Memory* par ID Telegram).
  - Validation explicite obligatoire avant toute modification de stock (*Anti-hallucination & Sécurité*).
- **🎙️ Entrée / Sortie Vocale (Multimodal) :**
  - Transcription automatique des notes vocales Telegram via **OpenAI Whisper**.
  - Dictionnaire métier intégré au prompt Whisper pour réduire les erreurs sur la terminologie de mode.
  - Réponses vocales générées dynamiquement via **OpenAI TTS**.
- **📦 Ingestion Formulaire Produit :**
  - Réception de nouveaux articles via Webhook.
  - Nettoyage et structuration des données via un nœud **JavaScript custom**.
  - Vérification des doublons dans **Google Sheets** avant ajout.
  - Notification automatique à l'administrateur via **Telegram Bot**.
- **🚨 Planificateur d'Alertes Quotidiennes :**
  - Analyse automatique du niveau de stock chaque jour à 10h.
  - Détection et dissociation des articles en *Alerte Stock* et en *Rupture*.
  - Envoi de rapports formatés aux responsables sur Telegram.

---

## 🛠️ Stack Technique

- **Orchestration :** [n8n](https://n8n.io/)
- **LLM & IA :** DeepSeek Chat (`deepseek-v4-flash`), OpenAI Whisper, OpenAI TTS
- **Base de données :** Google Sheets API
- **Communication :** Telegram Bot API
- **Transformations :** JavaScript (Node.js ES6)

---

## 🚀 Comment importer ce workflow dans n8n

1. Clonez ce dépôt ou téléchargez le fichier `workflow_n8n.json`.
2. Dans votre instance n8n, créez un nouveau workflow.
3. Cliquez sur **Import from File** et choisissez `workflow_n8n.json`.
4. Configurez vos clés d'API (Credentials) pour :
   - Telegram Bot API
   - DeepSeek API
   - OpenAI API
   - Google Sheets OAuth2

---

## 🔒 Consignes de Sécurité & Garde-fous

L'agent IA dispose de consignes de sécurité strictes (`System Prompt`) :
- Périmètre limité à la consultation et à la mise à jour des stocks.

  --Merci
- Refus explicite des tâches administratives/comptables externes.
- Redirection vers un formulaire officiel pour l'ajout de nouveaux produits.
