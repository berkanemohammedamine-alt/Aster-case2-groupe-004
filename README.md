# ASTER, CASE 2 : audit d'imagerie du CCR
 
## A. Contexte, objectif et contributions
 
**CASE attribué : 2** | **Groupe** : **04**
 
**Objectif:** Expertise indépendante entre deux laboratoires (Northbridge et Westhaven) qui tirent des conclusions opposées à partir des mêmes images simulées de cancer colorectal (marqueur EpCAM). Les rapports sont traités comme des affirmations à tester, non comme des corrigés. Les images sont des simulations pédagogiques.
 
| Membre | Rôle | Contributions |
|---|---|---|
| *berkanemohammedamine-alt* | Fiji IHC | 9 mesures `dab_area_pct`, test méthodologique, macro, section IHC, rédaction du README |
| *pseudo_2* | Fiji IF et viabilité | 3 mesures `mean_red`, 4 comptages, tableaux de comptage, sections IF et viabilité |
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
