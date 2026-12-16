# Analyse des profils journaliers de fréquentation cycliste à Paris

**Auteur :** Alain ISHEMA

**Projet :** Analyse de la fréquentation cycliste à Paris

**Module :** Profils journaliers

**Version de la documentation :** 1.0.0

---

Cette documentation accompagne les résultats statistiques,
les visualisations et les livrables analytiques du projet.

## 1. Présentation du projet

Cette analyse étudie les variations de fréquentation
cycliste selon les jours de la semaine à partir des passages
enregistrés par les compteurs.

Elle s'inscrit dans une démarche de Data Analytics combinant :

- Préparation et contrôle des données.
- Statistiques descriptives.
- Analyse de la dispersion.
- Visualisation des données.
- Interprétation métier.
- Validation et traçabilité des résultats.

L'objectif est de transformer les données de comptage
en informations utiles à la compréhension des dynamiques
temporelles de fréquentation cycliste.

## 2. Objectifs analytiques

- Identifier les jours les plus et les moins fréquentés.
- Comparer les moyennes et les médianes quotidiennes.
- Mesurer la dispersion et la régularité des volumes.
- Construire des indices de fréquentation.
- Évaluer la contribution de chaque jour au trafic global.
- Comparer les comportements en semaine et en week-end.
- Étudier la concentration du trafic par une analyse de Pareto.
- Synthétiser les profils journaliers par une heatmap.
- Garantir la cohérence et la traçabilité des résultats.

## 3. Périmètre des données

| Indicateur | Valeur |
| --- | --- |
| Date de début | 2025-10-20 |
| Date de fin | 2026-11-16 |
| Jours calendaires | 393 |
| Journées de référence | 387 |
| Journées retenues | 385 |
| Journées exclues de la référence | 2 |
| Taux de rétention de la référence | 99,48 % |
| Taux de rétention calendaire | 97,96 % |
| Volume total | 82 780 057 |
| Moyenne quotidienne | 215 013,14 |
| Médiane quotidienne | 220 717,00 |
| Seuil minimal de couverture | 95 % |
| Couverture minimale observée | 95,33 % |
| Couverture moyenne | 99,09 % |
| Couverture maximale | 100,00 % |
| Journées retenues sous le seuil | 0 |

L'unité d'observation est la journée.

L'unité de mesure est le passage cycliste comptabilisé,
et non le nombre de cyclistes uniques.

L'origine exacte des six journées d'écart entre le
périmètre calendaire et le périmètre de référence
reste à confirmer dans les traitements amont.

### Répartition des journées

| Type de jour | Journées | Volume total | Part des journées (%) | Part du trafic (%) |
| --- | --- | --- | --- | --- |
| Semaine | 277 | 64 998 313 | 71,95 | 78,52 |
| Week-end | 108 | 17 781 744 | 28,05 | 21,48 |

## 4. Méthodologie

### 4.1. Sélection des journées

La couverture quotidienne est calculée selon la formule
suivante :

```text
Couverture (%) = 100 × Compteurs valides / Compteurs attendus
```

Les journées retenues présentent une couverture
supérieure ou égale à 95 %.

Le seuil résulte d'une analyse de sensibilité comparant
quatre scénarios :

- Sans filtrage.
- Couverture minimale de 95 %.
- Couverture minimale de 98 %.
- Couverture de 100 %.

Le scénario retenu est le scénario à 95 %.

Ce choix constitue un compromis entre qualité de couverture,
conservation des observations et stabilité des résultats.

### 4.2. Classification calendaire

Les journées sont réparties en sept catégories,
du lundi au dimanche.

Deux groupes complémentaires sont constitués :

- Semaine : lundi à vendredi.
- Week-end : samedi et dimanche.

Les jours fériés ne font pas l'objet d'une classification
spécifique.

### 4.3. Démarche analytique

1. Sélection du périmètre analytique.
2. Agrégation des passages quotidiens.
3. Calcul des statistiques descriptives.
4. Analyse de la fréquentation et de la dispersion.
5. Construction des indices et classements.
6. Analyse des contributions au trafic.
7. Analyse de Pareto.
8. Comparaison semaine et week-end.
9. Normalisation et visualisation.
10. Validation transversale.
11. Exportation et contrôle des livrables.

## 5. Indicateurs statistiques

