# 📁 Structure du Dépôt — ArsenalAWS

<div align="center">

**Organisation des fichiers du projet**

[![Version](https://img.shields.io/badge/Version-1.1.0--pre--release-FF9900?style=for-the-badge&logo=git&logoColor=black)](#-historique-des-versions)
[![Status](https://img.shields.io/badge/Status-Pre_release-orange?style=for-the-badge&logo=github&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-Apache_2.0-FF9900?style=for-the-badge&logo=apache&logoColor=black)](../LICENSE)

*Document de référence : toute évolution de l'arborescence doit être reflétée ici.*

</div>

---

## 📑 Sommaire

| # | Section | Contenu |
|:---:|---------|---------|
| 1 | [🌳 Arborescence](#-arborescence) | Vue complète du dépôt |
| 2 | [📂 Domaines outils](#-domaines-outils) | Les 8 dossiers de la v1.1.0 |
| 3 | [📄 Description des fichiers](#-description-des-fichiers) | Rôle de chaque fichier |
| 4 | [🧭 Conventions de nommage](#-conventions-de-nommage) | Règles d'organisation |
| 5 | [🗺️ Évolutions prévues](#️-évolutions-prévues) | Roadmap structurelle |
| 6 | [🕓 Historique des versions](#-historique-des-versions) | Changements par version |

---

## 🌳 Arborescence

> **Version 1.1.0 pre-release** : dossiers outils par domaine, référentiel `OUTILS.md`
> et documentation transversale regroupée dans `docs/`.

```text
ArsenalAWS/
│
├── README.md              # 📖 Documentation principale du projet
├── LICENSE                # 📜 Licence Apache-2.0
├── OUTILS.md              # 🧰 Référentiel complet des outils (natifs AWS + open source)
│
├── docs/                  # 📚 Documentation transversale du projet
│   └── structure.md       # 📁 Ce fichier — organisation du dépôt
│
├── defensive/             # 🛡️ Hardening, audit, inventaire
│   └── README.md
├── offensive/             # ⚔️ Pentest & attaque
│   └── README.md
├── purple-team/           # 🟣 Émulation adversaire
│   └── README.md
├── audit-continu/         # 🔄 Conformité & monitoring
│   └── README.md
├── dfir/                  # 🔍 Forensique & réponse à incident
│   └── README.md
├── devsecops/             # 💻 Sécurité du développement
│   └── README.md
├── audit-s3/              # 🪣 Audit des buckets S3
│   └── README.md
├── formation/             # 🎓 Apprentissage
│   └── README.md
│
└── .github/               # ⚙️ Configuration et gouvernance GitHub
    ├── CONTRIBUTING.md    # 🤝 Guide de contribution
    ├── SECURITY.md        # 🔒 Politique de signalement des vulnérabilités
    └── CODE_OF_CONDUCT.md # 📜 Code de conduite de la communauté
```

---

## 📂 Domaines outils

> Chaque domaine correspond à une section du README principal et contient ses fiches outils.

| Dossier | Domaine | Couleur badge | Outils référencés |
|---------|---------|---------------|-------------------|
| `defensive/` | 🛡️ Défensif | `#232F3E` | Prowler · ScoutSuite · CloudMapper |
| `offensive/` | ⚔️ Offensif | `#8B0000` | Pacu · CloudGoat |
| `purple-team/` | 🟣 Purple Team | `#6A0DAD` | Atomic Red Team |
| `audit-continu/` | 🔄 Audit continu | `#0055A4` | CloudCustodian · Pacbot |
| `dfir/` | 🔍 DFIR | `#006400` | TrailScraper · CloudTracker |
| `devsecops/` | 💻 DevSecOps | `#444444` | iam-lint · Checkov |
| `audit-s3/` | 🪣 Audit S3 | `#FF9900` | — |
| `formation/` | 🎓 Formation | `#0055A4` | — |

Chaque dossier contient un `README.md` d'amorçage avec : badge du domaine, tableau des outils (fiches 🔜 à venir), et rappel des règles de contribution.

---

## 📄 Description des fichiers

> Chaque fichier a un rôle précis dans la gouvernance du projet.

| Fichier | Emplacement | Rôle |
|---------|-------------|------|
| `README.md` | Racine | Présentation de l'Arsenal : sommaire, vue d'ensemble des domaines, référentiel outils, structure — en-tête avec badges harmonisés (version, licence, plateforme, langue) |
| `LICENSE` | Racine | Texte intégral de la licence **Apache-2.0** |
| `OUTILS.md` | Racine | 🧰 **Référentiel transversal des outils** : natifs AWS et open source, couvrant Hardening, Conformité/CSPM, Pentest, DevSecOps et DFIR |
| `structure.md` | `docs/` | Documentation de l'organisation du dépôt (ce fichier) |
| `<domaine>/README.md` | 8 dossiers | Amorçage de chaque domaine outils (v1.1.0) |
| `CONTRIBUTING.md` | `.github/` | Processus de contribution (fork → branche → PR → revue → merge) |
| `SECURITY.md` | `.github/` | Procédure de divulgation responsable des failles |
| `CODE_OF_CONDUCT.md` | `.github/` | Règles de comportement au sein de la communauté |

---

## 🧭 Conventions de nommage

> Appliquer ces règles garantit un dépôt cohérent à mesure qu'il grandit.

| Élément | Convention | Exemple |
|---------|------------|---------|
| **Fichiers racine** | `MAJUSCULES.md` pour la gouvernance et les référentiels | `README.md`, `LICENSE`, `OUTILS.md` |
| **Dossier documentation** | `docs/` pour la documentation transversale | `docs/structure.md` |
| **Dossiers de domaine** | Minuscules, tirets | `defensive/`, `purple-team/`, `audit-continu/` |
| **Documentation outil** | Un fichier `.md` par outil, minuscules, tirets | `prowler.md`, `atomic-red-team.md` |
| **Workflows CI/CD** | `.github/workflows/<nom>.yml` | `lint-markdown.yml` |
| **Langue** | Français pour tout le contenu | — |

---

## 🗺️ Évolutions prévues

> Roadmap structurelle alignée sur la croissance du projet.

```mermaid
flowchart LR
    A["📦 v1.0.0<br/>Initiale"]:::done --> B["📦 v1.1.0<br/>Dossiers outils<br/>+ OUTILS.md<br/>+ docs/"]:::now
    B --> C["📦 v1.2.0<br/>Workflows CI/CD"]:::future
    C --> D["📦 v2.0.0<br/>Docs par outil"]:::future

    classDef done fill:#006400,stroke:#FFFFFF,color:#FFFFFF
    classDef now fill:#FF9900,stroke:#232F3E,stroke-width:2px,color:#232F3E,font-weight:bold
    classDef future fill:#444444,stroke:#FFFFFF,color:#FFFFFF
```

| Version | Évolution | Statut |
|---------|-----------|--------|
| `v1.1.0` | Dossiers outils par domaine (8 domaines) + référentiel `OUTILS.md` + dossier `docs/` | 🟡 **Pre-release — en cours** |
| `v1.2.0` | Workflows GitHub Actions (CI/CD, lint Markdown, validation des liens) | ⚪ Planifié |
| `v2.0.0` | Documentation détaillée par outil (fiches complètes avec exemples, éclatement d'`OUTILS.md` en fiches par domaine) | ⚪ Planifié |

---

## 🕓 Historique des versions

| Version | Date | Changements |
|---------|------|-------------|
| `1.1.0-pre.4` | 2026-11-30 | 🎨 Synchronisation avec le README finalisé : badge Langue harmonisé (fond clair, texte noir, logo `googletranslate`), description README mise à jour |
| `1.1.0-pre.3` | 2026-11-30 | 📚 Déplacement de `structure.md` vers `docs/` — création du dossier documentation transversale |
| `1.1.0-pre.2` | 2026-11-30 | 🧰 Ajout du référentiel `OUTILS.md` à la racine (outils natifs AWS + open source sur 5 domaines) |
| `1.1.0-pre.1` | 2026-11-30 | 📂 Ajout des 8 dossiers outils par domaine avec `README.md` d'amorçage chacun |
| `1.0.0` | 2026-11-30 | 🎉 Structure initiale : `README.md`, `LICENSE`, `structure.md`, dossier `.github/` complet |

---

<div align="center">

**📌 Ce fichier évolue avec le dépôt — pensez à le mettre à jour à chaque nouvelle arborescence.**

*Copyright © 2026 — ArsenalAWS Sécurité · Crédit original : TheMadDoG.tmdg*

</div>
