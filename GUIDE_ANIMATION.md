# 🎓 Guide d'animation — Postal Panic

Ce guide accompagne l'utilisation du jeu en atelier de sensibilisation à la gouvernance des données (30 à 60 min selon le format).

## Format recommandé

| Séquence | Durée | Contenu |
|---|---|---|
| Cadrage | 5 min | « Vous reprenez un bureau de poste. Votre seul travail : livrer les lettres. » Ne pas dévoiler le lien avec la data ! |
| Jeu — Niveau 1 | 5 min | Laisser les participants jouer (individuellement ou en binômes) et **échouer** |
| Mini-débrief | 5 min | Recueillir la frustration à chaud (voir questions ci-dessous) |
| Jeu — Niveaux 2 à 4 | 12 min | Progression : référentiel → qualité → rôles |
| Débrief final | 10-25 min | Transposer à l'organisation des participants |

Astuce : faire jouer en **binômes sur un seul écran** génère de la discussion (« mais non, renvoie-la ! ») qui alimente le débrief.

## Débrief après le niveau 1 — la frustration est le message

Questions à poser :
- « Qu'avez-vous ressenti ? » (frustration, injustice, hasard)
- « Était-ce un problème de compétence de votre part ? » → Non : **sur 10 lettres, seules 5 étaient objectivement triables**. Le jeu est truqué, comme le quotidien d'une équipe qui travaille avec de mauvaises données.
- « À quoi ressemble cette situation dans votre quotidien ? » (fichiers Excel divergents, doublons clients, reporting contesté en comité…)

Message clé : **quand les données sont mauvaises, les gens compensent en travaillant plus — et échouent quand même.**

## Débrief après le niveau 2 — définitions et référentiel

- Le référentiel a transformé des lettres « impossibles » (nom seul) en lettres livrables → la valeur d'une **source de vérité unique** (MDM, référentiel client/produit).
- La définition « adresse valide = 4 champs » a permis de **refuser proprement** les lettres non conformes → refuser une donnée non conforme à l'entrée, c'est de la gouvernance, pas de la bureaucratie.
- Question : « Chez vous, "client actif", "chiffre d'affaires", "effectif" ont-ils une définition unique et partagée ? Qui la possède ? »

## Débrief après le niveau 3 — les dimensions de la qualité

Faire nommer les trois défauts rencontrés et leur traduction :

| Dans le jeu | Dimension | En entreprise |
|---|---|---|
| Champ vide sur l'enveloppe | **Complétude** | Email client manquant → relance impossible |
| Tampon « MàJ 2019 », client déménagé | **Fraîcheur** | Adresse de livraison périmée → colis perdu, RGPD |
| CP 75001 + ville « Lyon » | **Cohérence** | SIREN ≠ raison sociale, montants divergents entre systèmes |

Points de discussion :
- La métadonnée « MàJ 2019 » sur l'enveloppe = l'importance de **tracer la fraîcheur** (data lineage, timestamps).
- Livrer une lettre défectueuse sans contrôle = lettre perdue → **le coût de la non-qualité est payé en aval, au prix fort** (règle du 1-10-100).

## Débrief après le niveau 4 — les rôles

Le cœur du message : **corriger les lettres une par une ne suffit pas ; il faut corriger la source — et pour cela, des rôles clairs.**

| Rôle | Dans le jeu | Responsabilité |
|---|---|---|
| 🙋 Consommateur | Le joueur, qui signale via les tickets | Utilise la donnée, remonte les anomalies |
| 📐 Data Steward métier | Formalise la règle de complétude | Définit et documente les règles métier |
| 🔧 Data Steward IT | Répare le flux de synchronisation | Implémente les contrôles, maintient les flux |
| 👑 Data Owner | Valide l'accès du Marketing | Décide pour son jeu de données : règles, usages, accès |
| 🏛️ Domain Owner | Arbitre l'identifiant Courrier/Colis | Tranche les sujets transverses entre domaines |

Les mauvais routages de tickets déclenchent des refus explicatifs (« ce n'est pas mon rôle ») : les citer en débrief pour ancrer les périmètres.

Questions :
- « Aujourd'hui, quand vous constatez une donnée fausse, que faites-vous ? À qui le dites-vous ? »
- « Qui joue (formellement ou non) chacun de ces rôles chez vous ? Lesquels sont vacants ? »
- Effet visible dans le jeu : une fois le ticket bien routé, **le défaut disparaît des lettres suivantes** → un incident bien gouverné ne se reproduit pas.

## Débrief final — transposition

S'appuyer sur l'écran final du jeu (tableau de correspondance + 3 questions) :
1. Quelles sont les « lettres perdues » de votre organisation ? (chiffrer si possible : commandes non facturées, campagnes NPAI, temps passé à réconcilier des chiffres…)
2. Où est votre « référentiel d'adresses » — et qui le maintient ?
3. Qui joue aujourd'hui chacun des 5 rôles… et qui devrait ?

Conclusion suggérée : la gouvernance des données n'est pas une contrainte documentaire, c'est **ce qui rend le travail de chacun possible** — la différence entre le niveau 1 et le niveau 4 du jeu.
