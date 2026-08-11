# Rapport de Wassila

Ce dépôt contient le travail que j'ai fait pour aider une ancienne amie à créer son rapport en LaTeX.

## Le rapport

- **Titre** : *Impact des étapes de production sur le conditionnement du TSP*
- **Type** : rapport de stage d'observation, d'un mois (du 13 juillet au 12 août 2026)
- **Autrice** : Wassila Aboualkacem, Génie Industriel, ESITH
- **Lieu** : Groupe OCP, plateforme chimique de Jorf Lasfar (El Jadida)
- **Encadrant** : M. Karim Maksi
- **Version finale** : `WASSILA_ABOUALKACEM_RAPPORT_OCP.pdf` (28 pages)

## Le sujet

Le stage porte sur le **Triple Superphosphate (TSP)**, un engrais phosphaté fabriqué à Jorf Lasfar. La question du rapport est : *dans quelle mesure les étapes de production influencent-elles la qualité du conditionnement du produit fini ?*

Le travail consistait à observer la ligne de production, en atelier et en salle de contrôle, à comprendre l'enchaînement des étapes, puis à repérer les paramètres en amont (réaction, granulation, séchage, criblage) qui changent l'état du produit au moment de son conditionnement.

Le rapport conclut que trois étapes sont déterminantes :

1. **le séchage** : il fixe l'humidité résiduelle des granulés, et se règle sur une seule consigne, la température en sortie du sécheur ;
2. **la granulation** : son circuit de recyclage fait circuler environ dix fois plus de matière que le débit de produit fini ;
3. **l'enrobage** : c'est la seule étape dont le but est directement le stockage.

## Le contenu du rapport

| Partie | Contenu |
|---|---|
| Pages d'ouverture | page de garde (logos ESITH et OCP), remerciements, résumé avec mots-clés, table des matières, liste des figures |
| Notations et sigles | les sigles (OCP, TSP, DCS, DAP, MAP, NPK, ESITH) et les notations des calculs : humidité $H$, granulométrie $G$, taux de recyclage $R = Q_r/Q_p$, vitesse de production $V = P/t_m$, consommation spécifique $c = C/P$, etc. |
| Introduction | le phosphate au Maroc, le cadre du stage, la question étudiée et le plan |
| 1. Présentation de l'organisme d'accueil | le Groupe OCP, le site de Jorf Lasfar (photos de l'entrée et de la visite), l'organisation du site et le cadre du stage |
| 2. Le TSP : produit et procédé | l'usage du TSP, les étapes de production (schéma TikZ avec les points de prélèvement), la vue d'index de l'unité 107F, le conditionnement et le stockage |
| 3. Le contrôle qualité en laboratoire | les paramètres suivis et leurs spécifications, les points de prélèvement et les fréquences d'analyse, la conduite à tenir en cas de dérive |
| 4. Missions et démarche d'observation | l'objectif, la démarche, puis les observations étape par étape avec les synoptiques du système de contrôle (DCS) : réacteur, préneutraliseur, granulateur, sécheur, criblage et broyage, refroidissement ; les relevés de production (bilan par poste, bilan des consommations) |
| 5. Impact des étapes sur le conditionnement | une grille d'analyse (effet d'un excès ou d'un manque à chaque étape sur le produit conditionné) et les trois étapes les plus déterminantes |
| 6. Bilan personnel | les notions de génie industriel retrouvées sur le terrain |
| Conclusion et Sources | le résumé des constats (tableau des trois étapes) et les sources utilisées |

## Ce que j'ai fait

- mise en page complète du rapport en LaTeX (`Rapport.tex`) : page de garde, styles des titres, couleurs, tableaux (`booktabs`, `tabularx`), figures, liste des figures ;
- schéma des étapes de production du TSP dessiné en TikZ ;
- traitement des photos et des captures du DCS : les versions recadrées utilisées sont dans `images/`, les originaux dans `images/originaux/`, et les photos écartées dans `images/originaux/non-retenues/` ;
- rédaction et structuration des parties à partir des notes et des photos du stage ;
- vérification des données du chapitre 1 et ajout d'une page Sources ;
- suivi des versions dans `CHANGELOG.md`.

## Les fichiers

| Fichier ou dossier | Rôle |
|---|---|
| `Rapport.tex` | le code source LaTeX du rapport |
| `WASSILA_ABOUALKACEM_RAPPORT_OCP.pdf` | le rapport final compilé |
| `Rapport copy.pdf`, `Rapport copy 2.pdf`, `Rapport copy 3.pdf` | des versions intermédiaires du PDF |
| `images/` | les photos du site et les captures du DCS utilisées dans le rapport |
| `Logo-ESITH.png`, `LOGO-OCP` | les logos de la page de garde |
| `CHANGELOG.md` | l'historique des versions |

## Compiler le rapport

```bash
pdflatex Rapport.tex
pdflatex Rapport.tex
```

La deuxième compilation met à jour la table des matières et la liste des figures.
