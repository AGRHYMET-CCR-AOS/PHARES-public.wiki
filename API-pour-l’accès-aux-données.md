# Des API de PHARES
Les interfaces de programmation applicative (API) suivantes sont disponibles pour accéder aux données de prévision provenant des différentes [chaînes de prévision](Mod%C3%A8les,-donn%C3%A9es-et-cha%C3%AEnes-de-pr%C3%A9vision) dans PHARES.

| Nom | Accès | Domaine géographique| État | Lien|
| ------ | ------ | ------ | ------ | ------ |
| Demo | Ouvert | Afrique de l’Ouest et Sahel | Dates sélectionnées | https://api-demo-89447740177.europe-west4.run.app/api/ |
| WAS | Restreint | Afrique de l’Ouest et Sahel | Données opérationnelles | https://api-was.phares-agrhymet.cilss.int/ |
| BFA | Restreint | Burkina Faso | Données opérationnelles | https://api-bf-89447740177.europe-west4.run.app/api/ |

# Access
- Assurez-vous d’avoir un compte lié à Google. Voir [comment lier une adresse e-mail à Google](How-to-link-e‐mail-to-Google).
- [Contactez-nous](Contact) pour demander un accès

# Structure des données, dossiers et fichiers
Chaque API contient des données pour une ou plusieurs zones de stockage ("storage zone"), c’est-à-dire une zone pour chaque chaîne de prévision dans le domaine géographique, ainsi qu’une zone de stockage supplémentaire pour les canevas de bulletins. Dans chaque chaîne de prévision, les données sont organisées en dossiers puis en fichiers individuels. Ces données, dossiers et fichiers dépendent du système de prévision auquel appartient la [chaîne de prévision](Mod%C3%A8les,-donn%C3%A9es-et-cha%C3%AEnes-de-pr%C3%A9vision), lequel est présenté séparément ci-dessous.

## Système FANFAR
Pour les chaînes de prévision liées à FANFAR, les données sont structurées dans les types de dossiers suivants :
1. Un dossier contenant les données statiques pour la chaîne de prévision sélectionnée. Ce dossier est nommé `_static`.
2. Un dossier pour chaque jour où une prévision a été produite (la date d’émission de la prévision). Ces dossiers sont nommés selon la date, c’est-à-dire AAAAMMJJ, par exemple `20260510`.
3. Un dossier contenant les dernières prévisions disponibles, nommé `latest`.

### Les fichiers suivants sont disponibles dans le dossier contenant les données statiques (n° 1)
* `subbasins_pourpoint_coordinates.shp` : fichier Shapefile contenant les polygones des sous-bassins versants (catchments) du modèle hydrologique HYPE.
* `stations-cout.gpkg` : fichier GeoPackage contenant des points représentant l’emplacement des stations hydrométriques dans le modèle hydrologique HYPE.
* `thresholds-al-cout.txt` : fichier texte contenant les seuils des niveaux d’alerte (« al ») de l’aléa d’inondation pour le débit (« cout ») issus du modèle HYPE, pour chaque sous-bassin. À noter que les termes « niveau d’alerte » et « niveau de sévérité » sont utilisés de manière interchangeable.

### Les fichiers suivants sont disponibles dans les dossiers correspondant à une date spécifique d’émission des prévisions (n° 2)
* Un fichier NetCDF contenant les données pour la période de prévision (de 1 à 10 jours à partir de la date d’émission de la prévision). Le nom du fichier suit la convention suivante : `forecast_YYYY-MM-DDRX.nc`, où YYYY correspond à l’année, MM au mois, DD au jour et RX au numéro de révision du fichier. Par exemple, `forecast_2026-05-10R1.nc` signifie que le fichier contient les données de la prévision émise le 2026-05-10 pour la période de prévision. R1 signifie qu’il s’agit de la première version du fichier (c’est-à-dire qu’il n’a pas été modifié après sa production initiale).
* Un fichier NetCDF contenant les données des dates immédiatement antérieures à la date d’émission de la prévision, c’est-à-dire la période d’analyse utilisée pour initialiser le modèle. Le nom du fichier suit la convention suivante : `analysis_YYYY-MM-DDRX.nc`, où YYYY correspond à l’année, MM au mois, DD au jour et RX au numéro de révision du fichier. Par exemple, `analysis_2026-05-10R2.nc` signifie que le fichier contient les données de la prévision émise le 2026-05-10 pour la période d’analyse. R2 signifie qu’il s’agit de la deuxième version du fichier (c’est-à-dire qu’il a été modifié une fois après sa production initiale).

