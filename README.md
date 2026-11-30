###### README.md >> markdown
| 📚 AWS Sécurité — Les Bases | Fondamentaux : responsabilité partagée, piliers, services essentiels | [aws-securite-les-bases.md](formation/aws-securite.md) |
<div align="center">

# 🛡️ ArsenalAWS
### **AWS Sécurité**
— *Défense · Offense · Audit* —

---
---

[![Version](https://img.shields.io/badge/Version-1.1.0--pre--release-F5F5F5?style=for-the-badge&logo=git&logoColor=232F3E)](docs/structure.md)

[![License](https://img.shields.io/badge/License-Apache_2.0-F5F5F5?style=for-the-badge&logo=apache&logoColor=232F3E)](LICENSE)

[![Platform](https://img.shields.io/badge/Platform-AWS-F5F5F5?style=for-the-badge&logo=amazonaws&logoColor=232F3E)](https://aws.amazon.com)

[![Language](https://img.shields.io/badge/Langue-Français-F5F5F5?style=for-the-badge&logo=googletranslate&logoColor=232F3E)](README.md)

---

[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge&logo=github&logoColor=red)](.github/CONTRIBUTING.md)

[![Last Commit](https://badgen.net/github/last-commit/teremuhamblin/ArsenalAWS?style=for-the-badge&icon=github&logoColor=red)](https://github.com/teremuhamblin/ArsenalAWS/commits)

---
---

**Boîte à outils complète pour la sécurité des environnements AWS**
*Hardening · Pentest · Émulation adversaire · Conformité · Forensique · DevSecOps*

</div>

---

## 📑 Sommaire

> Navigation rapide — cliquez sur une section pour y accéder directement.
> 📂 *Chaque domaine dispose de son dossier dédié (v1.1.0) · 🧰 Référentiel outils complet disponible.*

| # | Section | Objectif | Outils clés | Dossier |
|:---:|---------|----------|-------------|:-------:|
| 1 | [🛡️ Défensif](#️-défensif) | Hardening, audit, inventaire | Prowler · ScoutSuite | [`defensive/`](defensive/) |
| 2 | [⚔️ Offensif](#️-offensif) | Pentest & attaque | Pacu · CloudGoat | [`offensive/`](offensive/) |
| 3 | [🟣 Purple Team](#-purple-team--émulation-adversaire) | Émulation adversaire | Atomic Red Team | [`purple-team/`](purple-team/) |
| 4 | [🔄 Audit continu](#-audit-de-sécurité-continu) | Conformité & monitoring | CloudCustodian | [`audit-continu/`](audit-continu/) |
| 5 | [🔍 DFIR](#-forensique-et-réponse-à-incident-dfir) | Forensique & réponse | TrailScraper | [`dfir/`](dfir/) |
| 6 | [💻 DevSecOps](#-devsecops--sécurité-du-développement) | Sécurité du code | Checkov · iam-lint | [`devsecops/`](devsecops/) |
| 7 | [🪣 Audit S3](#-audit-des-buckets-s3) | Buckets S3 | — | [`audit-s3/`](audit-s3/) |
| 8 | [🎓 Formation](#-formation) | Apprentissage | — | [`formation/`](formation/) |
| 9 | [🧰 Outils](#️-référentiel-outils) | Référentiel complet natif + open source | Security Hub · Prowler · Pacu | [`OUTILS.md`](OUTILS.md) |
| 10 | [🤝 Contribuer](#-contribuer) | PR & open source | — | [`.github/`](.github/CONTRIBUTING.md) |
| 11 | [📜 Licence](#-licence--copyright) | Apache-2.0 | — | [`LICENSE`](LICENSE) |

---

## 🗺️ Vue d'ensemble

> Architecture logique de l'Arsenal : chaque domaine couvre une phase du cycle de sécurité AWS
> et dispose de son **dossier dédié** depuis la v1.1.0.

```mermaid
flowchart LR
    A["🛡️ ArsenalAWS"]:::core --> B["🛡️ Défensif<br/>defensive/"]:::def
    A --> C["⚔️ Offensif<br/>offensive/"]:::off
    A --> D["🟣 Purple Team<br/>purple-team/"]:::pur
    A --> E["🔄 Audit continu<br/>audit-continu/"]:::aud
    A --> F["🔍 DFIR<br/>dfir/"]:::dfir
    A --> G["💻 DevSecOps<br/>devsecops/"]:::dev
    A --> H["🪣 Audit S3<br/>audit-s3/"]:::s3
    A --> I["🎓 Formation<br/>formation/"]:::form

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
    classDef s3 fill:#B87333,stroke:#FFFFFF,color:#FFFFFF
    classDef form fill:#0055A4,stroke:#FFFFFF,color:#FFFFFF
```

---

## 🛡️ Défensif

> **Objectif :** réduire la surface d'attaque et détecter les mauvaises configurations avant les attaquants.
- *Hardening, évaluation de sécurité et inventaire des ressources AWS*.
- 📂 **Dossier dédié :** [`defensive/`](defensive/README.md)

| Outil | Usage | Fiche |
|-------|-------|:-----:|
| **Prowler** | Audit de conformité multi-frameworks (CIS, GDPR, HIPAA) | 🔜 |
| **ScoutSuite** | Évaluation multi-cloud de la posture de sécurité | 🔜 |
| **CloudMapper** | Visualisation et analyse de l'environnement AWS | 🔜 |

---

## ⚔️ Offensif

> **Objectif :** *simuler des attaques réelles pour valider les défenses en place*.
- *Pentest et attaque des environnements AWS*.
- 📂 **Dossier dédié :** [`offensive/`](offensive/README.md)

| Outil | Usage | Fiche |
|-------|-------|:-----:|
| **Pacu** | Framework d'exploitation AWS post-exploitation | 🔜 |
| **CloudGoat** | Scénarios d'environnements vulnérables par design | 🔜 |

> ⚠️ *Ces outils doivent être utilisés uniquement sur des environnements autorisés — voir [SECURITY.md](.github/SECURITY.md).*

---

## 🟣 Purple Team — Émulation Adversaire

> **Objectif :** combiner attaque et défense pour mesurer l'efficacité réelle des détections.
- 📂 **Dossier dédié :** [`purple-team/`](purple-team/README.md)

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
- 📂 **Dossier dédié :** [`audit-continu/`](audit-continu/README.md)

- **CloudCustodian** — règles de gouvernance et remédiation automatisée.
- **Pacbot** — plateforme de conformité et de suivi des violations.
- Intégration possible en CI/CD pour un monitoring en temps réel.

---

## 🔍 Forensique et Réponse à Incident (DFIR)

> **Objectif :** reconstituer les incidents et préparer la réponse.
- 📂 **Dossier dédié :** [`dfir/`](dfir/README.md)

| Outil | Usage | Fiche |
|-------|-------|:-----:|
| **TrailScraper** | Extraction et analyse des logs CloudTrail | 🔜 |
| **CloudTracker** | Détection des privilèges IAM effectifs | 🔜 |

---

## 💻 DevSecOps — Sécurité du Développement

> **Objectif :** déplacer la sécurité en amont du cycle de développement (*shift-left*).
- 📂 **Dossier dédié :** [`devsecops/`](devsecops/README.md)

- **iam-lint** — validation statique des politiques IAM.
- **Checkov** — analyse Infrastructure-as-Code (Terraform, CloudFormation).
- Intégration en pipeline : scan automatique à chaque *pull request*.

---

## 🪣 Audit des Buckets S3

> **Objectif :** éliminer la cause n°1 de fuites de données sur AWS.
- 📂 **Dossier dédié :** [`audit-s3/`](audit-s3/README.md)

- Détection des buckets publics et des permissions trop permissives.
- Vérification du chiffrement au repos et des politiques de cycle de vie.
- Contrôle de l'activation des logs d'accès serveur et du versioning.

---

## 🎓 Formation

> **Objectif :** monter en compétence sur la sécurité AWS de façon pratique.
- 📂 **Dossier dédié :** [`formation/`](formation/README.md)

- 📚 Ressources d'apprentissage et laboratoires guidés.
- 🧪 Environnements d'entraînement sûrs (comptes sandbox dédiés).
- 🏆 Exercices inspirés des certifications AWS Security Specialty.

---

## 🧰 Référentiel Outils

> **Objectif :** offrir une vue transversale de tous les outils, natifs AWS et open source, sur l'ensemble du cycle de vie de la sécurité cloud.
- 📄 **Référentiel complet :** [`OUTILS.md`](OUTILS.md)

| Domaine | Outil Natif Recommandé | Outil Open Source Recommandé |
|---------|------------------------|------------------------------|
| **Conformité** | AWS Security Hub | Prowler |
| **IAM / Hardening** | IAM Access Analyzer | Cloudsplaining |
| **Pentest** | N/A | Pacu & PMapper |
| **Émulation** | N/A | Stratus Red Team |
| **DevSecOps** | Amazon Inspector | Trivy & Gitleaks |
| **Forensique** | Amazon Detective | AWS IR |

> 📖 *Le détail de chaque outil (usage, prérequis, limites) est disponible dans* [`OUTILS.md`](OUTILS.md).

---

## 🗂️ Structure du dépôt

> Le dépôt est organisé en **8 domaines outils** depuis la v1.1.0 — détails complets dans [`docs/structure.md`](docs/structure.md).

```text
ArsenalAWS/
├── README.md              # 📖 Vous êtes ici
├── LICENSE                # 📜 Apache-2.0
├── OUTILS.md              # 🧰 Référentiel complet des outils
├── docs/
│   └── structure.md       # 📁 Organisation du dépôt
├── defensive/             # 🛡️ Hardening, audit, inventaire
├── offensive/             # ⚔️ Pentest & attaque
├── purple-team/           # 🟣 Émulation adversaire
├── audit-continu/         # 🔄 Conformité & monitoring
├── dfir/                  # 🔍 Forensique & réponse à incident
├── devsecops/             # 💻 Sécurité du développement
├── audit-s3/              # 🪣 Audit des buckets S3
├── formation/             # 🎓 Apprentissage
└── .github/               # ⚙️ Gouvernance (contribution, sécurité, conduite)
```

---

## 🤝 Contribuer

> Les contributions sont **bienvenues** !
> Consultez le guide complet : [`.github/CONTRIBUTING.md`](.github/CONTRIBUTING.md).

```mermaid
flowchart LR
    A["🍴 Fork"] --> B["🌿 Branche"]
    B --> C["✏️ Modification"]
    C --> D["📤 Pull Request"]
    D --> E["👀 Revue"]
    E --> F["✅ Merge"]
```

**Bonnes pratiques :**
- Documentez chaque outil ajouté (*usage, prérequis, limites*) dans le **dossier de son domaine**.
- Respectez la structure des sections et des dossiers existants.
- Vérifiez que la licence de l'outil est compatible *Apache-2.0*.
- Pour les failles de sécurité, consultez [`SECURITY.md`](.github/SECURITY.md) — pas d'Issue publique.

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
