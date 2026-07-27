# 🎓 Guide d'animation — Potion Panic

Ce guide accompagne l'utilisation du jeu en atelier de sensibilisation à la gouvernance des données (30 à 60 min selon le format). Cible privilégiée : des clients qui veulent « faire de l'IA » — la partie se conclut sur une démonstration de **shit in, shit out**.

## Le principe

Les participants tiennent une échoppe de potions : les **ingrédients sont leurs données**. Le jeu ne fait jamais de cours. Il fait trois choses :

1. il **met en échec** le joueur avec des données pourries ;
2. il lui **dit précisément pourquoi** il a échoué (chaque perte est étiquetée par sa cause, et le bilan de fin de journée en fait un graphique) ;
3. il lui **fait acheter la solution** et **mesure le gain** — jusqu'au rejeu du Jour 1 avec le Codex, qui compare les deux essais côte à côte.

C'est cette séquence *échec → diagnostic → correctif → preuve chiffrée* qui produit le déclic. Votre rôle en atelier est de nommer ce que le jeu vient de faire ressentir.

## Format recommandé

| Séquence | Durée | Contenu |
|---|---|---|
| Cadrage | 3 min | « Vous héritez d'une échoppe. Servez les aventuriers. » Ne pas dévoiler le lien avec la data ! |
| Jour 1 | 4 min | Laisser jouer — et échouer. Puis **laisser lire l'écran de bilan** : c'est lui qui fait le travail |
| Le rejeu du Jour 1 | 3 min | Après l'achat du Codex, le jeu propose de revivre la même journée. **Ne pas sauter cette étape** |
| Mini-débrief | 5 min | Le moment le plus fort de l'atelier (voir ci-dessous) |
| Jours 2 à 5 | 9 min | Qualité à l'entrée, puis rôles, puis passage à l'échelle |
| Jour 6 : le Golem | 3 min | Le moment IA — laisser l'écran parler |
| Débrief final | 10-30 min | Transposer à l'organisation des participants |

Astuce : faire jouer en **binômes sur un seul écran** génère de la discussion (« jette-le, il est pourri ! ») qui alimente le débrief.

## Lire les écrans avec les participants

Trois éléments du jeu sont conçus pour être commentés en atelier :

- **Le bandeau rouge des pertes**, en haut de l'écran pendant la partie : il se remplit tout seul au fil des échecs (🪰 Ingrédient pourri ×3, ⚠️ Étiquette mensongère ×2…). Faites remarquer que **c'est un tableau de bord qualité qui se construit sous leurs yeux** — sauf qu'ici, personne ne l'a demandé.
- **Le graphique « Pourquoi vous avez perdu »**, en fin de journée : les mêmes causes, classées par fréquence, avec une explication d'une ligne chacune. C'est le diagnostic.
- **Le bandeau vert de la boutique** : « ✨ aurait évité 4 pertes aujourd'hui ». C'est le business case, calculé sur leurs propres données de jeu.

## Jour 1 — Le Chaos : la frustration doit être *lisible*

Ce qui arrive aux joueurs (tout est voulu) :
- commandes floues (« un élixir ! ») : sans recette écrite, servir = deviner ;
- sacs « ??? » sans étiquette : contenu aléatoire ;
- étiquettes mensongères ⚠️ : le chaudron **explose** ;
- tout pourrit à vue d'œil 🪰.

Le bilan affiche : *« Ce n'était pas vous. N commandes sur 6 étaient impossibles à deviner — et X 🪙 sont partis à la poubelle. »*

Questions de débrief :
- « Qu'avez-vous ressenti ? Était-ce un problème d'habileté ? »
- « Regardez votre graphique : quelle a été **votre** cause de perte n°1 ? » (elle diffère d'un binôme à l'autre — excellent pour la discussion)
- « Dans votre quotidien, quels sont vos sacs "???", vos étiquettes mensongères, vos ingrédients périmés ? »

Message clé : **quand les données sont mauvaises, les équipes compensent en travaillant plus — et échouent quand même.**

## Le rejeu du Jour 1 — le moment décisif de l'atelier

Après l'achat du Codex, le jeu propose : **« 🔁 REVIVRE LE JOUR 1 AVEC LE CODEX »**. Insistez pour que tout le monde le fasse.

À la fin, l'écran compare les deux essais : *Sans Codex : 2 servis · Avec Codex : 6 servis*, et conclut : *« Même talent. Mêmes clients. Une définition écrite. »*