| Indicateur | Définition ou formule | Unité |
| --- | --- | --- |
| nombre_journees | Nombre de journées retenues dans une catégorie | — |
| volume_total | Somme des passages quotidiens | Passages |
| moyenne_quotidienne | Somme des passages / nombre de journées | Passages par jour |
| mediane_quotidienne | Quantile à 50 % des passages quotidiens | — |
| minimum | Plus faible volume quotidien observé | — |
| maximum | Plus fort volume quotidien observé | — |
| variance | Somme des écarts quadratiques / (n - 1) | — |
| ecart_type | Racine carrée de la variance | Passages |
| q1 | Quantile à 25 % | — |
| q3 | Quantile à 75 % | — |
| etendue | Maximum - minimum | — |
| iqr | Q3 - Q1 | Passages |
| coefficient_variation_pct | 100 * ecart_type / moyenne_quotidienne | % |
| iqr_relatif_pct | 100 * IQR / mediane_quotidienne | % |
| indice_frequentation | 100 * moyenne_quotidienne_categorie / moyenne_quotidienne_globale | — |
| part_trafic_pct | 100 * volume_categorie / volume_total | — |
| poids_calendaire_pct | 100 * nombre_journees_categorie / nombre_journees_total | — |
| ecart_contribution_points | part_trafic_pct - poids_calendaire_pct | Points de pourcentage |

La variance et l'écart-type utilisent la convention
d'échantillonnage `ddof=1`.

Les quartiles sont calculés par interpolation linéaire.

Ces conventions ont fait l'objet de vérifications
complémentaires sur les sept catégories journalières.

La documentation détaillée est disponible dans le fichier
[paramètres méthodologiques](parametres_methodologiques.json).

## 6. Résultats principaux

### 6.1. Profils journaliers

| Jour | Journées | Volume total | Moyenne quotidienne | Médiane | CV (%) |
| --- | --- | --- | --- | --- | --- |
| Lundi | 56 | 12 634 024 | 225 607,57 | 223 313,00 | 21,47 |
| Mardi | 56 | 13 791 927 | 246 284,41 | 252 290,00 | 25,11 |
| Mercredi | 55 | 13 052 247 | 237 313,58 | 246 586,00 | 26,28 |
| Jeudi | 54 | 13 294 356 | 246 191,78 | 252 017,00 | 27,15 |
| Vendredi | 56 | 12 225 759 | 218 317,12 | 213 210,00 | 26,81 |
| Samedi | 54 | 9 665 088 | 178 983,11 | 174 313,50 | 26,15 |
| Dimanche | 54 | 8 116 656 | 150 308,44 | 149 176,50 | 31,74 |

### 6.2. Fréquentation

Le jour présentant la moyenne quotidienne la plus élevée
est le **Mardi**, avec
**246 284,41 passages par jour**.

Le jour présentant la moyenne quotidienne la plus faible
est le **Dimanche**, avec
**150 308,44 passages par jour**.

### 6.3. Régularité et variabilité

Le **Lundi** présente le coefficient
de variation le plus faible, soit
**21,47 %**.

Le **Dimanche** présente le coefficient
de variation le plus élevé, soit
**31,74 %**.

Un volume élevé ne signifie pas nécessairement
une fréquentation plus régulière.

### 6.4. Comparaison semaine et week-end

| Indicateur | Semaine | Week-end | Écart absolu | Écart relatif (%) |
| --- | --- | --- | --- | --- |
| moyenne_quotidienne | 234 650,95 | 164 645,78 | -70 005,17 | -29,83 |
| mediane_quotidienne | 237 040,00 | 162 634,00 | -74 406,00 | -31,39 |
| ecart_type | 60 472,73 | 49 191,85 | -11 280,87 | -18,65 |
| coefficient_variation_pct | 25,77 | 29,88 | 4,11 | 15,93 |
| iqr | 74 638,00 | 66 008,00 | -8 630,00 | -11,56 |
| iqr_relatif_pct | 31,49 | 40,59 | 9,10 | 28,90 |

La variation relative de la fréquentation moyenne
du week-end par rapport à la semaine est de
**-29,83 %**.

Le coefficient de variation du week-end dépasse celui
de la semaine de
**4,11 points de pourcentage**.

Le week-end présente une fréquentation moyenne plus faible,
mais une variabilité relative plus importante.

Les écarts absolus sont calculés comme la valeur du
week-end moins celle de la semaine.

Les écarts relatifs utilisent la semaine comme référence.

### 6.5. Analyse de Pareto

| Seuil (%) | Nombre de catégories | Part des catégories (%) | Contribution cumulée (%) |
| --- | --- | --- | --- |
| 50 | 4 | 57,14 | 63,75 |
| 80 | 6 | 85,71 | 90,19 |

