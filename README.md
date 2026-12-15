# Paris Bike Traffic Analysis

**Analyse de données appliquée à la mobilité urbaine | Python · Pandas · Jupyter**

Projet de portfolio Data Analyst — version en cours de développement.

## Contexte et objectif

Analyser les comptages cyclistes à Paris pour comprendre les variations de fréquentation, évaluer la qualité des mesures et fournir des indicateurs utiles au pilotage de la mobilité urbaine.

## Principaux résultats

Périmètre des profils journaliers : du 20 octobre 2025 au 16 novembre 2026, avec un seuil minimal de couverture de 95 %.

| Indicateur | Résultat |
|---|---:|
| Passages comptabilisés | 82 780 057 |
| Journées retenues | 385 |
| Couverture moyenne | 99,09 % |
| Passages moyens par jour en semaine | 234 651 |
| Passages moyens par jour le week-end | 164 646 |
| Écart moyen week-end / semaine | −29,83 % |

Le mardi et le jeudi présentent les moyennes les plus élevées. Le dimanche présente la moyenne la plus faible et la variabilité relative la plus élevée. Ces résultats peuvent orienter le suivi des périodes de forte fréquentation, sans établir de causalité.

## Méthodologie

- Audit, nettoyage et transformation des données avec Pandas et NumPy.
- Diagnostic de granularité et contrôle de la couverture des mesures.
- Analyse temporelle, statistiques descriptives et analyse de sensibilité.
- Comparaison semaine/week-end, dispersion, Pareto et visualisations.
- Contrôles de cohérence, documentation et exportation des résultats.

## Visualisations

Après publication des exports, les graphiques seront accessibles dans `exports/profils_journaliers/visualisations/`.

## Organisation du projet

- `projet_velo_paris.ipynb` : notebook principal.
- `data/` : données quotidiennes et données traitées (publication conditionnée aux droits de redistribution).
- `exports/` : résultats analytiques, visualisations et documentation.
- `outputs/` : résultats complémentaires, à vérifier avant publication.
- `src/` : scripts historiques, intégration ultérieure.
- `requirements.txt` : dépendances Python.

## Source des données

Ville de Paris — [Comptage vélo, données des compteurs](https://opendata.paris.fr/explore/dataset/comptage-velo-donnees-compteurs/). La licence applicable au fichier utilisé et les conditions de redistribution restent à confirmer avant publication des données.

## Installation

Depuis la racine du dépôt, dans un environnement Python dédié :

```bash
python -m pip install -r requirements.txt
jupyter notebook projet_velo_paris.ipynb
```

Les données nécessaires doivent être placées dans les chemins attendus par le notebook. La réexécution intégrale sur un environnement neuf reste à valider ; la version publiée ne constitue pas encore une chaîne de traitement entièrement reproductible.

## Limites

Les passages ne représentent pas des personnes uniques. Six dates du calendrier sont absentes du périmètre de référence et deux journées supplémentaires sont exclues par le seuil de couverture. L'historique limité ne permet pas de démontrer une saisonnalité annuelle récurrente. Les données quotidiennes ne permettent pas de déterminer les heures de pointe.

## Prochaines étapes

- Finaliser la reproductibilité et la documentation des données.
- Approfondir les analyses par compteur et la cartographie.
- Revalider et intégrer les scripts historiques de prévision et le dashboard HTML, sur un périmètre documenté.
- Développer un tableau de bord Power BI et une synthèse décisionnelle.

## Auteur

Alain ISHEMA — [GitHub](https://github.com/alainishema) · [LinkedIn](https://www.linkedin.com/in/alain-ishema/)
