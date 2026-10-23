Le tableau ci-dessous présente les configurations des différentes chaînes de prévision exécutées sur PHARES. Une chaîne de prévision (ou pipeline) se compose d’un modèle hydrologique forcé par des données météorologiques pour la période historique d’initialisation (appelée « analysis » ci-dessous), de données météorologiques pour la période de prévision et, dans certains cas, d’une assimilation utilisant des stations hydrométriques locales.

| ID | Nom | Système | Modèle hydrologique | Données d’analyse météorologique | Données de prévisions météorologiques | Assimilation de données | Chaîne de prévision et zone API |
| - | - | - | - | - | - | - | - |
| 1 | West Africa HYPE 1.2 | [FANFAR](FANFAR-system) | [West Africa HYPE v1.2](https://fanfar.eu/wp-content/uploads/sites/4/2020/05/FANFAR-D3.2-Hydrological-Models.pdf) | [HydroGFD v3.2](https://doi.org/10.5194/essd-13-1531-2021) | [ECMWF IFS deterministic](https://www.ecmwf.int/en/forecasts/datasets/open-data) |  Non | wa-hype1.2_hydrogfd3.2_ecoper_noINSITU | 
| 2 | Niger-HYPE 2.30 | [FANFAR](FANFAR-system) | [Niger-HYPE v2.30](https://doi.org/10.1002/hyp.11376) | [HydroGFD v3.2](https://doi.org/10.5194/essd-13-1531-2021) | [ECMWF IFS](https://www.ecmwf.int/en/forecasts/datasets/open-data) |  Non | niger-hype2.30_hydrogfd3.2_ecoper_noINSITU | 
| 3 | Burkina Faso HYPE 1.1 CHIRPS-GEFS | [FANFAR](FANFAR-system) | Burkina Faso HYPE v1.1 | CHIRPS v2.0 pour les précipitations et HydroGFD3.2 pour la température | CHIRPS-GEFS v2.0 pour precipitation et [ECMWF IFS deterministic](https://www.ecmwf.int/en/forecasts/datasets/open-data) pour température | Non | bf-hype1.1_chirps2.0_gefs_noINSITU | 
| 4 | Burkina Faso HYPE 1.1 WRF-ANAM | [FANFAR](FANFAR-system) | Burkina Faso HYPE v1.1 | CHIRPS v2.0 pour les précipitations et HydroGFD3.2 pour la température | WRF-ANAM | Non | bf-hype1.1_chirps2.0_wrf_noINSITU | 
| 5 | West Africa HYPE 1.2 + local hydro | [FANFAR](FANFAR-system) | [West Africa HYPE v1.2](https://fanfar.eu/wp-content/uploads/sites/4/2020/05/FANFAR-D3.2-Hydrological-Models.pdf) | [HydroGFD v3.2](https://doi.org/10.5194/essd-13-1531-2021) | [ECMWF IFS deterministic](https://www.ecmwf.int/en/forecasts/datasets/open-data) |  Données récentes des stations hydrométriques locales grâce à une mise à jour auto-régressive | wa-hype1.2_hydrogfd3.2_ecoper_INSITU | 
| 6 | Niger-HYPE 2.30 + local hydro | [FANFAR](FANFAR-system) | [Niger-HYPE v2.30](https://doi.org/10.1002/hyp.11376) | [HydroGFD v3.2](https://doi.org/10.5194/essd-13-1531-2021) | [ECMWF IFS](https://www.ecmwf.int/en/forecasts/datasets/open-data) |  Données récentes des stations hydrométriques locales grâce à une mise à jour auto-régressive | niger-hype2.30_hydrogfd3.2_ecoper_INSITU | 


**Explication des colonnes**

* **ID** : identifiant numérique de la chaîne de prévision. Fait partie du nom affiché dans la plateforme de visualisation.
* **Nom** : nom court de la chaîne de prévision, tel qu’affiché dans la plateforme de visualisation.
* **Système** : système de prévision auquel appartient la chaîne de prévision.
* **Modèle hydrologique** : modèle hydrologique utilisé dans les simulations.
* **Données d’analyse météorologique** : données de forçage météorologique utilisées pour initialiser le modèle hydrologique (c’est-à-dire pour les dates passées jusqu’à aujourd’hui).
* **Données de prévisions météorologiques** : données de forçage météorologique utilisées pour prévoir une période future.
* **Assimilation de données** : indique si une assimilation de données est incluse dans la chaîne ou non, et le cas échéant, par quelle méthode.
* **Chaîne de prévision et zone API** : nom technique de la chaîne de prévision, également utilisé comme nom de zone dans les API.