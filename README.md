# ⚗️ Potion Panic — l'Échoppe de l'Alchimiste

Un serious game de sensibilisation à la **gouvernance des données**, façon jeu de gestion temps réel (style *Cooking Fever*) dans un univers héroïque-fantastique. Conçu pour être utilisé en atelier client par un·e consultant·e data & IA — en particulier auprès de clients qui veulent « faire de l'IA » : la partie se conclut sur une démonstration visuelle de **« shit in, shit out »**.

## 🎮 Jouer

Le jeu est un unique fichier `index.html`, sans dépendance ni serveur : il suffit de l'ouvrir dans un navigateur (idéalement mobile ou fenêtre étroite, format portrait).

Pour le partager par lien, activez **GitHub Pages** sur ce dépôt :
*Settings → Pages → Deploy from a branch → `main` / root*. Le jeu sera accessible à l'adresse `https://<votre-compte>.github.io/datagovgame/`.

## 🧪 Le principe

Vous tenez une échoppe de potions ; les **ingrédients sont vos données**. En temps réel, les aventuriers commandent (patience limitée ❤️), les livraisons arrivent, et les problèmes de données se **voient** au lieu de se lire :

- 🪰 les ingrédients **pourrissent** sous vos yeux (fraîcheur) ;
- 🎒 les sacs « ??? » sans étiquette ont un contenu aléatoire (complétude) ;
- ⚠️ les étiquettes mensongères font **exploser** le chaudron (cohérence) ;
- 🤷 sans Codex, « un élixir ! » peut désigner trois potions (définitions).

## 📅 La progression (6 journées, ~20 min)

| Jour | Titre | Ce qu'on apprend |
|---|---|---|
| 1 | 🌪️ Le Chaos | Sans gouvernance, l'échec est *par design* — ce ne sont pas les joueurs, ce sont les données |
| 2 | 📖 Le Codex | Les définitions partagées (glossaire métier) rendent les commandes univoques |
| 3 | 🔍 L'Inspection | Contrôler la qualité **à l'entrée** : complétude, fraîcheur, cohérence |
| 4 | 🏰 La Guilde | Les rôles : signaler (consommateur), définir (steward métier), réparer (steward IT), décider (data owner), arbitrer (domain owner). Bien routé, un problème disparaît **à la source** |
| 5 | ⚡ Le Grand Rush | La gouvernance permet le passage à l'échelle |
| 6 | 🤖 Le Golem | L'IA branchée sur les étagères : données pourries → potions pourries ; données saines → IA fiable |

Entre les journées, la **boutique de la guilde** vend les briques de gouvernance (Codex, Poste d'inspection, Charte, Golem) : la gouvernance s'achète et se constate, elle ne se subit pas.

## 🗂️ Contenu du dépôt

- `index.html` — le jeu complet (HTML/CSS/JS vanilla, aucun asset externe requis)
- `GUIDE_ANIMATION.md` — guide d'animation : déroulé d'atelier, questions de débrief par journée, tables de transposition jeu ↔ entreprise

## 🛠️ Personnalisation

Tout le contenu est dans `index.html`, en tête de la balise `<script>` :

- `ING` / `POTIONS` — ingrédients et recettes
- `DAYS` — les 6 journées (difficulté, pollution des livraisons, leçons, boutique)
- `TICKETS` / `ROLES` — les incidents du jour 4 et les définitions des rôles

Les couleurs suivent les variables CSS `:root` en tête du fichier (palette fantasy violet/or/émeraude, style « juicy » tactile).
