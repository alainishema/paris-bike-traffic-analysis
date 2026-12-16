# 🚲 Paris Bike Traffic Analysis

**Data Analytics & Business Intelligence appliquées à la mobilité urbaine**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Work_in_progress-orange)

Projet de portfolio Data Analyst | **Alain ISHEMA**

---

## 1. Contexte et problématique métier

La mobilité cyclable représente un enjeu majeur pour l'aménagement urbain et la transition écologique.

Ce projet analyse les données de comptage cycliste à Paris afin de transformer les mesures disponibles en indicateurs fiables, documentés et exploitables pour la prise de décision.

### Questions métier

- Comment évolue la fréquentation cycliste à Paris ?
- Quels jours présentent les niveaux de fréquentation les plus élevés ?
- Quelles différences observe-t-on entre la semaine et le week-end ?
- Dans quelle mesure la qualité des données influence-t-elle les résultats ?
- Comment garantir la fiabilité des indicateurs produits ?

## 2. Principaux résultats

**Période étudiée :** du 20 octobre 2025 au 16 novembre 2026.

**Seuil minimal de couverture retenu :** 95 %.

| Indicateur clé | Résultat |
|---|---:|
| Passages cyclistes comptabilisés | **82 780 057** |
| Journées analysées | **385** |
| Couverture moyenne des mesures | **99,09 %** |
| Passages moyens par jour en semaine | 234 651 |
| Passages moyens par jour le week-end | 164 646 |
| Écart moyen week-end / semaine | **−29,83 %** |

### Enseignements métier

- Le mardi et le jeudi présentent les fréquentations moyennes les plus élevées.
- La fréquentation moyenne diminue de près de 30 % le week-end.
- Le dimanche présente la fréquentation moyenne la plus faible et la variabilité relative la plus élevée.
- Le contrôle de la couverture permet de limiter l'influence des journées insuffisamment mesurées.

Ces observations peuvent contribuer à orienter le suivi de la fréquentation et la planification des infrastructures cyclables, sans établir de relation causale.

## 3. Aperçu des visualisations

### Fréquentation moyenne et médiane par jour

![Fréquentation moyenne et médiane](exports/profils_journaliers/visualisations/01_frequentation_moyenne_mediane.png)

### Comparaison semaine et week-end

![Comparaison semaine et week-end](exports/profils_journaliers/visualisations/08_comparaison_semaine_weekend.png)

### Distribution de la fréquentation

![Distribution de la fréquentation](exports/profils_journaliers/visualisations/03_distribution_frequentation.png)

[Consulter toutes les visualisations](exports/profils_journaliers/visualisations/)

## 4. Démarche analytique

Le projet couvre plusieurs étapes du cycle de vie de l'analyse de données :

1. Compréhension de la problématique métier.
2. Exploration et audit des données.
3. Nettoyage et transformation.
4. Diagnostic de granularité.
5. Contrôle de la couverture des mesures.
6. Analyse de sensibilité.
7. Analyse statistique et temporelle.
8. Construction des indicateurs métier.
9. Visualisation et interprétation.
10. Validation, documentation et exportation des résultats.

## 5. Compétences mobilisées

| Domaine | Compétences |
|---|---|
| Data Cleaning | Nettoyage, valeurs manquantes, contrôle des doublons |
| Data Analysis | Analyse exploratoire, agrégation, segmentation |
| Statistiques | Moyenne, médiane, dispersion, coefficient de variation |
| Data Visualization | Graphiques comparatifs, distributions, heatmaps, Pareto |
| Data Quality | Contrôles de couverture, cohérence et intégrité |
| Business Analysis | Problématique métier, KPI et interprétation |
| Documentation | Traçabilité, méthodologie et exportation |
| Version Control | GitHub et organisation du projet |

### Environnement technique

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- GitHub

## 6. Qualité et validation des résultats

Une attention particulière est portée à la fiabilité des données et à la traçabilité des résultats.

| Contrôle | Résultat |
|---|---:|
| Livrables des profils journaliers validés | 58/58 |
| Contrôles techniques des formats | 814/814 |
| Contrôles de décision finale | 25/25 |
| Contrôles d'inventaire final | 21/21 |
| Anomalies finales enregistrées | 0 |
| Conformité des livrables contrôlés | 100 % |

Le notebook a été réexécuté et validé dans l'environnement de travail local.

Ces contrôles portent sur le périmètre analytique étudié et ne constituent pas une garantie d'exhaustivité des données sources.

