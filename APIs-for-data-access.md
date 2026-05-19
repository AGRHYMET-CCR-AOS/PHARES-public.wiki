# PHARES APIs

The following Application Programming Interfaces (APIs) are available to access forecasts data from different [forecasting chains](Models,-data-and-forecasting-chains) in PHARES.

| Name | Access | Geographic domain | Status | Link |
| ------ | ------ | ------ | ------ | ------ |
| Demo | Open | West Africa and Sahel | Selected dates | https://api-demo-89447740177.europe-west4.run.app/api/ |
| WAS | Restricted | West Africa and Sahel | Operational data | https://api-was.phares-agrhymet.cilss.int/ |
| BFA | Restricted | Burkina Faso | Operational data | https://api-bf-89447740177.europe-west4.run.app/api/ |

# Access
- Make sure to have an account linked to Google. See [how to link email to Google](How-to-link-e‐mail-to-Google).
- [Contact us](Contact) to ask for access

# Data structure, folders and files
Each API contains data for one or more storage zones, i.e. [forecasting chains](Models,-data-and-forecasting-chains) and in some cases an additional zone for storing bulletin templates. In each forecasting chain the data is structured into folders and then individual files. The structure of these depend on forecasting system, which is presented in sub-sections below.

## FANFAR system
There are two types of folders:
1. One folder with static data for the selected forecast chain. This folder is named __static_. 
2. Folders with forecast for a specific forecast issue date. These are named by the date, i.e. YYYYMMDD, e.g. _20250815_

The following data is available in the static folder (no. 1)
* _subbasins_pourpoint_coordinates.shp_: Shapefile with polygons of subbasins (catchments) in the hydrological model HYPE.
* _stations-cout.gpkg_: GeoPackage file with points showing the locations of hydrometric stations in the hydrological model HYPE.
* _thresholds-al-cout.txt_: Textfile containing the flood hazard severity thresholds ("al") for discharge ("cout") from the HYPE model, for each subbasin. 
