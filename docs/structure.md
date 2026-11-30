# 📁 Structure du Dépôt
— ArsenalAWS

<div align="center">

**Organisation et organisation des fichiers du projet**

[![Version](https://img.shields.io/badge/Version-1.0.0-brightgreen?style=for-the-badge&logo=git&logoColor=black)](#-historique-des-versions)
[![Status](https://img.shields.io/badge/Status-Initiale-brightgreen?style=for-the-badge&logo=github&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-Apache_2.0-brighgreen?style=for-the-badge&logo=apache&logoColor=black)](LICENSE)

*Document de référence : toute évolution de l'arborescence doit être reflétée ici.*

</div>

---

## 📑 Sommaire

| # | Section | Contenu |
|:---:|---------|---------|
| 1 | [🌳 Arborescence](#-arborescence) | Vue complète du dépôt |
| 2 | [📄 Description des fichiers](#-description-des-fichiers) | Rôle de chaque fichier |
| 3 | [🧭 Conventions de nommage](#-conventions-de-nommage) | Règles d'organisation |
| 4 | [🗺️ Évolutions prévues](#️-évolutions-prévues) | Roadmap structurelle |
| 5 | [🕓 Historique des versions](#-historique-des-versions) | Changements par version |

---

## 🌳 Arborescence

> **Version 1.0.0 — Initiale** : structure minimale avec le strict nécessaire.

```text
ArsenalAWS/
│
├── README.md              # 📖 Documentation principale du projet
├── LICENSE                # 📜 Licence Apache-2.0
└── docs/
    ├── structure.md           # 📁 Ce fichier — organisation du dépôt
│
└── .github/               # ⚙️ Configuration et gouvernance GitHub
    ├── CONTRIBUTING.md    # 🤝 Guide de contribution
    ├── SECURITY.md        # 🔒 Politique de signalement des vulnérabilités
    └── CODE_OF_CONDUCT.md # 📜 Code de conduite de la communauté
```

---

## 📄 Description des fichiers

> Chaque fichier a un rôle précis dans la gouvernance du projet.

| Fichier | Emplacement | Rôle |
|---------|-------------|------|
| `README.md` | Racine | Présentation de l'Arsenal, sommaire, vue d'ensemble des domaines de sécurité AWS |
| `LICENSE` | Racine | Texte intégral de la licence **Apache-2.0** |
| `structure.md` | `docs/` | Documentation de l'organisation du dépôt (ce fichier) |
| `CONTRIBUTING.md` | `.github/` | Processus de contribution (fork → branche → PR → revue → merge) |
| `SECURITY.md` | `.github/` | Procédure de divulgation responsable des failles |
| `CODE_OF_CONDUCT.md` | `.github/` | Règles de comportement au sein de la communauté |

---

## 🧭 Conventions de nommage

> Appliquer ces règles garantit un dépôt cohérent à mesure qu'il grandit.

| Élément | Convention | Exemple |
|---------|------------|---------|
| **Fichiers racine** | `MAJUSCULES.md` pour les fichiers de gouvernance | `README.md`, `LICENSE` |
| **Dossiers de domaine** | Minuscules, tirets | `defensive/`, `purple-team/` |
| **Documentation outil** | Un fichier `.md` par outil | `prowler.md`, `pacu.md` |
| **Workflows CI/CD** | `.github/workflows/<nom>.yml` | `lint-markdown.yml` |
| **Langue** | Français pour tout le contenu | — |

---

## 🗺️ Évolutions prévues

> Roadmap structurelle alignée sur la croissance du projet.

```mermaid
flowchart LR
    A["📦 v1.0.0<br/>Initiale"]:::now --> B["📦 v1.1.0<br/>Dossiers outils"]:::next
    B --> C["📦 v1.2.0<br/>Workflows CI/CD"]:::future
    C --> D["📦 v2.0.0<br/>Docs par outil"]:::future

    classDef now fill:#FF9900,stroke:#232F3E,stroke-width:2px,color:#232F3E,font-weight:bold
    classDef next fill:#232F3E,stroke:#FF9900,color:#FFFFFF
    classDef future fill:#444444,stroke:#FFFFFF,color:#FFFFFF
```

| Version | Évolution | Contenu ajouté |
|---------|-----------|----------------|
| `v1.1.0` | Dossiers outils par domaine | `defensive/`, `offensive/`, `purple-team/`, `audit-continu/`, `dfir/`, `devsecops/`, `audit-s3/`, `formation/` |
| `v1.2.0` | Workflows GitHub Actions | CI/CD, lint Markdown, validation des liens |
| `v2.0.0` | Documentation détaillée par outil | Un fichier `.md` par outil avec exemples d'utilisation |

---

## 🕓 Historique des versions

| Version | Date | Changements |
|---------|------|-------------|
| `1.0.0` | 2026-11-30 | 🎉 Structure initiale : `README.md`, `LICENSE`, `structure.md`, dossier `.github/` complet |

---

<div align="center">

**📌 Ce fichier évolue avec le dépôt — pensez à le mettre à jour à chaque nouvelle arborescence.**

*Copyright © 2026 — ArsenalAWS Sécurité · Crédit original : TheMadDoG.tmdg*

</div>