## 7. Explorer le projet

| Ressource | Description |
|---|---|
| [Notebook principal](projet_velo_paris.ipynb) | Analyse détaillée, code Python et interprétations |
| [Analyse de sensibilité](exports/analyse_sensibilite/) | Évaluation des seuils de couverture |
| [Diagnostic de granularité](exports/diagnostic_granularite/) | Validation du niveau d'analyse |
| [Données analytiques](exports/profils_journaliers/donnees_analytiques/) | Données quotidiennes agrégées |
| [Statistiques descriptives](exports/profils_journaliers/statistiques_descriptives/) | Résultats statistiques détaillés |
| [Visualisations](exports/profils_journaliers/visualisations/) | Graphiques PNG et SVG |
| [Contrôles qualité](exports/profils_journaliers/controles_qualite/) | Registres et résultats des validations |
| [Documentation méthodologique](exports/profils_journaliers/documentation/) | Paramètres et documentation |
| [Résultats complémentaires](outputs/) | Analyses exploratoires documentées |

## 8. Organisation du dépôt

```
paris-bike-traffic-analysis/
│
├── exports/
│   ├── analyse_sensibilite/
│   ├── diagnostic_granularite/
│   └── profils_journaliers/
│       ├── donnees_analytiques/
│       ├── statistiques_descriptives/
│       ├── visualisations/
│       ├── controles_qualite/
│       └── documentation/
│
├── outputs/
├── projet_velo_paris.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## 9. Installation et reproduction

Cloner le dépôt :

```bash
git clone https://github.com/alainishema/paris-bike-traffic-analysis.git

cd paris-bike-traffic-analysis
```

Installer les dépendances dans un environnement Python dédié :

```bash
python -m pip install -r requirements.txt
```

Ouvrir le notebook :

```bash
jupyter notebook projet_velo_paris.ipynb
```

**Important :** les fichiers sources nécessaires à la réexécution intégrale ne sont pas encore inclus dans le dépôt. Ils doivent être placés dans les chemins attendus par le notebook.

Les résultats et visualisations déjà calculés restent directement consultables sur GitHub.

La reproductibilité complète depuis un nouveau téléchargement du dépôt reste à finaliser.

## 10. Source des données et licence

- **Source :** Paris Open Data — Ville de Paris.
- **Jeu de données identifié :** Comptage vélo — Données compteurs.
- **Licence identifiée :** Open Database License (ODbL 1.0).
- **Traitements et analyses :** Alain ISHEMA.

[Consulter la source des données](https://opendata.paris.fr/explore/dataset/comptage-velo-donnees-compteurs/)

[Consulter la licence ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)

Les données ont fait l'objet de traitements, de filtrages, d'agrégations et de contrôles qualité.

La correspondance exacte entre la fiche source et le fichier initialement téléchargé reste à confirmer. Les obligations de la licence applicable doivent être respectées pour la redistribution des bases dérivées.

La licence des données ne s'étend pas automatiquement au code Python original du projet.

## 11. Limites de l'analyse

- Les passages comptabilisés ne représentent pas des cyclistes uniques.
- Six dates sont absentes du périmètre de référence.
- Deux journées supplémentaires sont exclues par le seuil de couverture.
- La durée de l'historique ne permet pas de démontrer une saisonnalité annuelle récurrente.
- La granularité quotidienne ne permet pas d'identifier les heures de pointe.
- Les résultats exploratoires peuvent correspondre à des périmètres différents du périmètre final.

## 12. Roadmap

- [x] Exploration et nettoyage des données.
- [x] Diagnostic de granularité.
- [x] Analyse de sensibilité.
- [x] Analyse statistique et temporelle.
- [x] Analyse des profils journaliers.
- [x] Visualisations et contrôles qualité.
- [x] Documentation et publication des résultats.
- [ ] Finalisation de la reproductibilité.
- [ ] Analyse approfondie par compteur.
- [ ] Analyse géographique et cartographie.
- [ ] Prévision de la fréquentation.
- [ ] Tableau de bord interactif Power BI.
- [ ] Synthèse décisionnelle et recommandations métier.

## 13. Auteur

**Alain ISHEMA**

Data Analytics | Business Intelligence | Intelligence Artificielle

[LinkedIn](https://www.linkedin.com/in/alain-ishema/) · [GitHub](https://github.com/alainishema)

---

*Transformer les données en informations fiables et exploitables pour accompagner la prise de décision.*
