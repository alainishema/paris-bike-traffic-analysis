# Résultats intermédiaires et analyses exploratoires

Ce dossier accompagne le [notebook principal](../projet_velo_paris.ipynb). Il conserve les résultats des étapes exploratoires et des comparaisons de couverture. Les fichiers CSV sont reproduits sans modification.

## Périmètres à distinguer

| Périmètre | Journées | Passages |
| --- | ---: | ---: |
| Calendrier étudié (20/10/2025–16/11/2026) | 393 | — |
| Journées avec mesures, avant filtrage à 95 % | 387 | 83 145 779 |
| Périmètre final, couverture ≥ 95 % | 385 | 82 780 057 |
| Scénario de couverture complète (100 %) | 147 | — |

Les passages ne représentent pas des cyclistes uniques. Les six journées sans mesure ne sont pas assimilées à des journées sans circulation. Le périmètre final exclut deux journées supplémentaires, soit 365 722 passages enregistrés. Pour les conclusions principales, consulter les [profils journaliers](../exports/profils_journaliers/documentation/README.md).

## Inventaire

| Fichier | Contenu et interprétation |
| --- | --- |
| [kpi_frequentation.csv](kpi_frequentation.csv) | KPI exploratoires : 387 journées avec mesures, 107 compteurs et 75 sites. |
| [frequentation_mensuelle.csv](frequentation_mensuelle.csv) | Agrégats mensuels avant filtrage final : 387 journées. Tenir compte des mois incomplets. |
| [frequentation_mensuelle_robuste.csv](frequentation_mensuelle_robuste.csv) | Comparaison sur les 147 journées à couverture complète, distincte du seuil final de 95 %. |
| [comparaison_mensuelle.csv](comparaison_mensuelle.csv) | Comparaison mensuelle des deux périmètres précédents. Les 18 valeurs manquantes correspondent à des statistiques non calculables en l’absence de journées à couverture complète ; elles ne sont pas des zéros. |
| [analyse_valeurs_atypiques.csv](analyse_valeurs_atypiques.csv) | Diagnostic exploratoire par compteur. Une valeur atypique ne constitue pas à elle seule une erreur de mesure. |
| [indicateurs_dispersion.csv](indicateurs_dispersion.csv) | Indicateurs de dispersion exploratoires des observations. |
| [statistiques_descriptives.csv](statistiques_descriptives.csv) | Statistiques descriptives exploratoires sur 41 023 observations, distinctes des agrégats journaliers. |

## Source et réutilisation

Source : Paris Open Data – Ville de Paris. Voir la section source et licence du [README principal](../README.md) pour l’attribution et les conditions de réutilisation des données dérivées. La fiche exacte du jeu de données doit correspondre à la source effectivement téléchargée.

## État du projet

Le dashboard historique et son aperçu ne sont pas inclus : ils reposent sur un périmètre différent. Ils seront réexaminés lors de la prochaine phase du projet. Les résultats exploratoires ne doivent pas être présentés comme les résultats finaux.
