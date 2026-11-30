# 🤝 Guide de Contribution — ArsenalAWS

<div align="center">

**Merci de votre intérêt pour ArsenalAWS ! 🛡️**

*Toutes les contributions sont bienvenues, à condition que l'outil proposé soit open source.*

[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge&logo=github&logoColor=white)](#-signaler-un-problème)
[![License](https://img.shields.io/badge/License-Apache_2.0-FF9900?style=for-the-badge&logo=apache&logoColor=black)](../LICENSE)

</div>

---

## 📑 Sommaire

| # | Section | Contenu |
|:---:|---------|---------|
| 1 | [🚀 Démarrage rapide](#-démarrage-rapide) | Prérequis et première contribution |
| 2 | [📋 Processus de contribution](#-processus-de-contribution) | Fork → Branche → PR → Merge |
| 3 | [✅ Critères d'acceptation](#-critères-dacceptation) | Ce qui est attendu d'une PR |
| 4 | [📝 Conventions](#-conventions) | Branches, commits, style |
| 5 | [🐛 Signaler un problème](#-signaler-un-problème) | Issues et failles de sécurité |
| 6 | [📜 Licence](#-licence) | Terms de contribution |

---

## 🚀 Démarrage rapide

> **Objectif :** permettre à tout contributeur de proposer un outil en moins de 15 minutes.

**Prérequis :**
- Un compte GitHub.
- `git` installé localement (ou utiliser l'éditeur web GitHub).
- Des connaissances de base en sécurité AWS (recommandé).

**Première contribution en 3 commandes :**

```bash
git clone [https://github.com/](https://github.com/)<votre-pseudo>/ArsenalAWS.git
cd ArsenalAWS
git checkout -b feature/mon-outil
```

---

## 📋 Processus de contribution

> Chaque contribution suit un flux standardisé pour garantir la qualité du dépôt.

```mermaid
flowchart LR
    A["🍴 Fork"] --> B["🌿 Branche"]
    B --> C["✏️ Modification"]
    C --> D["📤 Pull Request"]
    D --> E["👀 Revue"]
    E --> F["✅ Merge"]
    E -.->|Corrections demandées| C
```

### Étapes détaillées

1. **Fork** du dépôt `teremuhamblin/ArsenalAWS` depuis l'interface GitHub.
2. **Créez une branche** descriptive depuis `main` :
   ```bash
   git checkout -b feature/nom-de-votre-outil
   ```
3. **Modifiez** le contenu en respectant la structure existante du `README.md`.
4. **Commitez** avec un message clair et conventionnel :
   ```bash
   git commit -m "feat: ajout de l'outil X dans la section Défensif"
   ```
5. **Poussez** votre branche :
   ```bash
   git push origin feature/nom-de-votre-outil
   ```
6. **Ouvrez une Pull Request** en décrivant : l'outil ajouté, son usage, sa licence et son domaine (Défensif, Offensif, Purple Team, etc.).

---

## ✅ Critères d'acceptation

> Votre PR sera fusionnée si tous les critères suivants sont remplis.

- ☑️ L'outil ajouté est **open source** avec une licence compatible **Apache-2.0**.
- ☑️ Chaque outil est documenté : **usage, prérequis, limites**.
- ☑️ La structure des sections du `README.md` est respectée (Défensif, Offensif, Purple Team, Audit continu, DFIR, DevSecOps, Audit S3, Formation).
- ☑️ Les liens du sommaire restent fonctionnels après modification.
- ☑️ Les diagrammes Mermaid sont validés (rendu correct sur GitHub).
- ☑️ Aucune information sensible (clés AWS, identifiants, ARN réels) n'est incluse.

---

## 📝 Conventions

> Respecter ces conventions accélère la revue de votre PR.

| Élément | Convention | Exemple |
|---------|------------|---------|
| **Branches** | Préfixe descriptif | `feature/prowler-guide`, `fix/sommaire-liens`, `docs/dfir-section` |
| **Commits** | Format conventionnel | `feat:`, `fix:`, `docs:`, `refactor:` |
| **Langue** | Français pour toute la documentation | — |
| **Badges** | Style `for-the-badge` uniforme | `style=for-the-badge` |
| **Emoticônes** | Une par section, cohérentes avec le README | 🛡️ ⚔️ 🟣 🔄 🔍 💻 🪣 🎓 |
| **Tableaux** | Outil + usage pour chaque outil référencé | Voir sections du README |

### Types de commits

| Préfixe | Usage |
|---------|-------|
| `feat:` | Ajout d'un nouvel outil ou d'une nouvelle section |
| `fix:` | Correction d'un lien, d'une erreur de contenu |
| `docs:` | Amélioration de la documentation existante |
| `refactor:` | Réorganisation sans changement de contenu |

---

## 🐛 Signaler un problème

> Deux canaux selon la nature du problème.

### 🐝 Issue publique (bug, suggestion, erreur de documentation)

Ouvrez une **Issue** en décrivant :
- Le **contexte** (section concernée, outil visé).
- Le **comportement observé**.
- Le **comportement attendu**.

### 🔒 Vulnérabilité de sécurité

**Ne créez PAS d'Issue publique pour une faille de sécurité.**
Consultez plutôt notre politique de divulgation responsable : [SECURITY.md](SECURITY.md).

---

## 📜 Licence

En contribuant à **ArsenalAWS**, vous acceptez que vos contributions soient distribuées sous licence **Apache-2.0**, aux côtés du projet existant.

---

<div align="center">

**⭐ Merci de faire vivre ArsenalAWS ! ⭐**

*Copyright © 2026 — ArsenalAWS Sécurité · Crédit original : TheMadDoG.tmdg*

</div>
