# 🧰 OUTILS — Boîte à Outils Sécurité AWS

<div align="center">

**Référentiel complet pour sécuriser, auditer et tester vos environnements AWS**

*Couverture de l'ensemble du cycle de vie de la sécurité cloud*

[![Type](https://img.shields.io/badge/Type-Référentiel_outils-FF9900?style=for-the-badge&logo=amazonaws&logoColor=black)](README.md)
[![Domaines](https://img.shields.io/badge/Domaines-5-232F3E?style=for-the-badge&logo=github&logoColor=white)](#-sommaire)
[![License](https://img.shields.io/badge/License-Apache_2.0-FF9900?style=for-the-badge&logo=apache&logoColor=black)](LICENSE)

</div>

---

## 📑 Sommaire

| # | Domaine | Objectif | Outils phares |
|:---:|---------|----------|---------------|
| 1 | [🧱 Hardening & Gouvernance](#1-hardening--gouvernance-prévention) | Prévention — moindre privilège | SCPs · Cloudsplaining |
| 2 | [📋 Conformité & CSPM](#2-conformité--cspm-cloud-security-posture-management) | Audit continu de configuration | Security Hub · Prowler |
| 3 | [⚔️ Pentest & Émulation](#3-pentest--émulation-adversaire-sécurité-offensive) | Sécurité offensive | Pacu · Stratus Red Team |
| 4 | [💻 DevSecOps & IaC](#4-devsecops--sécurité-iac-shift-left) | Shift-left | Checkov · Trivy · Gitleaks |
| 5 | [🔍 Forensique & DFIR](#5-forensique--réponse-aux-incidents-dfir) | Investigation post-incident | GuardDuty · AWS IR |
| 6 | [🎯 Synthèse](#-synthèse-des-incontournables-pour-démarrer) | Démarrage rapide | Tableau récapitulatif |

---

## 1. Hardening & Gouvernance (Prévention)

> **Objectif :** réduire la surface d'attaque dès la conception et appliquer le principe du moindre privilège.

### 🏢 Outils natifs AWS

| Outil | Usage |
|-------|-------|
| **AWS Organizations & SCPs** | *Service Control Policies* : imposer des garde-fous globaux sur tous les comptes (ex. : interdire la désactivation de CloudTrail, limiter les régions autorisées) |
| **IAM Access Analyzer** | Identifier les ressources partagées avec des entités externes et générer des politiques IAM basées sur l'activité réelle (CloudTrail) |
| **AWS Systems Manager (SSM)** | Gérer les correctifs (*Patch Manager*) et accéder aux instances EC2 sans ouvrir de ports SSH/RDP (*Session Manager*) |

### 🌍 Outils Open Source

| Outil | Usage |
|-------|-------|
| **Cloudsplaining** | Analyse les politiques IAM et génère un rapport HTML détaillé sur les risques d'escalade de privilèges ou d'exfiltration de données |
| **Parliament** | Linter pour les politiques IAM : détecte les erreurs de syntaxe et les permissions trop permissives |
| **Policy Sentry** | Générateur de politiques IAM au moindre privilège basé sur les niveaux d'accès (*Read, Write, List, Tagging, Permissions management*) |

📂 *Domaine lié :* [`defensive/`](defensive/README.md)

---

## 2. Conformité & CSPM (Cloud Security Posture Management)

> **Objectif :** auditer en continu la configuration des ressources par rapport aux bonnes pratiques (CIS Benchmarks, NIST, ISO 27001, PCI-DSS).

### 🏢 Outils natifs AWS

| Outil | Usage |
|-------|-------|
| **AWS Security Hub** | Agrégateur central d'alertes de sécurité exécutant des contrôles automatisés (CIS AWS Foundations, AWS Foundational Security Best Practices) |
| **AWS Config** | Suit l'historique des configurations et évalue la conformité via des règles gérées ou personnalisées |

### 🌍 Outils Open Source

| Outil | Usage |
|-------|-------|
| **Prowler** | La référence open source pour l'audit de sécurité AWS — des centaines de contrôles couvrant CIS, RGPD, HIPAA, MITRE ATT&CK |
| **ScoutSuite** | Audit multi-cloud collectant les configurations via les API AWS, avec rapport d'analyse hors ligne très visuel |
| **Cloud Custodian** | Moteur de règles en YAML pour auditer et remédier automatiquement aux non-conformités en temps réel (ex. : chiffrer un bucket S3 créé sans chiffrement) |

📂 *Domaine lié :* [`audit-continu/`](audit-continu/README.md)

---

## 3. Pentest & Émulation Adversaire (Sécurité Offensive)

> **Objectif :** tester la résilience des contrôles en simulant des attaquants externes ou internes (compromission d'identifiants).

> ⚠️ **Avertissement :** ces outils doivent être utilisés **uniquement sur des environnements autorisés** — voir [SECURITY.md](.github/SECURITY.md).

### 🔓 Frameworks d'exploitation & Post-exploitation

| Outil | Usage |
|-------|-------|
| **Pacu** | Le framework d'exploitation AWS par excellence (l'équivalent de Metasploit pour AWS), développé par Rhino Security Labs : énumération, escalade de privilèges, persistance |
| **CloudFox** | Énumération pour trouver rapidement des chemins d'attaque exploitables dans des environnements AWS complexes |
| **WeirdAAL** | *AWS Attack Library* : bibliothèque d'attaque modulaire pour tester les permissions et effectuer de la reconnaissance |

### 🗺️ Cartographie & Escalade de privilèges

| Outil | Usage |
|-------|-------|
| **PMapper** | Modélise les relations IAM sous forme de graphe pour identifier visuellement comment un utilisateur peut escalader ses privilèges vers un compte administrateur |
| **BloodHound** (extensions AWS) | Analyse des chemins d'attaque complexes (ex. : *AWS-Hound*) |

### 🎭 Émulation adversaire & Chaos

| Outil | Usage |
|-------|-------|
| **Stratus Red Team** | Déclenche des techniques d'attaque atomiques (alignées MITRE ATT&CK) dans AWS de manière reproductible pour tester les détections (GuardDuty, SIEM) |
| **Leonidas** | Framework d'émulation d'attaques cloud basé sur des définitions YAML |

📂 *Domaines liés :* [`offensive/`](offensive/README.md) · [`purple-team/`](purple-team/README.md)

---

## 4. DevSecOps & Sécurité IaC (Shift Left)

> **Objectif :** sécuriser le code applicatif, les conteneurs et l'Infrastructure as Code (Terraform, CloudFormation) avant le déploiement.

### 📜 Analyse statique IaC (Terraform, CloudFormation, CDK)

| Outil | Usage |
|-------|-------|
| **Checkov** | Scanner d'analyse statique très complet — plus de 1000 politiques intégrées pour détecter les mauvaises configurations avant le `terraform apply` |
| **Trivy** (intègre tfsec) | Scanne l'IaC, les vulnérabilités des images de conteneurs (ECR) et les dépendances logicielles |
| **KICS** | Solution open source de Checkmarx pour détecter les failles dans divers formats IaC |

### 🔑 Détection de secrets (fuite de clés API/AWS)

| Outil | Usage |
|-------|-------|
| **TruffleHog** | Recherche les secrets dans les dépôts Git (historique inclus) et vérifie activement si les clés AWS trouvées sont toujours valides |
| **Gitleaks** | Outil rapide et léger pour détecter les clés d'accès codées en dur dans les commits Git (idéal en *pre-commit hook*) |

📂 *Domaine lié :* [`devsecops/`](devsecops/README.md)

---

## 5. Forensique & Réponse aux Incidents (DFIR)

> **Objectif :** investiguer après une compromission, préserver les preuves et analyser les journaux d'activité.

### 🏢 Outils natifs AWS

| Outil | Usage |
|-------|-------|
| **Amazon GuardDuty** | Détection de menaces gérée par IA/ML (analyse CloudTrail, VPC Flow Logs, DNS Logs) |
| **Amazon Detective** | Facilite l'investigation en reliant automatiquement les événements de sécurité et en visualisant les interactions entre ressources |
| **AWS CloudTrail Lake** | Exécution de requêtes SQL directement sur les logs d'audit immuables |

### 🌍 Outils Open Source d'investigation

| Outil | Usage |
|-------|-------|
| **AWS IR** (Invictus-AWS) | Scripts automatisant l'isolation d'instances EC2 compromises, la création de snapshots EBS forensiques et la révocation de sessions IAM |
| **TrailScraper** | Téléchargement, filtrage et analyse rapide d'énormes volumes de logs CloudTrail en ligne de commande |
| **Margarita Shotgun** | Acquisition de la mémoire RAM à distance sur des instances EC2 Linux en cours d'exécution |

📂 *Domaine lié :* [`dfir/`](dfir/README.md)

---

## 🎯 Synthèse des incontournables pour démarrer

> **Par où commencer :** la combinaison recommandée natif + open source par domaine.

| Domaine | Outil Natif Recommandé | Outil Open Source Recommandé |
|---------|------------------------|------------------------------|
| **Conformité** | AWS Security Hub | Prowler |
| **IAM / Hardening** | IAM Access Analyzer | Cloudsplaining |
| **Pentest** | N/A | Pacu & PMapper |
| **Émulation** | N/A | Stratus Red Team |
| **DevSecOps** | Amazon Inspector | Trivy & Gitleaks |
| **Forensique** | Amazon Detective | AWS IR |

---

## 🗺️ Correspondance avec les domaines du dépôt

```mermaid
flowchart LR
    O["🧰 OUTILS.md"]:::core --> D1["🧱 Hardening<br/>→ defensive/"]:::def
    O --> D2["📋 Conformité<br/>→ audit-continu/"]:::aud
    O --> D3["⚔️ Pentest & Émulation<br/>→ offensive/ · purple-team/"]:::off
    O --> D4["💻 DevSecOps & IaC<br/>→ devsecops/"]:::dev
    O --> D5["🔍 DFIR<br/>→ dfir/"]:::dfir

    classDef core fill:#FF9900,stroke:#232F3E,stroke-width:2px,color:#232F3E,font-weight:bold
    classDef def fill:#232F3E,stroke:#FF9900,color:#FFFFFF
    classDef aud fill:#0055A4,stroke:#FFFFFF,color:#FFFFFF
    classDef off fill:#8B0000,stroke:#FFFFFF,color:#FFFFFF
    classDef dev fill:#444444,stroke:#FFFFFF,color:#FFFFFF
    classDef dfir fill:#006400,stroke:#FFFFFF,color:#FFFFFF
```

---

## 🤝 Contribuer

Pour enrichir ce référentiel, consultez le [guide de contribution](.github/CONTRIBUTING.md) : chaque outil ajouté doit être documenté (**usage, prérequis, limites**) avec une licence compatible Apache-2.0.

---

## 📜 Licence & Copyright

<div align="center">

**Copyright © 2026 — ArsenalAWS Sécurité**

*Distribué sous licence* [**Apache-2.0**](LICENSE)

*Crédit original :* **TheMadDoG.tmdg** ⭐

</div>