Les deux catégories les plus contributrices
représentent **32,72 %**
du trafic total.

Le principe classique de concentration 80/20
n'est pas observé sur ce périmètre.

Les volumes cumulés doivent être interprétés en tenant
compte du nombre de journées représentées par catégorie.

### 6.6. Implications métier

Les profils journaliers peuvent contribuer à :

- Identifier les périodes de fréquentation élevée.
- Orienter les réflexions sur la capacité des infrastructures.
- Adapter la surveillance des compteurs.
- Identifier les journées nécessitant des analyses complémentaires.
- Construire des références pour le suivi temporel du trafic.

Ces applications constituent des pistes d'exploitation
et non des décisions opérationnelles directement validées
par cette seule analyse descriptive.

## 7. Visualisations

Neuf visualisations ont été produites.

Chaque graphique est disponible en PNG à 300 DPI
et au format SVG.

Les visualisations couvrent :

1. Moyenne et médiane quotidiennes.
2. Indice de fréquentation.
3. Distribution des volumes.
4. Variabilité relative.
5. Relation entre fréquentation et variabilité.
6. Contribution au trafic et poids calendaire.
7. Analyse de Pareto.
8. Comparaison semaine et week-end.
9. Heatmap des profils journaliers.

### Normalisation de la heatmap

La normalisation Min-Max est appliquée séparément
à chaque indicateur.

```text
Valeur normalisée = (x - minimum) / (maximum - minimum)
```

Les valeurs normalisées sont comprises entre 0 et 1.

Une valeur élevée traduit une position élevée pour
l'indicateur considéré, sans jugement automatique
de performance.

### Visualisation 1 — 01 frequentation moyenne mediane

![01 frequentation moyenne mediane](../visualisations/01_frequentation_moyenne_mediane.png)

### Visualisation 2 — 02 indice frequentation

![02 indice frequentation](../visualisations/02_indice_frequentation.png)

### Visualisation 3 — 03 distribution frequentation

![03 distribution frequentation](../visualisations/03_distribution_frequentation.png)

### Visualisation 4 — 04 variabilite relative

![04 variabilite relative](../visualisations/04_variabilite_relative.png)

### Visualisation 5 — 05 volume regularite

![05 volume regularite](../visualisations/05_volume_regularite.png)

### Visualisation 6 — 06 contribution trafic calendrier

![06 contribution trafic calendrier](../visualisations/06_contribution_trafic_calendrier.png)

### Visualisation 7 — 07 pareto trafic cycliste

![07 pareto trafic cycliste](../visualisations/07_pareto_trafic_cycliste.png)

### Visualisation 8 — 08 comparaison semaine weekend

![08 comparaison semaine weekend](../visualisations/08_comparaison_semaine_weekend.png)

### Visualisation 9 — 09 heatmap profils journaliers

![09 heatmap profils journaliers](../visualisations/09_heatmap_profils_journaliers.png)

## 8. Contrôles qualité

### 8.1. Validation analytique transversale

| Indicateur | Résultat |
| --- | --- |
| Comparaisons numériques | 72 |
| Valeurs numériques contrôlées | 397 |
| Contrôles de périmètre | 8 |
| Contrôles des seuils | 2 |
| Contrôles analytiques totaux | 82 |
| Contrôles conformes | 82 |
| Contrôles non conformes | 0 |
| Taux de conformité | 100,00 % |
| Écart numérique maximal | 5.329071e-15 |

### 8.2. Validation technique des CSV de contrôle qualité

| Indicateur | Résultat |
| --- | --- |
| Fichiers CSV de contrôle validés | 21 |
| Critères par fichier | 14 |
| Contrôles techniques | 294 |
| Contrôles conformes | 294 |
| Contrôles non conformes | 0 |
| Cellules contrôlées | 790 |
| Valeurs numériques contrôlées | 444 |
| Taux de conformité | 100,00 % |

### 8.3. Validation de la documentation JSON

Le fichier JSON a été soumis à
**15 contrôles techniques**,
dont **15 conformes**.

Sept conventions statistiques ont également été vérifiées
sur 49 valeurs numériques.

L'intégrité des fichiers contrôlés est vérifiée
à l'aide d'empreintes SHA-256.

Les contrôles analytiques et les contrôles techniques
constituent deux niveaux de validation distincts.

La conformité des contrôles ne garantit pas
l'absence de biais dans les données sources.

