# 📬 Postal Panic — Le jeu de la gouvernance des données

Un serious game de sensibilisation à la **gouvernance des données**, sous la forme d'un jeu de gestion de bureau de poste (style *Cooking Fever*). Conçu pour être utilisé en atelier client par un·e consultant·e data & IA.

## 🎮 Jouer

Le jeu est un unique fichier `index.html`, sans dépendance ni serveur : il suffit de l'ouvrir dans un navigateur (mobile ou desktop).

Pour le partager par lien, activez **GitHub Pages** sur ce dépôt :
*Settings → Pages → Deploy from a branch → `main` / root*. Le jeu sera accessible à l'adresse `https://<votre-compte>.github.io/datagovgame/`.

## 🎯 Objectifs pédagogiques

Le joueur incarne le nouveau responsable d'un bureau de poste et découvre, niveau après niveau, pourquoi la gouvernance des données change tout :

| Niveau | Titre | Concept illustré |
|---|---|---|
| 1 | 🌪️ Le grand chaos | Sans définitions ni référentiel, les données sont inexploitables — l'échec est *par design* |
| 2 | 📖 Le référentiel | Définitions partagées + source de vérité unique (glossaire métier, MDM) |
| 3 | 🔬 Les contrôles qualité | Dimensions de la qualité : **complétude**, **fraîcheur**, **cohérence** |
| 4 | 🧑‍🤝‍🧑 L'équipe gouvernance | Rôles : consommateur, data steward métier, data steward IT, data owner, domain owner — corriger à la source plutôt que réparer en boucle |

Chaque fin de niveau propose un écran « Ce qu'il faut retenir » + « Et dans votre entreprise ? » pour faire le pont avec le quotidien des participants. L'écran final récapitule la transposition jeu ↔ entreprise et propose trois questions d'ouverture pour le débrief.

Durée d'une partie complète : **15 à 20 minutes**.

## 🗂️ Contenu du dépôt

- `index.html` — le jeu complet (HTML/CSS/JS vanilla, design system « Vivid Express »)
- `GUIDE_ANIMATION.md` — guide d'animation pour le débrief en atelier

## 🛠️ Personnalisation

Tout le contenu pédagogique est dans `index.html`, en tête de la balise `<script>` :

- `REFERENTIEL` — les adresses de référence
- `LEVELS` — les lettres, dialogues, textes d'intro et de leçon de chaque niveau
- `TICKETS` / `ROLES` — les incidents du niveau 4 et les définitions des rôles

Les couleurs et styles suivent le design system défini dans les variables CSS `:root` en tête du fichier.
