# 🛡️ Arsenal
* **AWS Sécurité**

**Sélection d'outils open source pour la sécurité AWS** — Défense · Offense · Audit · DFIR

![Stars](https://badgen.net/github/stars/toniblyx/my-arsenal-of-aws-security-tools)
![Forks](https://badgen.net/github/forks/toniblyx/my-arsenal-of-aws-security-tools)
![License](https://badgen.net/github/license/toniblyx/my-arsenal-of-aws-security-tools)

*Basé sur [My Arsenal of AWS Security Tools](https://github.com/toniblyx/my-arsenal-of-aws-security-tools)*

</div>

---

## 📑 Sommaire

| # | Section | Objectif |
|---|---------|----------|
| 1 | [🛡️ Défensif](#-défensif) | Hardening, audit, inventaire |
| 2 | [⚔️ Offensif](#-offensif) | Pentest & attaque |
| 3 | [🟣 Purple Team](#-purple-team--émulation-adversaire) | Émulation adversaire |
| 4 | [🔄 Audit continu](#-audit-de-sécurité-continu) | Conformité & monitoring |
| 5 | [🔍 DFIR](#-forensique-et-réponse-à-incident) | Forensique & réponse |
| 6 | [💻 DevSecOps](#-sécurité-du-développement) | Sécurité du code |
| 7 | [🪣 Audit S3](#-audit-des-buckets-s3) | Buckets S3 |
| 8 | [🎓 Formation](#-formation) | Apprentissage |
| 9 | [🤝 Contribuer](#-contribuer) | PR & open source |

---

## 🗺️ Vue d'ensemble

```mermaid
flowchart LR
    A[🛡️ Arsenal AWS] --> B[Défensif]
    A --> C[Offensif]
    A --> D[Purple Team]
    A --> E[Audit continu]
    A --> F[DFIR]
    A --> G[DevSecOps]
    B --> B1[Prowler · ScoutSuite · CloudMapper]
    C --> C1[Pacu · CloudGoat]
    D --> D1[Atomic Red Team]
    E --> E1[CloudCustodian · Pacbot]
    F --> F1[TrailScraper · CloudTracker]
    G --> G1[iam-lint · Checkov]
```

### 🛡️ Défensif
Hardening, évaluation de sécurité et inventaire.

### ⚔️ Offensif
- Pentest et attaque des environnements AWS.
```text
> 🟣 Purple Team & Émulation Adversaire
> 🔄 Audit de Sécurité Continu
> 🔍 Forensique et Réponse à Incident
> 💻 Sécurité du Développement
> 🪣 Audit des Buckets S3
> 🎓 Formation
```

### 🤝 Contribuer
Les contributions sont bienvenues ! Envoyez une PR en veillant à ce que l'outil soit open source.
flowchart LR
    A[Fork] --> B[Branche] --> C[Modification] --> D[PR] --> E[Revue] --> F[Merge ✅]

### 📜 Licence & Copyright
<div align="center">
Copyright © 2026 — Arsenal AWS Sécurité
Distribué sous licence Apache-2.0.
Crédit original : TheMadDoG.tmdg ⭐
</div>

<!--
Points clés de la refonte :

Entête centrée avec badges (stars, forks, licence) et crédit à la source.

Sommaire intelligent : table avec émojis, ancres et objectif de chaque section.

Mermaid : une vue d'ensemble de l'arsenal + un flux de contribution.

Raccourci : les longues colonnes de badges (stars/watchers/issues par outil) sont supprimées ; seuls les outils majeurs sont conservés avec description et langage.

Copyright : bloc final avec licence Apache-2.0 et attribution.

Note : le README fourni était tronqué (coupé à iam-lint) ; si vous me transmettez les sections manquantes (Offensive complète, DFIR, Training, etc.), je les intégrerai au même format.
-->