C'est là qu'il faut poser LA question : **« Qu'est-ce qui a changé entre les deux parties ? »** La réponse — ni le talent, ni l'effort, ni l'outil de production : juste une définition partagée — est le cœur du message de toute la séance. Tout le reste de l'atelier peut s'y raccrocher.

Transposition : le **glossaire métier**. « Chez vous, "client actif", "marge", "effectif" ont-ils une définition unique ? Qui la possède ? »

## Jour 3 — L'Inspection : la qualité contrôlée à l'entrée

Le poste d'inspection permet de refuser les caisses avant qu'elles polluent les étagères. Les trois défauts inspectés sont les **dimensions de la qualité** :

| Dans le jeu | Dimension | En entreprise |
|---|---|---|
| Sac « ??? » sans étiquette | **Complétude** | Email client manquant → relance impossible |
| Ingrédient flétri / pourri 🪰 | **Fraîcheur** | Adresse périmée → colis perdu, reporting biaisé |
| Étiquette ⚠️ ≠ contenu | **Cohérence** | SIREN ≠ raison sociale, montants divergents entre systèmes |

Points de discussion : le coût de la non-qualité se paie **en aval, au prix fort** (potion explosée = client perdu) — règle du 1-10-100. Le compteur « 🪙 gâchés » du bilan chiffre exactement ça.

À la fin du jour 3, les joueurs constatent qu'ils **filtrent sans fin** : le fournisseur, lui, continue. Transition parfaite vers les rôles.

## Jour 4 — La Guilde : les rôles

Des incidents récurrents apparaissent (📜) : les joueurs, **consommateurs** de la donnée, signalent — puis routent vers le bon rôle. Bien routé, **le défaut disparaît définitivement du jeu** : c'est la différence entre pompier et plombier, rendue visible.

| Ticket du jeu | Rôle attendu | Transposition |
|---|---|---|
| Aucune règle d'étiquetage n'existe | 📐 Scribe des Recettes | **Data steward métier** : définit et documente les règles |
| Le chariot réfrigéré est en panne | 🔧 Artificier | **Data steward IT** : implémente les contrôles, répare les flux |
| L'apprenti veut accéder à la réserve rare | 👑 Maître de Guilde | **Data owner** : décide pour SON jeu de données (règles, accès) |
| Deux guildes n'ont pas les mêmes noms | 🏛️ Conseil des Archimages | **Domain owner** : arbitre les sujets transverses |

Les refus des mauvais rôles (« je répare des machines, je n'écris pas les règles ») ancrent les périmètres — les citer en débrief. Questions : « Quand vous voyez une donnée fausse, à qui le dites-vous ? Qui joue ces rôles chez vous — et lesquels sont vacants ? »

## Jour 5 — Le Grand Rush : la gouvernance rapporte

Volume doublé, cadence accélérée… et pourtant tout roule : réserve certifiée ✨, zéro gaspillage. Message : la gouvernance n'est pas une contrainte, c'est **ce qui permet de passer à l'échelle**. C'est aussi la condition d'entrée du jour 6.

## Jour 6 — Le Golem : shit in, shit out

Le moment pour lequel tout le jeu existe. Le Golem (l'IA) brasse seul, très vite, en apprenant des étagères :
1. Branché sur **l'ancienne réserve** : potions ratées et explosions en chaîne, plus vite qu'un humain. Tampon : *« Données pourries → potions pourries »*.
2. Branché sur **la réserve certifiée** : même golem, mêmes recettes — service parfait. Tampon : *« Données saines → IA fiable »*.

À dire en débrief :
- L'IA **ne juge pas** vos données ; elle les **reproduit et les amplifie**, à l'échelle et avec assurance.
- Un projet IA lancé sur des données non gouvernées, c'est acheter le Golem au Jour 1 : plus d'échecs, plus vite, plus cher.
- La feuille de route raisonnable est celle du jeu : définitions → qualité → rôles → **puis** IA.

## Débrief final — transposition

S'appuyer sur l'écran de bilan (4 piliers + 3 questions) :
1. Quels sont vos ingrédients pourris — et qui les voit passer ?
2. Où est votre Codex, et qui le tient à jour ?
3. À qui confierez-vous vos étagères… le jour où vous branchez l'IA ?

Conclusion suggérée : la différence entre le Jour 1 et le Jour 5, ce n'est ni le talent ni l'effort des joueurs — c'est la gouvernance. Et la différence entre les deux golems, ce ne sont ni les algorithmes ni les recettes — **ce sont les données**.
