# ASTER, CASE 2 : audit d'imagerie du CCR
 
## A. Contexte, objectif et contributions
 
**CASE attribué : 2** | **Groupe** : **04**
 
**Objectif:** Expertise indépendante entre deux laboratoires (Northbridge et Westhaven) qui tirent des conclusions opposées à partir des mêmes images simulées de cancer colorectal (marqueur EpCAM). Les rapports sont traités comme des affirmations à tester, non comme des corrigés. Les images sont des simulations pédagogiques.
 
| Membre | Rôle | Contributions |
|---|---|---|
| *berkanemohammedamine-alt* | Fiji IHC | 9 mesures `dab_area_pct`, test méthodologique, macro, section IHC, rédaction du README |
| *linamoulaoui* | Fiji IF et viabilité | 3 mesures `mean_red`, 4 comptages, tableaux de comptage, sections IF et viabilité |
| *pseudo_3* | Données et Python | Contrôle qualité, `measurements_clean.csv`, `comparison_all.csv`, `ihc_summary.csv`, graphique IHC, section qualité et FAIR |
| *pseudo_4* | Git et synthèse | Dépôt, historique, `viability_summary.csv`, graphique de viabilité, tableau IF, assemblage du README |
 
## B. Méthodes d'analyse

### 1. Immunohistochimie (EpCAM)

**Outil:** Fiji / ImageJ 2.18.0/1.54p, Java 21.0.13.1 (64-bit).

**Méthode retenue:** Déconvolution couleur (*Colour Deconvolution*, vecteurs H DAB), puis mesure de la composante DAB (Colour_2, 8-bit) sur l'image entière. Seuil 0-150 (Default, sans « Dark background »), grandeur relevée : %Area (`dab_area_pct`). Mêmes paramètres pour les 9 images, condition de leur comparabilité. Le seuil 150 se situe dans la zone creuse entre la masse des pixels bruns et le fond clair sur l'histogramme de `IHC_POS_01`. Preuves : [`results/preuves_ihc/`](results/preuves_ihc/). La macro enregistrée est dans [`results/ihc_macro.ijm`](results/ihc_macro.ijm) ; c'est une trace de la manipulation manuelle, non un script rejouable en un clic.
 
**Rôle des contrôles:** Le contrôle négatif (sans anticorps primaire) mesure le bruit de fond et la coloration non spécifique : il doit rester proche de 0. Le positif non traité donne la référence ; le traité est comparé à lui.
 
**Résultats (moyennes de 3 champs, %Area DAB):**
 
| Condition | Moyenne | Valeurs individuelles |
|---|---:|---|
| Négatif | 0,001 | 0,004 / 0,000 / 0,000 |
| Positif | 55,37 | 55,55 / 56,37 / 54,19 |
| Traité | 30,44 | 26,62 / 30,50 / 34,20 |
 
Variation positive vers traité : environ −45 %. Les moyennes de Northbridge (0,00 / 55,51 / 30,68) sont très proches des miennes.
 
**Test méthodologique (un champ par condition):** Westhaven mesure la composante hématoxyline (Colour_1) avec le même seuil. Sur `IHC_NEG_01` elle atteint 23,47 % et sur `IHC_POS_01` 13,46 % : le contrôle négatif dépasse le positif. L'hématoxyline colore les noyaux de tous les échantillons ; ce n'est donc pas un signal EpCAM. Le même sens est observé chez Westhaven (35,61 % contre 15,48 %), mais mes chiffres portent sur un seul champ et ne se comparent pas à leurs moyennes. L'hypothèse que le brun intense du DAB masque en partie les noyaux dans le positif n'a pas été testée. Export : [`results/ihc_hematoxylin_test.csv`](results/ihc_hematoxylin_test.csv).
 
**Limites IHC:** Un %Area est une proportion de pixels sélectionnés, pas une quantité de protéine. Les images traitées dérivent des champs positifs : ce ne sont pas des réplicats biologiques indépendants, et la diminution observée ne prouve pas un effet biologique. Aucune calibration physique n'est fournie.

### 2.2 Immunofluorescence
<!-- Membre 2 : canal mesuré (rouge), mesure sur image entière, paramètres, valeurs
mean_red (NEG / POS / TRT), preuves visuelles. Évaluer la pertinence des mesures des labos
(Northbridge : canal bleu, trois valeurs identiques ; Westhaven : canal rouge).
Le tableau comparatif IF est fait par le membre 4. -->