Les fichiers NetCDF possèdent les dimensions `time` et `id`, où `id` correspond à l’id du sous-bassin dans `subbasins_pourpoint_coordinates.shp` et `stations-cout.gpkg`. Les fichiers NetCDF contiennent plusieurs variables. Les plus importantes sont les suivantes :
* `cout` : variable HYPE correspondant au débit simulé des cours d’eau (débit, m³/s) à l’exutoire de chaque sous-bassin.
* `cout_AL_QC` : débit classé en niveaux d’alerte (AL) sur la base des seuils d’aléa d’inondation. Valide à l’exutoire de chaque sous-bassin. À noter que les termes « niveau d’alerte » et « niveau de sévérité » sont utilisés de manière interchangeable. QC signifie que, pour certains sous-bassins (principalement dans les zones arides), la méthode de définition des seuils (périodes de retour estimées par GEV) ne permet pas de définir les seuils avec précision (« Disqualified alert levels »).
* `cout_AL` : débit classé en niveaux d’alerte (AL) sur la base des seuils d’aléa d’inondation. Contrairement à `cout_AL_QC`, cette variable n’est pas filtrée pour les cas où la méthode de seuil est imprécise.
* `cout_AL_thresholds_1`, `cout_AL_thresholds_2` et `cout_AL_thresholds_3` : valeurs seuils utilisées pour classer le débit lors de la création de `cout_AL_QC` et `cout_AL`.
* `cprc` : variable HYPE correspondant aux précipitations (mm/jour) dans chaque sous-bassin.
* `upcprc` : variable HYPE correspondant aux précipitations en amont, c’est-à-dire la moyenne des précipitations sur l’ensemble de la zone amont du sous-bassin sélectionné (mm/jour).
* `cros` : variable HYPE correspondant au ruissellement de surface (mm/jour) dans chaque sous-bassin.
* `evap` : variable HYPE correspondant à l’évaporation (mm/jour) dans chaque sous-bassin.
* `corl` : variable HYPE correspondant au niveau d’eau du cours d’eau à l’exutoire du sous-bassin (mètres au-dessus de la référence globale, généralement le niveau de la mer). Disponible uniquement dans certains sous-bassins où une courbe de tarage est présente.
* `crrl` : variable HYPE correspondant au niveau d’eau du cours d’eau à l’exutoire du sous-bassin. Ici, l’unité correspond au système de référence local, généralement en cm au-dessus de la référence locale, typiquement le zéro d’une station hydrométrique locale. `crrl` est disponible uniquement dans certains sous-bassins où une courbe de tarage est présente.

### Les fichiers suivants sont disponibles dans le dossier `latest` (n° 3)
* Fichiers NetCDF correspondant à la dernière date d’émission des prévisions. Il s’agit d’une copie des fichiers `forecast*.nc` et `analysis*.nc` pour la date la plus récente.

# Notes concernant certains «API Endpoints» spécifiques
## Visualisation > Generate map
* Une fois qu’une variable a été sélectionnée (voir la liste ci-dessus), il convient d’utiliser une palette de couleurs appropriée (`cmap`) adaptée à cette variable. Pour les variables continues, utilisez des palettes de couleurs continues ; pour les variables catégorielles, utilisez des palettes de couleurs catégorielles.
* Pour le variables `cout_AL_QC`, nous recommandons d’utiliser la palette de couleurs personnalisée qui affiche les catégories de la même manière que sur le portail de visualisation, c’est-à-dire utiliser `cout_AL_QC-polygon.xml` comme `cmap`.

# Exercises
* [Data Extraction and Processing with FastAPI](Exercise-02-Data-Extraction-and-Processing-with-FastAPI)
