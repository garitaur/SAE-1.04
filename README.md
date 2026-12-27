# SAÉ 1.04 — KDou

Site web de compte rendu de la SAÉ 1.04 (BUT Informatique, IUT Paris – Rives de Seine), réalisé à partir d'une base de données SQL fictive de l'entreprise **KDou**.

🌐 **Site en ligne :** https://garitaur.github.io/SAE-1.04/

---

## 📖 Contexte

KDou est une entreprise fictive spécialisée dans la vente de produits alimentaires provenant de fournisseurs du monde entier. Elle souhaite améliorer sa rentabilité tout en renforçant son image d'entreprise écoresponsable.

L'objectif de la SAÉ est d'étudier la base de données de KDou afin de mieux comprendre son fonctionnement, puis de répondre à ses problématiques commerciales et environnementales :

- écrire des **requêtes SQL** pour extraire les informations utiles ;
- calculer des **indicateurs** (ventes, fournisseurs, produits) ;
- proposer des **pistes d'amélioration** pour l'entreprise ;
- présenter les résultats dans un **site web en HTML et CSS**.

## 🛠️ Technologies

- **HTML5** : structure des pages
- **CSS** : mise en forme, découpée en plusieurs fichiers pour la lisibilité
- **SQL** : requêtes d'analyse sur la base KDou
- **GitHub / GitHub Pages** : versionnement et hébergement

## 🗂️ Structure du projet

```
SAE-1.04/
├── index.html              # Page d'accueil (présentation de KDou et de la SAÉ)
├── SQL.html                # Requêtes collectives et leurs résultats
├── Requetes-perso.html     # Requêtes individuelles de chaque membre
├── TEAM.html               # Présentation de l'équipe et du GitHub
├── Mentions_legales.html   # Mentions légales
├── assets/
│   ├── base.css            # Styles de base
│   ├── variables.css       # Variables (couleurs, polices)
│   ├── structure.css       # Mise en page générale
│   ├── navigation.css      # Menu et menu burger
│   ├── Button.css          # Boutons (dont téléchargement)
│   ├── equipe.css          # Page équipe
│   ├── responsive.css      # Adaptations d'affichage
│   ├── main.css            # Imports et styles principaux
│   ├── images/             # Images et avatars
│   └── Rapport/            # Comptes rendus individuels (PDF)
└── README.md
```

## 🌍 Pages du site

| Page | Contenu |
|------|---------|
| **Accueil** (`index.html`) | Présentation de KDou, objectifs de la SAÉ, méthode de travail |
| **Requêtes** (`SQL.html`) | Requêtes SQL collectives avec leur code et leur résultat |
| **Requête individuelle** (`Requetes-perso.html`) | Requête personnelle de chaque membre, avec explication |
| **L'équipe** (`TEAM.html`) | Membres du groupe, lien vers le GitHub, répartition du travail |
| **Mentions légales** (`Mentions_legales.html`) | Éditeur, hébergement, propriété intellectuelle, données personnelles |

> ℹ️ Le site est conçu pour un affichage sur ordinateur. La version mobile n'est pas encore disponible.

## 🔍 Requêtes SQL

- **Requêtes collectives** (`SQL.html`) : requêtes 1 à 5 du sujet, chacune découpée en sous-questions (par exemple `1.a`, `1.b`, …). Elles portent sur les clients, les produits, les catégories, les fournisseurs, les pays et les commandes.
- **Requêtes individuelles** (`Requetes-perso.html`) : une requête par membre, avec son objectif, son fonctionnement et son résultat.

## 👥 Équipe

| Membre | Contributions principales |
|--------|---------------------------|
| **Victor Bulot** ([garitaur](https://github.com/garitaur)) | Création du dépôt et de la structure du projet, pages HTML/CSS, page équipe, menu burger et système d'ancres, classes utilitaires, découpage des CSS, bouton de téléchargement |
| **Michèle Lipatov** (sfsq) | Requête personnelle, mise en forme des blocs `pre`, création des tableaux, requêtes 1.B, 1.F et 3 |
| **Noah Drillaud** (guesst) | Requête personnelle, requêtes 1.D, 1.H et 1.J |
| **Yasmine Asgaraly** (yasmine337) | Travail sur la page d'accueil, templates des tableaux et des blocs `pre`, boutons, palette de couleurs et polices |

## 📄 Comptes rendus individuels

Les comptes rendus de chaque membre sont disponibles dans [`assets/Rapport/`](assets/Rapport/) :

- Michèle Lipatov — `111_LIPATOV_Michèle.pdf`
- Victor Bulot — `Victor_Bulot_111_Compte rendu.pdf`
- Yasmine Asgaraly — `Yasmine_Asgaraly_111_CRP.pdf`
- Noah Drillaud — `111_DRILLAUD_Noah.pdf`

## 🚀 Lancer le projet en local

Aucune installation n'est nécessaire :

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/garitaur/SAE-1.04.git
   ```
2. Ouvrir `index.html` dans un navigateur.

## 📜 Licence et mentions

Projet pédagogique réalisé dans le cadre de la SAÉ 1.04. Les contenus sont protégés ; toute réutilisation requiert l'accord préalable de leurs auteurs. Voir [Mentions légales](Mentions_legales.html).

---

© 2026 SAÉ 1.04 — Victor Bulot, Michèle Lipatov, Noah Drillaud, Yasmine Asgaraly
