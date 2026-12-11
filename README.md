# Geniet-01 — Portail web de gestion de caves à vin

Projet annuel du Master GPHY de l'Université de Poitiers.
Portail web **multi-caves** et **multi-utilisateurs** permettant de structurer une cave (casiers, étages, places), d'y ranger des bouteilles, de les retrouver par critères oenologiques et de partager l'accès entre comptes.

- **Commanditaire** : GENIET Dominique
- **Tuteur** : MENEVEAUX Daniel
- **Chef de projet** : MARCHAIS Duane
- **Développeurs** :
    - MARCHAIS Duane
    - GUERIZEC Ilan
    - NGO Mathis
    - HUYGHE Alix
- **Lettre de mission** : voir `docs/cadrage/`

---

## Sommaire

1. [Objectifs et périmètre](#1-objectifs-et-périmètre)
2. [Stack technique](#2-stack-technique)
3. [Structure du dépôt](#3-structure-du-dépôt)
4. [Architecture technique](#4-architecture-technique)
5. [Sécurité](#5-sécurité)
6. [Workflow Git](#6-workflow-git)
7. [Pilotage du projet](#7-pilotage-du-projet)
8. [Traçabilité de l'usage de l'IA](#8-traçabilité-de-lusage-de-lia)
9. [Sauvegardes](#9-sauvegardes)
10. [Calendrier](#10-calendrier)
11. [Documentation](#11-documentation)

---

## 1. Objectifs et périmètre

| Domaine | Fonctionnalités |
|---|---|
| **Comptes et droits** | Comptes, sous-comptes, rattachement à une ou plusieurs caves, partage d'accès entre comptes ou sous-comptes |
| **Structure des caves** | Cave → casiers → étages → places. Une place est repérée par un numéro `casier-étage-place` (ex. `01-03-05`). Stockage hors emplacement numéroté possible : frigo, cubi, carton. Étiquettes de places imprimables |
| **Stock et rangement** | Réception à l'unité ou par carton (6, 12, 18), rangement immédiat ou maintien en carton, déstockage en un clic (libère la place), suivi des places libres, proposition d'un rangement logique |
| **Catalogue et recherche** | Gestion des crus (partage éventuel entre titulaires de caves), fiches bouteilles, recherche avancée (région, vignoble, millésime, type, caractéristiques gustatives, propriétaire) |
| **Ergonomie** | Interface simple et claire, validée par des retours d'utilisateurs sur la maquette puis sur chaque prototype |

Les fonctionnalités sont classées **Obligatoire / Secondaire** dans le dossier (`docs/cadrage/`).

---

## 2. Stack technique

Imposée par le commanditaire :

- **Front** : HTML, CSS, JavaScript
- **Back** : PHP
- **Base de données** : MySQL
- **Dépendances** : Composer (autoload PSR-4 et bibliothèques éprouvées, par exemple pour le TOTP)

> L'usage de l'IA est autorisé, mais l'équipe reste responsable du code et doit pouvoir l'expliquer (voir [section 8](#8-traçabilité-de-lusage-de-lia)).

---

## 3. Structure du dépôt

```
portail-cave-a-vin/
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/          (user-story.md, bug.md)
│   └── pull_request_template.md
├── docs/
│   ├── cadrage/                 (lettre de mission, WBS, Gantt, RACI, risques)
│   ├── conception/              (use cases, maquette, CdCF, MCD/MPD)
│   ├── securite/                (étude de robustesse)
│   ├── manuels/                 (utilisateur, admin, technique)
│   ├── comptes-rendus/
│   ├── suivi-temps/
│   └── bilan/
├── public/                      ← seul dossier exposé par le serveur web
│   ├── index.php                (point d'entrée unique)
│   └── assets/                  (css, js, img)
├── src/
│   ├── Core/                    (routeur, base de données PDO, session, config)
│   ├── Security/                (2FA, hachage, validation des entrées)
│   └── Modules/
│       ├── Auth/                (comptes, sous-comptes, 2FA)
│       ├── Cave/                (casiers, étages, places, étiquettes)
│       ├── Stock/               (réception, déstockage, rangement)
│       ├── Catalogue/           (crus, recherche avancée)
│       └── Partage/             (droits d'accès entre comptes)
├── templates/                   (vues HTML/PHP)
├── database/
│   ├── migrations/              (001_create_users.sql, 002_...)
│   └── seeds/                   (données de test)
├── scripts/                     (backup.sh, deploy.sh)
├── tests/
├── config/                      (config.example.php)
├── .env.example
├── .gitignore
├── composer.json
└── README.md
```

Les modules de `src/Modules/` reprennent les branches du **WBS** : chaque tâche du Gantt correspond à un dossier.

---

## 4. Architecture technique

- **MVC léger** avec un **front controller** (`public/index.php`) et l'autoload **PSR-4** via Composer.
- **Seul `public/` est accessible depuis le web** : le code source, la configuration et les `.env` restent hors de portée.
- **Base de données versionnée** par fichiers SQL numérotés dans `database/migrations/`.
- **Droits d'accès** : une table de liaison **compte ↔ cave ↔ rôle** (propriétaire, éditeur, lecteur) et un lien parent/enfant pour les sous-comptes. C'est le cœur du multi-caves et du partage : à modéliser dès le MCD.

### 4.1 MVC (Model - View - Controller)

--- 

MVC est un motif d'architecture logicielle composéde trois types de modules ayant trois responsabilités différentes :  

- Les **modèles** : contiennent les données à afficher
- Les **vues** : contiennent la présentation de l'interface graphique
- Les **contrôleurs** : contiennnent la logique  concernant les actions effectuées par l'utilisateur

---

### 4.2 Autoload PSR-4

---

L'**autoload** est un mécanisme qui permet de charger automatiquement un fichier PHP. Quand PHP rencontre une classe qu'il ne connaît pas, il demande à une fonction qui charge automatiquement le fichier requit. Plus besoin de `require` dans les classes.

**PSR-4** est une convention standard de la communauté PHP : le nom complet d'une classe correspond au chemin du fichier

Dans `composer.json` on déclare :

```json
"autoload": { "psr-4": { "App\\": "src/" } }
```

Et dans chaque fichier :

```php
<?php

namespace App\Modules\Stock;    // = dossier src/Modules/stock/

class Bouteille { ... }         // = fichier Bouteille.php

?>
```

**Composer** est le gestionnaire de dépendances de PHP :

- Il télécharge les bibliothèques externes dans un dossier `vendor/`
- Il génère `vendor/autoload.php` qui gère l'autoload des classes et des bibliothèques

Donc il suffit d'une seule ligne au début de `public/index.php` :

```php
require __DIR__ . '/../vendor/autoload.php';
```

Et dans le code on utilise les classes directement :

```php
use App\Modules\Stock\Bouteille;

Bouteille::destocker(42);         // le fichier est chargé automatiquement
```


## 5. Sécurité

Mesures à appliquer dès le premier prototype :

| Risque | Mesure |
|---|---|
| Injections SQL | PDO avec requêtes préparées **partout** |
| Mots de passe | `password_hash()` avec PASSWORD_DEFAULT (bcrypt) |
| XSS | Échappement systématique en sortie |
| Sessions | Cookies `Secure`, `HttpOnly`, `SameSite` |
| Accès en mode édition | Double authentification (2FA TOTP), via une bibliothèque éprouvée |
| Transport | HTTPS obligatoire |
| Secrets | Jamais dans Git (voir ci-dessous) |

**Secrets** : `.env` et `config/config.php` sont dans le `.gitignore`. Seuls les fichiers `*.example` sont versionnés. Si un secret fuite dans l'historique, il faut le **changer**, pas seulement le supprimer.

Le dépôt active **Dependabot** et le **secret scanning**. L'étude de robustesse complète se trouve dans `docs/securite/`.

---

## 6. Workflow Git

### Branches

| Branche | Rôle |
|---|---|
| `main` | Uniquement des prototypes **validés** (testés puis acceptés en réunion). Protégée. Chaque état livré porte un **tag** (`v0.1.0`, `v0.2.0`, …) |
| `develop` | Intégration du travail en cours. Protégée |
| `feature/<module>-<description>` | Une branche par tâche, créée depuis `develop` |
| `fix/<module>-<description>` | Correction de bug |

Exemples : `feature/cave-etiquettes`, `fix/stock-place-liberee`.

### Cycle d'une tâche

1. Une **issue** correspond à une user story ou à une tâche du WBS.
2. Créer la branche `feature/...` depuis `develop`.
3. Ouvrir une **Pull Request vers `develop`** avec **au moins 1 relecteur**.
4. Quand un prototype est complet : tests et recette sur `develop`, réunion de validation, puis merge dans `main` avec un tag.

> Si personne d'autre que l'auteur ne comprend une PR, elle n'est pas prête : c'est ce qui garantit que l'équipe peut expliquer son code.

### Protection des branches (Settings → Branches)

- Pull Request obligatoire
- 1 approbation minimale
- Push direct interdit sur `main` et `develop`

### Convention de commits

Format [Conventional Commits](https://www.conventionalcommits.org/fr/) :

```
feat(stock): ajout du déstockage en un clic
fix(auth): correction du hachage lors du changement de mot de passe
docs: mise à jour du manuel utilisateur
```

Types courants : `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.

### Checklist de Pull Request

- [ ] Fonctionnalité testée
- [ ] Manuel mis à jour si nécessaire
- [ ] Aucun secret dans le code
- [ ] Relue par au moins une autre personne
- [ ] Code généré ou assisté par IA : oui / non (si oui, voir [section 8](#8-traçabilité-de-lusage-de-lia))

---

## 7. Pilotage du projet

| Prototype | Contenu |
|---|---|
| **P1** | Comptes et authentification |
| **P2** | Structure des caves et étiquettes |
| **P3** | Stock et rangement |
| **P4** | Catalogue et recherche |
| **P5** | Partage et finitions |

À caler sur les réunions mensuelles et sur la priorité Obligatoire / Secondaire.

### Outils GitHub

- **GitHub Projects** (Kanban) : `À faire` → `En cours` → `En relecture` → `Fait`
- **Labels** : `obligatoire`, `secondaire`, un label par module (`auth`, `cave`, `stock`, `catalogue`, `partage`), `bug`, `sécurité`, `docs`
- **Templates** d'issue (user story, bug) et de Pull Request

### Suivi du temps

Tableau partagé (qui, quand, quelle tâche), présenté à chaque réunion, avec un compte rendu. Il est tenu dans un tableur partagé ou dans `docs/suivi-temps/` (CSV). **Citer le numéro d'issue** dans la colonne « tâche » pour relier le temps passé au code.

---

## 8. Traçabilité de l'usage de l'IA

Un **bilan IA / développeur** fait partie des livrables finaux. Pour ne pas avoir à le reconstituer en mai :

- Indiquer dans chaque Pull Request si du code a été généré ou assisté par IA (outil utilisé, ce qui a été modifié ensuite).
- Pour les commits concernés, ajouter un trailer :
  ```
  AI-Assisted: oui (outil, périmètre)
  ```
- Chaque membre doit pouvoir **expliquer** le code qu'il soumet, qu'il soit écrit ou assisté.
- La synthèse est consolidée dans `docs/bilan-ia/`.

---

## 9. Sauvegardes

> **GitHub n'est pas une sauvegarde de la base de données.**

La sauvegarde externe exigée par la lettre de mission repose sur `scripts/backup.sh` (`mysqldump` + copie hors serveur, planifiée par cron). Seul le **script** est versionné, jamais les données.

---

## 10. Calendrier

| Phase | Échéance | Livrables |
|---|---|---|
| 1. Cadrage | 25 nov. 2026 | Premier rendez-vous, expression du besoin |
| 2. Lancement | 05 déc. 2026 | Lettre de mission V2 validée, lancement des Use Cases et outils de suivi |
| 3. Conception et montage | Fin déc. 2026 | Use Cases, maquette non fonctionnelle, CdCF, étude sécurité, dossier de montage (soutenance) |
| 4. Développement | Janv. – avril 2027 | Prototypes incrémentaux, 1 réunion par mois |
| 5. Livraison finale | Début mai 2027 | Portail en production, compte administrateur, sauvegardes externes, bilan IA / développeur |

---

## 11. Documentation

| Document | Emplacement |
|---|---|
| Lettre de mission, WBS, Gantt, RACI, analyse des risques | `docs/cadrage/` |
| Use cases, maquette, CdCF, MCD/MPD | `docs/conception/` |
| Étude de sécurité | `docs/securite/` |
| Manuels utilisateur, administrateur, technique | `docs/manuels/` |
| Comptes rendus de réunion | `docs/comptes-rendus/` |
| Suivi du temps | `docs/suivi-temps/` |
| Bilan IA / développeur | `docs/bilan-ia/` |

Les manuels sont mis à jour **en même temps que les fonctionnalités** de chaque prototype.
