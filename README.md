# 🚀 GreatOS — Closed Alpha (PersonalOS V3)

Bienvenue sur le dépôt de distribution et de contrôle distant de **GreatOS (PersonalOS V3)** pour la phase de test **Alpha Privée**.

---

## 📦 Télécharger la Version Alpha

### GreatOS 1.1-alpha

- **Archive complète (Windows 10/11) :** [Télécharger GreatOS-Alpha-Privee-20261203.zip](https://github.com/carlwilliamdgm/greatos-alpha/releases/download/v1.1-alpha/GreatOS-Alpha-Privee-20261203.zip)
- **Somme de contrôle SHA-256 :** [GreatOS-Alpha-Privee-20261203.zip.sha256](https://github.com/carlwilliamdgm/greatos-alpha/releases/download/v1.1-alpha/GreatOS-Alpha-Privee-20261203.zip.sha256)
- **SHA-256 :** `87aa6d428e2b9e73f7ad439d2ca498345ef7f14d846d8a9c2259cd40c599ed36`

> Les installations antérieures doivent installer ce paquet 1.1 pour recevoir la nouvelle clé publique de contrôle distant. Vérifiez le SHA-256 avant extraction.

### Version précédente

La [release v1.0-alpha](https://github.com/carlwilliamdgm/greatos-alpha/releases/tag/v1.0-alpha) reste disponible.

---

## 📖 Documentation & Guides du Testeur

1. **[Guide du Testeur Alpha (PDF)](https://github.com/carlwilliamdgm/greatos-alpha/blob/main/GUIDE_TESTEUR_ALPHA_PRIVEE.pdf)** : Procédure pas-à-pas, prérequis et les 5 scénarios de test.
2. **[Questionnaire de Retour & Recette (PDF)](https://github.com/carlwilliamdgm/greatos-alpha/blob/main/QUESTIONNAIRE_RETOUR_ALPHA.pdf)** : Grille de feedback pour remonter vos observations.
3. **[Modèle d'Invitation (PDF)](https://github.com/carlwilliamdgm/greatos-alpha/blob/main/MESSAGE_INVITATION_TESTEURS_ALPHA.pdf)** : Synthèse de l'invitation testeur.

---

## ⚡ Démarrage Rapide

1. Téléchargez l'archive `GreatOS-Alpha-Privee-20261203.zip`.
2. Extrayez-la dans un dossier local (ex: `%LOCALAPPDATA%\GreatOS-Alpha`).
3. Double-cliquez sur **`Setup.cmd`**.
4. Suivez les instructions interactives (téléchargement transparent de Python 3.12, Node.js et dépendances).
5. Lancez GreatOS depuis le raccourci Bureau !

---

## 🛡️ Contrôle Distant & Transparence

Ce dépôt héberge le fichier de contrôle souverain [`alpha_control.json`](https://raw.githubusercontent.com/carlwilliamdgm/greatos-alpha/main/alpha_control.json).  
Chaque client GreatOS vérifie périodiquement la validité de l'évaluation et la disponibilité de mises à jour.