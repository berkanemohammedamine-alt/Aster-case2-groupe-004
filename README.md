# ASTER, CASE 2 : audit d'imagerie du CCR
 
## A. Contexte, objectif et contributions
 
**CASE attribué : 2** | **Groupe** : **04**
 
**Objectif:** Expertise indépendante entre deux laboratoires (Northbridge et Westhaven) qui tirent des conclusions opposées de mêmes images simulées de cancer colorectal (marqueur EpCAM). Les rapports sont traités comme des affirmations à tester, non comme des corrigés. Les images sont des simulations pédagogiques.
 
| Membre | Rôle | Contributions |
|---|---|---|
| *berkanemohammedamine-alt* | Fiji IHC | 9 mesures `dab_area_pct`, test méthodologique, macro, section IHC |
| *pseudo_2* | Fiji IF et viabilité | 3 mesures `mean_red`, 4 comptages, tableaux de comptage, sections IF et viabilité |
| *pseudo_3* | Données et Python | Contrôle qualité, `measurements_clean.csv`, `comparison_all.csv`, `ihc_summary.csv`, graphique IHC, section qualité et FAIR |
| *pseudo_4* | Git et synthèse | Dépôt, historique, `viability_summary.csv`, graphique de viabilité, tableau IF, assemblage du README |
 
## B. Méthodes d'analyse
### 1. Immunohistochimie (EpCAM)

**Outil.** Fiji / ImageJ 2.18.0/1.54p, Java 21.0.13.1 (64-bit).

**Méthode retenue.** Déconvolution couleur (*Colour Deconvolution*, vecteurs H DAB), puis mesure de la composante DAB (Colour_2, 8-bit) sur l'image entière. Seuil 0-150 (Default, sans « Dark background »), grandeur relevée : %Area (`dab_area_pct`). Mêmes paramètres pour les 9 images, condition de leur comparabilité. Le seuil 150 se situe dans la zone creuse entre la masse des pixels bruns et le fond clair sur l'histogramme de `IHC_POS_01`. Preuves : [`results/preuves_ihc/`](results/preuves_ihc/). La macro enregistrée est dans [`results/ihc_macro.ijm`](results/ihc_macro.ijm) ; c'est une trace de la manipulation manuelle, non un script rejouable en un clic.
 
**Rôle des contrôles.** Le contrôle négatif (sans anticorps primaire) mesure le bruit de fond et la coloration non spécifique : il doit rester proche de 0. Le positif non traité donne la référence ; le traité est comparé à lui.
 
**Résultats (moyennes de 3 champs, %Area DAB).**
 
| Condition | Moyenne | Valeurs individuelles |
|---|---:|---|
| Négatif | 0,001 | 0,004 / 0,000 / 0,000 |
| Positif | 55,37 | 55,55 / 56,37 / 54,19 |
| Traité | 30,44 | 26,62 / 30,50 / 34,20 |
 
Variation positive vers traité : environ −45 %. Les moyennes de Northbridge (0,00 / 55,51 / 30,68) sont très proches des miennes.
 
**Test méthodologique (un champ par condition).** Westhaven mesure la composante hématoxyline (Colour_1) avec le même seuil. Sur `IHC_NEG_01` elle atteint 23,47 % et sur `IHC_POS_01` 13,46 % : le contrôle négatif dépasse le positif. L'hématoxyline colore les noyaux de tous les échantillons ; ce n'est donc pas un signal EpCAM. Le même sens est observé chez Westhaven (35,61 % contre 15,48 %), mais mes chiffres portent sur un seul champ et ne se comparent pas à leurs moyennes. L'hypothèse que le brun intense du DAB masque en partie les noyaux dans le positif n'a pas été testée. Export : [`results/ihc_hematoxylin_test.csv`](results/ihc_hematoxylin_test.csv).
 
**Piège rencontré.** Une conversion accidentelle de Colour_2 en RGB a donné 99,996 % sur le contrôle négatif. Cette valeur est invalide et n'a pas été retenue (capture conservée).
 
**Limites IHC.** Un %Area est une proportion de pixels sélectionnés, pas une quantité de protéine. Les images traitées dérivent des champs positifs : ce ne sont pas des réplicats biologiques indépendants, et la diminution observée ne prouve pas un effet biologique. Aucune calibration physique n'est fournie.