## 9. Organisation des livrables

L'organisation cible comprend 58 fichiers.

```text
exports/profils_journaliers/
│
├── donnees_analytiques/
│   └── 1 fichier CSV
│
├── statistiques_descriptives/
│   └── 16 fichiers CSV
│
├── visualisations/
│   ├── 9 fichiers PNG
│   └── 9 fichiers SVG
│
├── controles_qualite/
│   └── 21 fichiers CSV
│
└── documentation/
    ├── parametres_methodologiques.json
    └── README.md
```

| Catégorie | Format | Nombre prévu |
| --- | --- | --- |
| Données analytiques | CSV | 1 |
| Statistiques descriptives | CSV | 16 |
| Visualisations | PNG / SVG | 18 |
| Contrôles qualité | CSV | 21 |
| Documentation | JSON / MD | 2 |
| Total |  | 58 |

## 10. Inventaire des fichiers

L'inventaire ci-dessous présente les 57 fichiers
déjà exportés avant la construction du présent README.

Le README constitue le 58e livrable prévu.

Les liens sont relatifs au dossier de documentation.

| Catégorie | Fichier | Format | Taille (octets) |
| --- | --- | --- | --- |
| donnees_analytiques | [donnees_quotidiennes_profils.csv](../donnees_analytiques/donnees_quotidiennes_profils.csv) | CSV | 35 685 |
| statistiques_descriptives | [analyse_pareto.csv](../statistiques_descriptives/analyse_pareto.csv) | CSV | 603 |
| statistiques_descriptives | [classement_contribution.csv](../statistiques_descriptives/classement_contribution.csv) | CSV | 1 282 |
| statistiques_descriptives | [classement_frequentation.csv](../statistiques_descriptives/classement_frequentation.csv) | CSV | 1 019 |
| statistiques_descriptives | [classement_regularite.csv](../statistiques_descriptives/classement_regularite.csv) | CSV | 750 |
| statistiques_descriptives | [comparaison_semaine_weekend.csv](../statistiques_descriptives/comparaison_semaine_weekend.csv) | CSV | 549 |
| statistiques_descriptives | [comparaison_volume_regularite.csv](../statistiques_descriptives/comparaison_volume_regularite.csv) | CSV | 763 |
| statistiques_descriptives | [contribution_trafic.csv](../statistiques_descriptives/contribution_trafic.csv) | CSV | 1 014 |
| statistiques_descriptives | [distribution_jours.csv](../statistiques_descriptives/distribution_jours.csv) | CSV | 546 |
| statistiques_descriptives | [indicateurs_heatmap.csv](../statistiques_descriptives/indicateurs_heatmap.csv) | CSV | 1 374 |
| statistiques_descriptives | [matrice_brute_heatmap.csv](../statistiques_descriptives/matrice_brute_heatmap.csv) | CSV | 1 269 |
| statistiques_descriptives | [matrice_normalisee_heatmap.csv](../statistiques_descriptives/matrice_normalisee_heatmap.csv) | CSV | 1 175 |
| statistiques_descriptives | [statistiques_profils_journaliers.csv](../statistiques_descriptives/statistiques_profils_journaliers.csv) | CSV | 1 552 |
| statistiques_descriptives | [statistiques_semaine_weekend.csv](../statistiques_descriptives/statistiques_semaine_weekend.csv) | CSV | 663 |
| statistiques_descriptives | [synthese_indicateurs_journaliers.csv](../statistiques_descriptives/synthese_indicateurs_journaliers.csv) | CSV | 1 995 |
| statistiques_descriptives | [synthese_semaine_weekend.csv](../statistiques_descriptives/synthese_semaine_weekend.csv) | CSV | 628 |
| statistiques_descriptives | [variabilite_journaliere.csv](../statistiques_descriptives/variabilite_journaliere.csv) | CSV | 1 431 |
| visualisations | [01_frequentation_moyenne_mediane.png](../visualisations/01_frequentation_moyenne_mediane.png) | PNG | 242 714 |
| visualisations | [01_frequentation_moyenne_mediane.svg](../visualisations/01_frequentation_moyenne_mediane.svg) | SVG | 16 636 |
| visualisations | [02_indice_frequentation.png](../visualisations/02_indice_frequentation.png) | PNG | 191 565 |
| visualisations | [02_indice_frequentation.svg](../visualisations/02_indice_frequentation.svg) | SVG | 13 178 |
| visualisations | [03_distribution_frequentation.png](../visualisations/03_distribution_frequentation.png) | PNG | 249 931 |
| visualisations | [03_distribution_frequentation.svg](../visualisations/03_distribution_frequentation.svg) | SVG | 25 456 |
| visualisations | [04_variabilite_relative.png](../visualisations/04_variabilite_relative.png) | PNG | 256 535 |
| visualisations | [04_variabilite_relative.svg](../visualisations/04_variabilite_relative.svg) | SVG | 15 956 |
| visualisations | [05_volume_regularite.png](../visualisations/05_volume_regularite.png) | PNG | 289 563 |
| visualisations | [05_volume_regularite.svg](../visualisations/05_volume_regularite.svg) | SVG | 18 767 |
| visualisations | [06_contribution_trafic_calendrier.png](../visualisations/06_contribution_trafic_calendrier.png) | PNG | 263 344 |
| visualisations | [06_contribution_trafic_calendrier.svg](../visualisations/06_contribution_trafic_calendrier.svg) | SVG | 20 651 |
| visualisations | [07_pareto_trafic_cycliste.png](../visualisations/07_pareto_trafic_cycliste.png) | PNG | 371 654 |
| visualisations | [07_pareto_trafic_cycliste.svg](../visualisations/07_pareto_trafic_cycliste.svg) | SVG | 24 318 |
| visualisations | [08_comparaison_semaine_weekend.png](../visualisations/08_comparaison_semaine_weekend.png) | PNG | 514 705 |
| visualisations | [08_comparaison_semaine_weekend.svg](../visualisations/08_comparaison_semaine_weekend.svg) | SVG | 31 240 |
| visualisations | [09_heatmap_profils_journaliers.png](../visualisations/09_heatmap_profils_journaliers.png) | PNG | 651 332 |
| visualisations | [09_heatmap_profils_journaliers.svg](../visualisations/09_heatmap_profils_journaliers.svg) | SVG | 51 528 |
| controles_qualite | [anomalies_perimetre.csv](../controles_qualite/anomalies_perimetre.csv) | CSV | 93 |
| controles_qualite | [anomalies_seuils_pareto.csv](../controles_qualite/anomalies_seuils_pareto.csv) | CSV | 89 |
| controles_qualite | [anomalies_validation_transversale.csv](../controles_qualite/anomalies_validation_transversale.csv) | CSV | 169 |
| controles_qualite | [bilan_global_validation.csv](../controles_qualite/bilan_global_validation.csv) | CSV | 643 |
| controles_qualite | [comparaison_sources.csv](../controles_qualite/comparaison_sources.csv) | CSV | 778 |
| controles_qualite | [controle_boxplot.csv](../controles_qualite/controle_boxplot.csv) | CSV | 689 |
| controles_qualite | [controle_groupes_indices.csv](../controles_qualite/controle_groupes_indices.csv) | CSV | 255 |
| controles_qualite | [controle_indices_contribution.csv](../controles_qualite/controle_indices_contribution.csv) | CSV | 467 |
| controles_qualite | [indicateurs_cles_validation.csv](../controles_qualite/indicateurs_cles_validation.csv) | CSV | 369 |
| controles_qualite | [qualite_couverture_journaliere.csv](../controles_qualite/qualite_couverture_journaliere.csv) | CSV | 395 |
| controles_qualite | [synthese_globale_controles.csv](../controles_qualite/synthese_globale_controles.csv) | CSV | 267 |
| controles_qualite | [validation_coherence_heatmap_semaine_weekend.csv](../controles_qualite/validation_coherence_heatmap_semaine_weekend.csv) | CSV | 445 |
| controles_qualite | [validation_dispersion.csv](../controles_qualite/validation_dispersion.csv) | CSV | 1 008 |
| controles_qualite | [validation_indices_contributions.csv](../controles_qualite/validation_indices_contributions.csv) | CSV | 853 |
| controles_qualite | [validation_matrice_brute_heatmap.csv](../controles_qualite/validation_matrice_brute_heatmap.csv) | CSV | 415 |
| controles_qualite | [validation_matrice_normalisee_heatmap.csv](../controles_qualite/validation_matrice_normalisee_heatmap.csv) | CSV | 415 |
| controles_qualite | [validation_pareto.csv](../controles_qualite/validation_pareto.csv) | CSV | 274 |
| controles_qualite | [validation_perimetre.csv](../controles_qualite/validation_perimetre.csv) | CSV | 354 |
| controles_qualite | [validation_semaine_weekend.csv](../controles_qualite/validation_semaine_weekend.csv) | CSV | 277 |
| controles_qualite | [validation_seuils_pareto.csv](../controles_qualite/validation_seuils_pareto.csv) | CSV | 181 |
| controles_qualite | [validation_tendance_centrale.csv](../controles_qualite/validation_tendance_centrale.csv) | CSV | 896 |
| documentation | [parametres_methodologiques.json](parametres_methodologiques.json) | JSON | 16 407 |

