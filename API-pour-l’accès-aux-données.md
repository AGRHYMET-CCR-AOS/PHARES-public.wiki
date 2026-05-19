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

### The following files are available in the folders for a specific forecast issue date (no. 2)
* One NetCDF file containing data for the forecast time period (1 to 10 day forward starting from the forecast issue date). The name of the file follows the following convention: `forecast_YYYY-MM-DDRX.nc`, where YYYY is year, MM is month, DD is day, and RX is the revision number of the file. For example `forecast_2026-05-10R1.nc` means the file contains data for the forecast issued on 2026-05-10 and for the forecast period. R1 means that it is the first version of the file (i.e. it has not been changed after being produced once). 
* One NetCDF file containing data for dates immediately before the forecast issue date, i.e. the analysis period used to initialize the model. The name of the file follows the following convention: `analysis_YYYY-MM-DDRX.nc`, where YYYY is year, MM is month, DD is day, and RX is the revision number of the file. For example `analysis_2026-05-10R2.nc` means the file contains data for the forecast issued on 2026-05-10 for the analysis period. R2 means that it is the second version of the file (i.e. it has been changed once after being produced initially).

The NetCDF files have dimensions time and id, where id corresponds to the subbasin id in `subbasins_pourpoint_coordinates.shp` and stations-cout.gpkg. the NetCDF files contain a number of variables. The most important are the following:
* `cout`: HYPE variable for simulated streamflow (discharge, m3/s), at the outlet of each subbasin. 
* `cout_AL_QC`: Streamflow categorized into alert levels (AL) based on flood hazard thresholds. Valid at the outlet of each subbasin. Note "alert level" and "severity level" are used interchangeably. QC means that for some subbasins (mainly dry areas), the threshold method (return periods estimated by GEV) is not able to define thresholds accurately ("Disqualified alert levels"). 
* `cout_AL`: Streamflow categorized into alert levels (AL) based on flood hazard thresholds. Unlike cout_AL_QC, this variable is not filtered for cases where the threshold method is inaccurate. 
* `cout_AL_thresholds_1`, `cout_AL_thresholds_2` and `cout_AL_thresholds_3`: threshold values used to categorize streamflow when creating `cout_AL_QC` and `cout_AL`
* `cprc`: HYPE variable for precipitation (mm/day) in each subbasin.
* `upcprc`: HYPE variable for upstream precipitation, i.e. the area-weighted averaage precipitation in the entire upstream area of the catchment above the selected subbasin (mm/day).
* `cros`: HYPE variable for surface runoff (mm/day) in each subbasin.
* `evap`: HYPE variable for actual evaporation (mm/day) in each subbasin.
* `corl`: HYPE variable for water level of the river at the outlet of the subbasin (m above global reference, usually sea level)  Available only in selected subbasins where a rating curve is present.
* `crrl`: HYPE variable for water level of the river at the outlet of the subbasin. Here the unit is in the local reference system, usually cm above local reference, typically the zero-level of a local gauge. `crrl` is available only in selected subbasins where a rating curve is present.

### The following files are available in the folder `latest` (no. 3)
* NetCDF files for the latest forecast issue date. A copy of the forecast*.nc and analysis*.nc files for the latest date

# Notes regarding specific API endpoints
## Visualisation > Generate map
* Once you have selected a variable (see list above) you should use an appropriate color map (cmap) that fits with this variable. For continous variables, use continuous color maps; and for categorical variables use categorical colour maps. 
* For the variable `cout_AL_QC` and `cout_AL`, we recommend to use the custom color map that shows the categories in the same way as on the visualisation portal. I.e. use `cout_AL_QC-polygon.xml` as cmap.
