<div align="center">

# 💼 Portfolio — Mathys Tournayre

**Portfolio personnel & CV en ligne** — design moderne, animations, assistant de contact intelligent, quiz interactif et visualisation 3D.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/fr/docs/Web/JavaScript)
[![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)](https://www.php.net)

</div>

---

## ✨ À propos

Ce dépôt contient le portfolio public de **Mathys Tournayre** : une vitrine en ligne
avec identité visuelle soignée, animations fluides et contenus bilingues (FR/EN).
Il est déployé sur un hébergement mutualisé via un script automatisé.

---

## 🚀 Fonctionnalités

- 🎨 **Design moderne** — animations CSS/JS, transitions fluides, composants réutilisables
- 🤖 **Assistant de contact** — widget intelligent connecté à des endpoints PHP/Discord
- 🧠 **Quiz interactif** — `quiz.html` autonome avec logique de scoring
- 🧊 **Visualisation 3D** — viewer de modèles STL (voitures, objets…)
- 🌍 **Bilingue FR/EN** — `i18n.js` + pages dédiées
- 📄 **CV en ligne** — versions HTML et PDF (`cv-*`, génération via `gen_pdf.py`)
- ⚙️ **Déploiement OVH** — `deploy-ovh.sh` (SFTP) + `.sftp.json`

---

## 🗂️ Structure

```
├── index.html              # Portfolio principal (animations, assistant, widgets)
├── quiz.html               # Quiz live autonome
├── cv-mathys-tournayre*.html / .pdf   # Curriculum vitae (FR/EN)
├── api/                    # Endpoints PHP (assistant de contact, Discord)
│   └── config.example.php  # Configuration (à copier en config.php, non commité)
├── admin/                  # Panel d'administration
├── img/ · favicon/         # Ressources graphiques
├── content.js · i18n.js    # Contenus & internationalisation
├── deploy-ovh.sh           # Déploiement SFTP vers OVH
└── gen_pdf.py              # Génération des PDF
```

---

## 🛠️ Installation

```bash
# Cloner
git clone https://github.com/Bl3aven/Portfolio.git
cd Portfolio

# Configurer l'API (si besoin de l'assistant)
cp api/config.example.php api/config.php
# → renseigner les constantes Discord

# Déployer (OVH)
./deploy-ovh.sh
```

> ⚠️ `api/config.php` n'est **pas versionné** volontairement (sécurité) — toujours utiliser
> `config.example.php` en local et garder le vrai fichier uniquement sur le serveur.

---

## 🔐 Sécurité

- Secrets API **jamais commités** (`api/config.php` ignoré via `.gitignore`)
- Déploiement SFTP automatisé avec clé/config privée (`.sftp.json`)

---

## 📄 Licence

MIT — contenu du portfolio © Mathys Tournayre.

---

<div align="center">

**Portfolio** — *Code, créativité & ingénierie.*

[🌐 En ligne](https://tournayre.ovh) · [📄 CV](https://tournayre.ovh/cv-mathys-tournayre.html)

</div>