## 11. Guide d'utilisation et reproductibilité

### 11.1. Exploitation des données

Les fichiers CSV utilisent :

- Un encodage UTF-8 avec BOM.
- Une virgule comme séparateur.
- Des champs vides pour les valeurs manquantes.
- Des en-têtes conservés pour les tables vides.

Ils peuvent être exploités dans Python, Excel ou Power BI.

Exemple de lecture depuis la racine du projet :

```python
import pandas as pd

df = pd.read_csv(
    "exports/profils_journaliers/donnees_analytiques/"
    "donnees_quotidiennes_profils.csv",
    encoding="utf-8-sig",
    sep=",",
    parse_dates=["date"]
)

print(df.head())
```

### 11.2. Consultation des paramètres méthodologiques

```python
import json

with open(
    "exports/profils_journaliers/documentation/"
    "parametres_methodologiques.json",
    encoding="utf-8"
) as fichier:

    parametres = json.load(fichier)

print(parametres["perimetre_analytique"])
```

### 11.3. Reproduction de l'analyse

Depuis la racine du projet :

1. Disposer des données sources.
2. Installer les dépendances nécessaires.
3. Ouvrir le notebook `projet_velo_paris.ipynb`.
4. Vérifier les chemins d'accès aux données.
5. Redémarrer le noyau Jupyter.
6. Exécuter les cellules dans leur ordre d'origine.
7. Vérifier les résultats des contrôles qualité.
8. Comparer les livrables aux résultats attendus.

