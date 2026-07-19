# 🎓 Guide d'animation — Potion Panic

Ce guide accompagne l'utilisation du jeu en atelier de sensibilisation à la gouvernance des données (30 à 60 min selon le format). Cible privilégiée : des clients qui veulent « faire de l'IA » — le jeu se conclut sur **shit in, shit out**.

## Le principe

Les participants tiennent une échoppe de potions : les **ingrédients sont leurs données**. Le jeu montre — sans jamais le dire — que servir les clients est impossible tant que les ingrédients sont pourris, mal étiquetés ou incomplets… et que la solution n'est pas de « travailler plus » mais de gouverner : définitions, contrôles, rôles. La 6ᵉ journée branche une IA (le Golem) sur les étagères, et démontre visuellement qu'elle **reproduit** la qualité des données, en pire, car à grande échelle.

Dans le jeu, le texte est réduit au minimum (une phrase par fin de journée) : **le débrief, c'est vous**. Ce guide contient tout ce que le jeu ne dit pas.

## Format recommandé

| Séquence | Durée | Contenu |
|---|---|---|
| Cadrage | 3 min | « Vous héritez d'une échoppe. Servez les aventuriers. » Ne pas dévoiler le lien avec la data ! |
| Jour 1 | 4 min | Laisser jouer — et **échouer**. La frustration est le matériau du débrief |
| Mini-débrief | 5 min | Recueillir le vécu à chaud (voir Jour 1 ci-dessous) |
| Jours 2 à 5 | 10 min | La gouvernance s'achète brique par brique dans la boutique |
| Jour 6 : le Golem | 3 min | Le moment IA — laisser l'écran parler |
| Débrief final | 10-30 min | Transposer à l'organisation des participants |

Astuce : faire jouer en **binômes sur un seul écran** (téléphone ou navigateur) génère de la discussion (« jette-le, il est pourri ! ») qui alimente le débrief.

## Jour 1 — Le Chaos : la frustration est le message

Ce qui arrive aux joueurs (tout est voulu) :
- commandes floues (« un élixir ! ») : sans recettes écrites, servir = roulette ;
- sacs « ??? » sans étiquette : contenu aléatoire ;
- étiquettes mensongères ⚠️ : la potion **explose** ;
- tout pourrit à vue d'œil 🪰.

Questions de débrief :
- « Qu'avez-vous ressenti ? Était-ce un problème d'habileté ? » → Non : les ingrédients étaient le problème.
- « Dans votre quotidien, quels sont vos sacs "???", vos étiquettes mensongères, vos ingrédients périmés ? » (champs vides, codifications divergentes, fichiers plus mis à jour…)

Message clé : **quand les données sont mauvaises, les équipes compensent en travaillant plus — et échouent quand même.**

## Jour 2 — Le Codex : les définitions

L'achat du Codex rend les commandes univoques : une potion = SA recette. Transposition : le **glossaire métier** et les **définitions partagées**. Question : « Chez vous, "client actif", "marge", "effectif" ont-ils une définition unique ? Qui la possède ? »

## Jour 3 — L'Inspection : la qualité contrôlée à l'entrée

Le poste d'inspection permet de refuser les caisses avant qu'elles polluent les étagères. Les trois défauts inspectés = les **dimensions de la qualité** :

| Dans le jeu | Dimension | En entreprise |
|---|---|---|
| Sac « ??? » sans étiquette | **Complétude** | Email client manquant → relance impossible |
| Ingrédient flétri / pourri 🪰 | **Fraîcheur** | Adresse périmée → colis perdu, biais de reporting |
| Étiquette ⚠️ ≠ contenu | **Cohérence** | SIREN ≠ raison sociale, montants divergents entre systèmes |

Points de discussion : le coût de la non-qualité se paie **en aval, au prix fort** (potion explosée = client perdu) — règle du 1-10-100 ; contrôler à l'entrée coûte toujours moins cher que réparer après.

À noter pour le débrief : à la fin du jour 3, les joueurs constatent qu'ils **filtrent sans fin** — le fournisseur continue d'envoyer du pourri. Transition parfaite vers les rôles.

## Jour 4 — La Guilde : les rôles

Des incidents récurrents apparaissent (parchemins 📜) : les joueurs, **consommateurs** de la donnée, signalent — puis routent vers le bon rôle. Bien routé, **le défaut disparaît définitivement du jeu** : c'est la différence entre pompier et plombier, rendue visible.

| Ticket du jeu | Rôle attendu | Transposition |
|---|---|---|
| Aucune règle d'étiquetage n'existe | 📐 Scribe des Recettes | **Data steward métier** : définit et documente les règles |
| Le chariot réfrigéré est en panne | 🔧 Artificier | **Data steward IT** : implémente contrôles, répare les flux |
| L'apprenti veut accéder à la réserve rare | 👑 Maître de Guilde | **Data owner** : décide pour SON jeu de données (règles, accès) |
| Deux guildes n'utilisent pas les mêmes noms | 🏛️ Conseil des Archimages | **Domain owner** : arbitre les sujets transverses |

Les refus des mauvais rôles (« je répare des machines, je n'écris pas les règles ») ancrent les périmètres — les citer en débrief. Questions : « Aujourd'hui, quand vous voyez une donnée fausse, à qui le dites-vous ? Qui joue ces rôles chez vous — et lesquels sont vacants ? »

## Jour 5 — Le Grand Rush : la gouvernance rapporte

Volume doublé, cadence accélérée… et pourtant tout roule : réserve certifiée ✨, zéro déchet. Message : la gouvernance n'est pas une contrainte, c'est **ce qui permet de passer à l'échelle**. C'est aussi la condition d'entrée du jour 6.

## Jour 6 — Le Golem : shit in, shit out

Le moment pour lequel tout le jeu existe. Le Golem (l'IA) brasse tout seul, à grande vitesse, en apprenant des étagères :
1. Branché sur **l'ancienne réserve** : il enchaîne les potions ratées et les explosions — plus vite qu'un humain. Tampon : *« Données pourries → potions pourries »*.
2. Branché sur **la réserve certifiée** : même golem, mêmes recettes — service parfait. Tampon : *« Données saines → IA fiable »*.

À dire en débrief :
- L'IA **ne juge pas** vos données ; elle les **reproduit et les amplifie**, à l'échelle et avec assurance.
- Un projet IA lancé sur des données non gouvernées, c'est acheter le Golem au jour 1 : plus d'échecs, plus vite, plus cher.
- La feuille de route raisonnable est celle du jeu : définitions → qualité → rôles → **puis** IA.

## Débrief final — transposition

S'appuyer sur l'écran de bilan (4 piliers + 3 questions) :
1. Quels sont vos ingrédients pourris — et qui les voit passer ?
2. Où est votre Codex, et qui le tient à jour ?
3. À qui confierez-vous vos étagères… le jour où vous branchez l'IA ?

Conclusion suggérée : la différence entre le jour 1 et le jour 5, ce n'est ni le talent ni l'effort des joueurs — c'est la gouvernance. Et la différence entre les deux golems, ce ne sont ni les algorithmes ni les recettes — **ce sont les données**.