### 2.3 Comptage vivant/mort 
<!-- Membre 2 : séparation des canaux, seuil, taille minimale, circularité, objets de bordure,
watershed. Valeurs live_count / dead_count avant et après. Justifier la fiabilité.
Comparer avec les paramètres déclarés (200 px² contre 0 px²).
Surfaces en pixels² (aucune calibration). Tableaux de comptage dans results/. -->
 
### 2.4 Python (Colab)
<!-- Membres 3 et 4 : notebook analysis_starter.ipynb exécuté, sorties visibles.
Bibliothèques (pandas, matplotlib), versions, ordre d'exécution, fichiers produits. -->

## C. Qualité des données et évaluation FAIR

### 1. Contrôle qualité de `measurements_raw.csv`
<!-- Membre 3 : problèmes identifiés (doublons, valeurs manquantes, unités ou intitulés
de métriques incohérents, valeurs aberrantes, casse des libellés), décision pour chacun
et justification, effectifs avant et après nettoyage. Ne jamais inventer de valeurs.
Source brute inchangée ; version nettoyée dans results/measurements_clean.csv. -->
 
| Étape | Lignes |
|---|---:|
| Export brut | *à compléter* |
| Après traitement | *à compléter* |
 
### 2. Évaluation FAIR
<!-- Membre 3 : Findable / Accessible / Interoperable / Reusable.
Pistes : absence de licence, de métadonnées, de paramètres complets, de README
dans le dossier fourni, de versions de logiciels, identifiants des images,
formats ouverts (CSV, TIF). Conséquences et améliorations proposées. -->

## D. Comparaison avec les laboratoires et verdict
 
### 1. Comparaison
| Mesure | Northbridge | Westhaven | Notre équipe |
|---|---|---|---|
| IHC, NEG / POS / TRT (%) | 0,00 / 55,51 / 30,68 | 35,61 / 15,48 / 15,82 | 0,001 / 55,37 / 30,44 |
| IF, NEG / POS / TRT | 25,99 / 25,99 / 25,99 (canal bleu) | 1,58 / 64,05 / 28,81 (canal rouge) | *à compléter* |
| Viabilité avant / après (%) | 91,23 / 50,91 | 92,48 / 64,29 | *à compléter* |
 
<!-- Tableaux et graphiques : results/ihc_summary.csv, results/viability_summary.csv,
results/figures/ihc_comparison.png, results/figures/viability_comparison.png. -->
 
### 2. Verdict scientifique
<!-- À rédiger à quatre, après les résultats. Pour chaque affirmation de chaque labo :
soutenue, non soutenue ou non concluante, avec l'argument et la preuve.
Ne conclure que ce que les mesures permettent. -->
 
### 3. Limites de l'étude
- Images simulées ; les images traitées dérivent des champs positifs (pas de réplicats biologiques indépendants).
- Un seul champ IF par condition et deux champs de viabilité : aucune statistique n'est possible.
- Aucune calibration physique (surfaces en pixels²).
- *(à compléter par le groupe)*


Gestion des données et analyse immunohistochimique (IHC) avec Python



1. Introduction

Dans le cadre du projet ASTER – CASE 2, cette partie porte sur la gestion, le contrôle de la qualité et l'analyse des données immunohistochimiques (IHC) à l'aide du langage Python.

L'objectif est d'organiser les données expérimentales, de vérifier leur qualité, de réaliser une analyse statistique descriptive et de présenter les résultats sous forme graphique.

Le traitement des données a été effectué à l'aide des bibliothèques Python suivantes :

- Pandas : manipulation, organisation et analyse des tableaux de données.
- NumPy : opérations numériques et traitement des données.
- Matplotlib : création des représentations graphiques.

2. Préparation et organisation des données

Les données immunohistochimiques comprennent neuf images réparties en trois groupes expérimentaux :

- Negative : groupe témoin négatif.
- Positive untreated : groupe positif non traité.
- Treated : groupe traité.

Les mesures ont été organisées dans un tableau structuré afin de faciliter leur traitement et leur analyse avec Python.

Les principales variables étudiées sont :

- Image : identifiant de l'image analysée.
- Condition : groupe expérimental.
- Colour : catégorie de couleur utilisée pour l'analyse.
- Area : surface analysée.
- Mean : intensité moyenne du signal.
- Min : valeur minimale.
- Max : valeur maximale.
- Percent_Area : pourcentage de surface marquée.