Les paramètres méthodologiques sont centralisés dans
[parametres_methodologiques.json](parametres_methodologiques.json).

## 12. Environnement technique

| Composant | Version ou valeur |
| --- | --- |
| python | 3.12.7 |
| pandas | 2.2.2 |
| numpy | 1.26.4 |
| matplotlib | 3.9.2 |
| seaborn | 0.13.2 |
| systeme_exploitation | Darwin |
| architecture | arm64 |

Les versions correspondent à l'environnement
utilisé pour produire les résultats documentés.

## 13. Limites méthodologiques

1. Les passages comptabilisés ne représentent pas un nombre de cyclistes uniques.
2. Le filtrage selon la couverture améliore la qualité du périmètre mais peut introduire un biais de sélection.
3. Les jours fériés ne sont pas distingués des autres jours de leur catégorie calendaire.
4. Les différences de fréquentation observées ne constituent pas une démonstration causale.
5. Les volumes cumulés dépendent notamment du nombre de journées par catégorie.
6. Les valeurs normalisées de la heatmap ne sont pas directement comparables entre indicateurs de nature différente.
7. La couverture des compteurs ne garantit pas à elle seule l'exhaustivité des déplacements cyclistes à Paris.
8. Le format CSV ne conserve pas nativement les types pandas ni la distinction entre certaines chaînes vides et valeurs manquantes.
9. L'origine exacte des six journées d'écart entre le calendrier et le périmètre de référence doit être confirmée.

Les résultats doivent être interprétés comme des
observations descriptives sur le périmètre étudié.

Les règles éventuelles de départage des classements
en cas d'égalité restent à confirmer dans le notebook.

Aucun test de significativité statistique n'est revendiqué
dans cette analyse descriptive.

## 14. Conclusion

L'analyse porte sur **385 journées**
et **82 780 057 passages cyclistes comptabilisés**.

Elle met en évidence des différences de fréquentation
et de variabilité entre les catégories calendaires.

Les jours de semaine présentent une fréquentation moyenne
supérieure à celle du week-end.

Le week-end présente toutefois une variabilité relative
plus importante.

L'analyse de Pareto ne révèle pas de concentration
classique de type 80/20.

La combinaison des statistiques descriptives,
des visualisations et des contrôles qualité permet
de disposer d'une base analytique documentée
pour des analyses complémentaires de la mobilité cycliste.

## 15. Auteur

**Alain ISHEMA**

Data Analyst — Analyse de données, Business Intelligence
et aide à la décision.

Projet portfolio réalisé avec Python et Jupyter Notebook.
