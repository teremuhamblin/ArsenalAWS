<div align="center">

# 🛡️ ArsenalAWS

### *AWS Sécurité — Défense · Offense · Audit*

[![License](https://img.shields.io/badge/License-Apache_2.0-blue?style=for-the-badge&logo=apache&logoColor=white)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com)
[![Language](https://img.shields.io/badge/Language-Français-0055A4?style=for-the-badge&logo=translate&logoColor=white)](#)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge&logo=github&logoColor=white)](#-contribuer)
[![Stars](https://badgen.net/github/stars/teremuhamblin/ArsenalAWS?style=for-the-badge&icon=github)](https://github.com/teremuhamblin/ArsenalAWS/stargazers)
[![Last Commit](https://badgen.net/github/last-commit/teremuhamblin/ArsenalAWS?style=for-the-badge&icon=github)](https://github.com/teremuhamblin/ArsenalAWS/commits)

**Boîte à outils complète pour la sécurité des environnements AWS**
*Hardening · Pentest · Émulation adversaire · Conformité · Forensique · DevSecOps*

</div>

---

## 📑 Sommaire

> Navigation rapide — cliquez sur une section pour y accéder directement.

| # | Section | Objectif | Outils clés |
|:---:|---------|----------|-------------|
| 1 | [🛡️ Défensif](#️-défensif) | Hardening, audit, inventaire | Prowler · ScoutSuite |
| 2 | [⚔️ Offensif](#️-offensif) | Pentest & attaque | Pacu · CloudGoat |
| 3 | [🟣 Purple Team](#-purple-team--émulation-adversaire) | Émulation adversaire | Atomic Red Team |
| 4 | [🔄 Audit continu](#-audit-de-sécurité-continu) | Conformité & monitoring | CloudCustodian |
| 5 | [🔍 DFIR](#-forensique-et-réponse-à-incident-dfir) | Forensique & réponse | TrailScraper |
| 6 | [💻 DevSecOps](#-devsecops--sécurité-du-développement) | Sécurité du code | Checkov · iam-lint |
| 7 | [🪣 Audit S3](#-audit-des-buckets-s3) | Buckets S3 | — |
| 8 | [🎓 Formation](#-formation) | Apprentissage | — |
| 9 | [🤝 Contribuer](#-contribuer) | PR & open source | — |
| 10 | [📜 Licence](#-licence--copyright) | Apache-2.0 | — |

---

## 🗺️ Vue d'ensemble

> Architecture logique de l'Arsenal : chaque domaine couvre une phase du cycle de sécurité AWS.

```mermaid
flowchart LR
    A["🛡️ ArsenalAWS"]:::core --> B["🛡️ Défensif"]:::def
    A --> C["⚔️ Offensif"]:::off
    A --> D["🟣 Purple Team"]:::pur
    A --> E["🔄 Audit continu"]:::aud
    A --> F["🔍 DFIR"]:::dfir
    A --> G["💻 DevSecOps"]:::dev

    B --> B1["Prowler · ScoutSuite · CloudMapper"]
    C --> C1["Pacu · CloudGoat"]
    D --> D1["Atomic Red Team"]
    E --> E1["CloudCustodian · Pacbot"]
    F --> F1["TrailScraper · CloudTracker"]
    G --> G1["iam-lint · Checkov"]

    classDef core fill:#FF9900,stroke:#232F3E,stroke-width:2px,color:#232F3E,font-weight:bold
    classDef def fill:#232F3E,stroke:#FF9900,color:#FFFFFF
    classDef off fill:#8B0000,stroke:#FFFFFF,color:#FFFFFF
    classDef pur fill:#6A0DAD,stroke:#FFFFFF,color:#FFFFFF
    classDef aud fill:#0055A4,stroke:#FFFFFF,color:#FFFFFF
    classDef dfir fill:#006400,stroke:#FFFFFF,color:#FFFFFF
    classDef dev fill:#444444,stroke:#FFFFFF,color:#FFFFFF
```

---

## 🛡️ Défensif

> **Objectif :** réduire la surface d'attaque et détecter les mauvaises configurations avant les attaquants.

Hardening, évaluation de sécurité et inventaire des ressources AWS.

| Outil | Usage |
|-------|-------|
| **Prowler** | Audit de conformité multi-frameworks (CIS, GDPR, HIPAA) |
| **ScoutSuite** | Évaluation multi-cloud de la posture de sécurité |
| **CloudMapper** | Visualisation et analyse de l'environnement AWS |

---

## ⚔️ Offensif

> **Objectif :** simuler des attaques réelles pour valider les défenses en place.

Pentest et attaque des environnements AWS.

| Outil | Usage |
|-------|-------|
| **Pacu** | Framework d'exploitation AWS post-exploitation |
| **CloudGoat** | Scénarios d'environnements vulnérables par design |

---

## 🟣 Purple Team — Émulation Adversaire

> **Objectif :** combiner attaque et défense pour mesurer l'efficacité réelle des détections.

- Exécution de techniques adversaires reproductibles avec **Atomic Red Team**.
- Validation des règles de détection et des alertes CloudTrail / GuardDuty.
- Boucle d'amélioration continue entre équipes offensive et défensive.

```mermaid
flowchart LR
    A["🎯 Technique adversaire"] --> B["🧪 Exécution contrôlée"]
    B --> C["📡 Détection ?"]
    C -->|Oui| D["✅ Règle validée"]
    C -->|Non| E["🔧 Correction détective"]
    E --> B
```

---

## 🔄 Audit de Sécurité Continu

> **Objectif :** garantir une conformité permanente, pas seulement ponctuelle.

- **CloudCustodian** — règles de gouvernance et remédiation automatisée.
- **Pacbot** — plateforme de conformité et de suivi des violations.
- Intégration possible en CI/CD pour un monitoring en temps réel.

---

## 🔍 Forensique et Réponse à Incident (DFIR)

> **Objectif :** reconstituer les incidents et préparer la réponse.

| Outil | Usage |
|-------|-------|
| **TrailScraper** | Extraction et analyse des logs CloudTrail |
| **CloudTracker** | Détection des privilèges IAM effectifs |

---

## 💻 DevSecOps — Sécurité du Développement

> **Objectif :** déplacer la sécurité en amont du cycle de développement (*shift-left*).

- **iam-lint** — validation statique des politiques IAM.
- **Checkov** — analyse Infrastructure-as-Code (Terraform, CloudFormation).
- Intégration en pipeline : scan automatique à chaque *pull request*.

---

## 🪣 Audit des Buckets S3

> **Objectif :** éliminer la cause n°1 de fuites de données sur AWS.

- Détection des buckets publics et des permissions trop permissives.
- Vérification du chiffrement au repos et des politiques de cycle de vie.
- Contrôle de l'activation des logs d'accès serveur et du versioning.

---

## 🎓 Formation

> **Objectif :** monter en compétence sur la sécurité AWS de façon pratique.

- 📚 Ressources d'apprentissage et laboratoires guidés.
- 🧪 Environnements d'entraînement sûrs (comptes sandbox dédiés).
- 🏆 Exercices inspirés des certifications AWS Security Specialty.

---

## 🤝 Contribuer

> Les contributions sont **bienvenues** ! Envoyez une PR en veillant à ce que l'outil soit open source.

```mermaid
flowchart LR
    A["🍴 Fork"] --> B["🌿 Branche"]
    B --> C["✏️ Modification"]
    C --> D["📤 Pull Request"]
    D --> E["👀 Revue"]
    E --> F["✅ Merge"]
```

**Bonnes pratiques :**
```text
- Documentez chaque outil ajouté (usage, prérequis, limites).
- Respectez la structure des sections existantes.
- Vérifiez que la licence de l'outil est compatible Apache-2.0.
```

---

## 📜 Licence & Copyright

<div align="center">

**Copyright © 2026 — ArsenalAWS Sécurité**

*Distribué sous licence* [**Apache-2.0**](LICENSE)

*Crédit original :* **TheMadDoG.tmdg** ⭐

</div>

---

<div align="center">

**⭐ Si ce dépôt vous est utile, pensez à le starer ! ⭐**

</div>