Les données initiales ont été enregistrées dans le fichier "measurements_raw.csv", qui constitue la version originale des mesures expérimentales.

3. Contrôle de la qualité des données (Data Quality Control)

Avant de commencer l'analyse, un contrôle de qualité a été réalisé avec Python afin d'évaluer la cohérence et la fiabilité des données.

Les vérifications effectuées comprennent :

- Le nombre total de lignes et de colonnes.
- La recherche des valeurs manquantes.
- L'identification des lignes dupliquées.
- La vérification des valeurs numériques négatives.

Les résultats du contrôle sont présentés ci-dessous :

Paramètre| Résultat
Nombre de lignes avant nettoyage| 9
Nombre de lignes après nettoyage| 9
Nombre de lignes supprimées| 0
Valeurs manquantes| 0
Lignes dupliquées| 0

Aucune ligne n'a été supprimée lors du nettoyage, car aucune valeur manquante ni aucun doublon n'ont été détectés.

4. Nettoyage des données

Une étape de nettoyage a été réalisée à l'aide de Pandas afin de préparer les données pour l'analyse statistique.

Les opérations effectuées sont :

- La suppression des lignes dupliquées.
- La suppression des observations contenant des valeurs manquantes.
- La conservation des mesures valides.

Après le nettoyage, les données ont été enregistrées dans un nouveau fichier nommé "measurements_clean.csv".

La conservation séparée des données brutes et nettoyées permet d'assurer la traçabilité des traitements réalisés.

5. Analyse statistique descriptive des données IHC

Une analyse statistique descriptive a été effectuée afin de comparer les trois groupes expérimentaux.

Le paramètre principal étudié est le pourcentage de surface marquée ("Percent_Area").

Pour chaque groupe, les indicateurs statistiques suivants ont été calculés :

- Le nombre de mesures.
- La moyenne.
- L'écart-type.
- La valeur minimale.
- La valeur maximale.

Les résultats sont enregistrés dans le fichier "ihc_summary.csv".

Les moyennes rapportées sont les suivantes :

Groupe expérimental| Percent_Area moyen
Negative| 0,0013 %
Positive untreated| 55,37 %
Treated| 30,44 %

Le groupe positif non traité présente le pourcentage moyen de surface marquée le plus élevé.

Le groupe traité présente une diminution du pourcentage de surface marquée par rapport au groupe positif non traité. Cette différence suggère une réduction du marquage immunohistochimique après traitement.

Le groupe négatif présente une valeur très faible, correspondant à un faible niveau de marquage.

6. Visualisation graphique des résultats

Une représentation graphique a été réalisée à l'aide de la bibliothèque Matplotlib.

Un graphique en barres permet de comparer les moyennes du pourcentage de surface marquée entre les trois groupes expérimentaux.

Cette visualisation facilite l'interprétation des résultats et permet d'observer :

- Le faible niveau de marquage du groupe négatif.
- Le niveau élevé de marquage du groupe positif non traité.
- La diminution du marquage dans le groupe traité.

Le graphique est enregistré sous le nom "ihc_graph.png".

Figure 1 : Comparaison du pourcentage moyen de surface marquée par immunohistochimie entre les trois groupes expérimentaux.

7. Comparaison et conservation des données

Les fichiers de données ont été organisés afin de conserver les différentes étapes du traitement.

Le fichier "measurements_raw.csv" contient les données initiales, tandis que "measurements_clean.csv" contient les données après contrôle et nettoyage.

Le fichier "comparison_all.csv" permet de regrouper les données comparatives disponibles dans le projet.

Cette organisation facilite la vérification des résultats, la comparaison des données et la reproductibilité du traitement.

8. Organisation des fichiers et reproductibilité

Les fichiers générés au cours de l'analyse sont regroupés dans un dossier nommé "ASTER_results".

Fichier| Description
"measurements_raw.csv"| Données expérimentales initiales
"measurements_clean.csv"| Données après nettoyage
"comparison_all.csv"| Tableau comparatif des données
"ihc_summary.csv"| Résumé statistique des mesures IHC
"ihc_graph.png"| Graphique comparatif des groupes
"ASTER_CASE2_Membre3.ipynb"| Notebook Python contenant le code et les analyses

Le notebook Python permet de conserver les différentes étapes du travail, depuis l'importation des données jusqu'à l'analyse statistique et la génération du graphique.

9. Application des principes FAIR

La gestion des données suit les quatre principes FAIR :

