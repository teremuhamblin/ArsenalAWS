# 📚 AWS Sécurité — Les Bases

<div align="center">

**Comprendre les fondamentaux de la sécurité cloud AWS**

*Ressource de formation — ArsenalAWS · Domaine Formation*

[![Domaine](https://img.shields.io/badge/Domaine-Formation-0055A4?style=for-the-badge&logo=graduationcap&logoColor=white)](README.md)
[![Niveau](https://img.shields.io/badge/Niveau-Débutant-brightgreen?style=for-the-badge&logo=bookstack&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-Apache_2.0-FF9900?style=for-the-badge&logo=apache&logoColor=black)](../LICENSE)

</div>

---

## 📑 Sommaire

| # | Section | Contenu |
|:---:|---------|---------|
| 1 | [🎯 Définition](#-définition) | Qu'est-ce que la sécurité AWS |
| 2 | [🤝 Modèle de responsabilité partagée](#-modèle-de-responsabilité-partagée) | Le principe fondateur |
| 3 | [🏛️ Les piliers de la sécurité AWS](#️-les-piliers-de-la-sécurité-aws) | Les 5 domaines de contrôle |
| 4 | [🧰 Les services essentiels](#-les-services-essentiels) | IAM, CloudTrail, GuardDuty, Security Hub |
| 5 | [✅ Bonnes pratiques de démarrage](#-bonnes-pratiques-de-démarrage) | Checklist du débutant |
| 6 | [🛡️ Le lien avec ArsenalAWS](#️-le-lien-avec-arsenalaws) | Comment l'Arsenal outille ce cycle |

---

## 🎯 Définition

> **Objectif :** comprendre ce que recouvre exactement la notion de « sécurité AWS » avant d'utiliser les outils de l'Arsenal.

La **sécurité AWS** désigne l'ensemble des pratiques, services et outils qui protègent les ressources, les données et les identités hébergées sur le cloud Amazon Web Services. Elle couvre un mélange de sécurité réseau et d'infrastructure, de sécurité des hôtes et des terminaux, de protection et de chiffrement des données, de gestion des identités, de sécurité applicative, et de journalisation, monitoring et détection de menaces.

**Le point clé à retenir :** la majorité des incidents de sécurité sur AWS ne proviennent pas d'une faille d'AWS, mais d'une **mauvaise configuration côté client** — bucket S3 public par erreur, clé d'accès exposée, permissions IAM trop larges. Bien configurer ses services est donc la première ligne de défense.

---

## 🤝 Modèle de responsabilité partagée

> **Objectif :** savoir qui est responsable de quoi — c'est le principe fondateur de la sécurité cloud chez AWS.

La sécurité et la conformité sont une **responsabilité partagée** entre AWS et le client. Ce modèle se décompose en deux parties :

```mermaid
flowchart TB
    A["🤝 Modèle de responsabilité partagée"]:::core
    A --> B["🔒 Sécurité DU cloud<br/>Responsabilité AWS"]:::aws
    A --> C["🔑 Sécurité DANS le cloud<br/>Responsabilité client"]:::client

    B --> B1["Datacenters et sécurité physique"]
    B --> B2["Matériel, logiciel et réseau"]
    B --> B3["Virtualisation et infrastructure"]

    C --> C1["Configuration des services utilisés"]
    C --> C2["Gestion des identités et des accès"]
    C --> C3["Protection et chiffrement des données"]
    C --> C4["Système d'exploitation invité et correctifs"]

    classDef core fill:#FF9900,stroke:#232F3E,stroke-width:2px,color:#232F3E,font-weight:bold
    classDef aws fill:#232F3E,stroke:#FF9900,color:#FFFFFF
    classDef client fill:#0055A4,stroke:#FFFFFF,color:#FFFFFF
```

| Responsabilité | Qui | Exemples |
|----------------|-----|----------|
| **Sécurité *du* cloud** | 🏢 AWS | Protection physique des datacenters, matériel, réseau global, hyperviseur |
| **Sécurité *dans* le cloud** | 👤 Vous | Choix des services, configuration IAM, chiffrement des données, pare-feux (Security Groups), correctifs du système invité |

Ce modèle permet d'alléger la charge opérationnelle du client : AWS exécute, gère et contrôle les composants depuis le système d'exploitation hôte jusqu'à la couche de virtualisation. En contrepartie, **vous** restez responsable de tout ce que vous configurez sur cette infrastructure.

---

## 🏛️ Les piliers de la sécurité AWS

> **Objectif :** identifier les 5 domaines de contrôle sur lesquels repose toute stratégie de sécurité AWS.

| Pilier | Objectif | Services / outils clés |
|--------|----------|------------------------|
| **Identité & Accès (IAM)** | Contrôler qui peut faire quoi — principe du moindre privilège | IAM, MFA, IAM Access Analyzer, SCPs |
| **Détection** | Détecter les activités malveillantes en continu | Amazon GuardDuty, CloudTrail, Security Hub |
| **Protection de l'infrastructure** | Contrôler le réseau et les accès | VPC, Security Groups, WAF |
| **Protection des données** | Chiffrer et contrôler l'accès aux données | KMS, chiffrement S3, TLS |
| **Réponse à incident** | Investiguer et remédier après compromission | CloudTrail Lake, Amazon Detective, snapshots forensiques |

---

## 🧰 Les services essentiels

> **Objectif :** connaître les 4 services natifs AWS à maîtriser en priorité.

### 🔑 IAM (Identity and Access Management)

Contrôle **qui** accède à **quoi** dans votre compte AWS. C'est la fondation de tout le reste : une identité mal configurée rend tous les autres contrôles inefficaces.

### 📜 CloudTrail

Journal d'audit qui enregistre **toutes les actions API** effectuées dans vos comptes. Indispensable pour l'audit et l'investigation post-incident. Bonne pratique : activer un *trail* **multi-régions** centralisé dans un bucket S3 dédié avec des contrôles d'accès stricts.

### 🚨 GuardDuty

Service de **détection de menaces géré** qui analyse en continu CloudTrail, VPC Flow Logs et DNS Logs grâce au machine learning et à la détection d'anomalies. Il identifie les activités malveillantes : appels API suspects, tentatives de désactivation de CloudTrail, accès anormaux depuis des IP malveillantes.

### 📊 Security Hub

**Agrégateur central** de sécurité qui exécute des contrôles automatisés (CIS AWS Foundations, AWS Foundational Security Best Practices) et consolide les alertes de tous vos comptes en un seul endroit.

---

## ✅ Bonnes pratiques de démarrage

> **Objectif :** appliquer immédiatement les gestes qui éliminent 90 % des risques courants.

- ☑️ Activer le **MFA** sur le compte root et tous les comptes privilégiés.
- ☑️ Ne **jamais utiliser le compte root** pour les activités quotidiennes.
- ☑️ Privilégier les **rôles IAM et les credentials temporaires** plutôt que les clés d'accès à long terme.
- ☑️ Appliquer le **principe du moindre privilège** — éviter les `AdministratorAccess` inutiles.
- ☑️ Activer la **journalisation CloudTrail** sur toute l'organisation.
- ☑️ Configurer **GuardDuty** et revoir régulièrement ses conclusions.
- ☑️ Vérifier régulièrement les **permissions des buckets S3** (bloquer les accès publics au niveau de l'organisation).
- ☑️ Restreindre les accès réseau entrants et sortants inutiles.
- ☑️ **Chiffrer** les données sensibles au repos et en transit.
- ☑️ Utiliser **IAM Access Analyzer** pour identifier les accès non intentionnels.

---

## 🛡️ Le lien avec ArsenalAWS

> **Objectif :** comprendre comment l'Arsenal outille ce cycle de sécurité de bout en bout.

```mermaid
flowchart LR
    A["📚 Concepts AWS Sécurité"]:::concept --> B["🛡️ Prévention<br/>Défensif"]:::def
    A --> C["⚔️ Test & Détection<br/>Offensif · Purple Team"]:::off
    A --> D["🔄 Conformité continue<br/>Audit continu"]:::aud
    A --> E["🔍 Réponse<br/>DFIR"]:::dfir

    B --> B1["Prowler · ScoutSuite · CloudMapper"]
    C --> C1["Pacu · Stratus Red Team · GuardDuty"]
    D --> D1["CloudCustodian · Security Hub"]
    E --> E1["CloudTrail · TrailScraper · Detective"]

    classDef concept fill:#FF9900,stroke:#232F3E,stroke-width:2px,color:#232F3E,font-weight:bold
    classDef def fill:#232F3E,stroke:#FF9900,color:#FFFFFF
    classDef off fill:#8B0000,stroke:#FFFFFF,color:#FFFFFF
    classDef aud fill:#0055A4,stroke:#FFFFFF,color:#FFFFFF
    classDef dfir fill:#006400,stroke:#FFFFFF,color:#FFFFFF
```

| Phase du cycle | Domaine ArsenalAWS | Rôle des outils |
|----------------|--------------------|-----------------|
| **Prévention** | 🛡️ [`defensive/`](../defensive/README.md) | Prowler, ScoutSuite et CloudMapper auditent vos configurations pour détecter les mauvaises pratiques *avant* un incident (bucket non chiffré, politique IAM permissive) |
| **Test & Détection** | ⚔️ [`offensive/`](../offensive/README.md) · 🟣 [`purple-team/`](../purple-team/README.md) | Pacu et Stratus Red Team simulent des attaquants réels pour vérifier que GuardDuty et vos alertes détectent les techniques MITRE ATT&CK |
| **Conformité continue** | 🔄 [`audit-continu/`](../audit-continu/README.md) | CloudCustodian et Security Hub maintiennent la conformité (CIS, RGPD, PCI-DSS) dans le temps, pas seulement lors d'un audit ponctuel |
| **Réponse** | 🔍 [`dfir/`](../dfir/README.md) | CloudTrail, TrailScraper et Amazon Detective permettent de reconstituer un incident et de préparer la remédiation |

> 🧰 *Pour le référentiel complet des outils (natifs AWS + open source), consultez* [`OUTILS.md`](../OUTILS.md).

---

## 🤝 Contribuer

Pour enrichir cette ressource de formation, consultez le [guide de contribution](../.github/CONTRIBUTING.md) : documentez chaque concept avec des exemples pratiques et vérifiez l'exactitude face à la documentation officielle AWS.

---

## 📜 Licence & Copyright

<div align="center">

**Copyright © 2026 — ArsenalAWS Sécurité**

*Distribué sous licence* [**Apache-2.0**](../LICENSE)

*Crédit original :* **TheMadDoG.tmdg** ⭐

</div>