Findable (Faciles à trouver)

Les fichiers sont organisés dans un dossier spécifique et possèdent des noms explicites permettant leur identification.

Accessible (Accessibles)

Les données sont conservées dans des formats numériques consultables à l'aide de logiciels compatibles, notamment Python et Excel.

Interoperable (Interopérables)

Le format CSV facilite l'échange et l'exploitation des données dans différents environnements logiciels.

Reusable (Réutilisables)

La conservation des données brutes, des données nettoyées, des résultats statistiques et du code Python permet de faciliter la vérification et la réutilisation des analyses.

10. Conclusion

Ce travail a permis de mettre en place une démarche structurée de gestion et d'analyse des données immunohistochimiques à l'aide de Python.

Le contrôle de qualité et le nettoyage ont permis de vérifier l'état des données expérimentales avant leur exploitation.

L'analyse statistique descriptive et la visualisation graphique ont facilité la comparaison des trois groupes expérimentaux.

Les résultats rapportés montrent un pourcentage moyen de surface marquée plus faible dans le groupe traité que dans le groupe positif non traité.

Enfin, l'organisation des fichiers et l'application des principes FAIR contribuent à améliorer la traçabilité, l'accessibilité, l'interopérabilité et la réutilisation des données scientifiques.


## Compte rendu — IHC / Immunofluorescence (IF) et viabilité cellulaire (`VIAB_BEFORE`)

Synthèse de la quantification d'intensité en immunofluorescence (**IF**) et de la viabilité cellulaire avant traitement (**`VIAB_BEFORE`**) à partir des exports Fiji/ImageJ (`if_fiji_export.csv`, `viab_before_summary_annotated.csv`, `viab_before_green_table (1).csv`, `viab_before_red_table (1).csv`).

> **Points de vigilance / contrôle qualité**
> - Les exports `if_fiji_export.csv` et `if_fiji_export (1).csv` sont identiques.
> - Sur l'export IF, le canal **bleu** présente les mêmes valeurs (`Mean = 25.986`, `Max = 254`, `%Area = 76.518`) pour `IF_NEG_01.tif`, `IF_POS_01.tif` et `IF_TRT_01.tif` : à vérifier avant rendu final (composite identique ou contre-coloration non recalculée séparément).
> - Les tableaux `viab_before_green_table (1).csv` (n = 52) et `viab_before_red_table (1).csv` (n = 5) correspondent au filtre `200-Infinity` (identique à `500-Infinity` sur ce jeu).

### 1. Immunofluorescence (IF) — Aire analysée : 1 482 752 px²

| Échantillon | Canal | Aire (px²) | Mean | Min | Max | %Area |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `IF_NEG_01.tif` | red | 1 482 752 | 1.578 | 0 | 6 | 78.113 |
| `IF_POS_01.tif` | red | 1 482 752 | 64.045 | 0 | 255 | 98.686 |
| `IF_TRT_01.tif` | red | 1 482 752 | 28.813 | 0 | 115 | 97.746 |
| `IF_NEG_01.tif` | blue | 1 482 752 | 25.986 | 0 | 254 | 76.518 |
| `IF_POS_01.tif` | blue | 1 482 752 | 25.986 | 0 | 254 | 76.518 |
| `IF_TRT_01.tif` | blue | 1 482 752 | 25.986 | 0 | 254 | 76.518 |

- **Ratios canal `red` (`Mean`)** : `TRT / POS` ≈ **44.99 %**, `TRT / NEG` ≈ **18.26×**, `POS / NEG` ≈ **40.59×**.

### 2. Viabilité cellulaire (`VIAB_BEFORE`)

| Filtre (`Size_px2`) | Vert (`Count`) | Rouge (`Count`) | Viabilité (comptage) | Aire verte (px²) | Aire rouge (px²) | Viabilité (aire) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `0-Infinity` | 123 | 10 | **92.48 %** | 153 416 | 4 535 | 97.13 % |
| `100-Infinity` | 55 | 5 | **91.67 %** | 152 659 | 4 524 | 97.12 % |
| `200-Infinity` | 52 | 5 | **91.23 %** | 152 189 | 4 524 | 97.11 % |
| `500-Infinity` | 52 | 5 | **91.23 %** | 152 189 | 4 524 | 97.11 % |

- **Répartition (`200-Infinity`)** : `Mean` vert = `142.908` (`%Area = 19.738`), `Mean` rouge = `146.526` (`%Area = 0.587`).
