# 1. Objective
The objective of this exercise is to help participants understand how to use the [PHARES API services](APIs-for-data-access) to access, download and process forecast data for operational use.
By the end of the exercise, participants should be able to:
   - explore available API endpoints; 
   - identify available storage zones; 
   - browse forecast data directories; 
   - download selected files or folders; 
   - retrieve the latest forecast data; 
   - generate a map from selected forecast data; 
   - understand how API outputs can support bulletin production.

# 2. Access to the API
Open the PHARES demo API page:
   - [Demo API docs](https://api-demo-89447740177.europe-west4.run.app/) 
   - [Demo API](https://api-demo-89447740177.europe-west4.run.app/api/docs)


# 3. Main API Functionalities
The PHARES API provides several operational functionalities:
   - Data access: List and download forecast data from storage zones
   - Visualization: Generate maps from selected forecast files
   - Bulletin: Generate draft hydrological bulletins from selected data

# 4. Practical Tasks

   - [Task 1 – Explore Available Storage Zones](#task-1--explore-available-storage-zones)
   - [Task 2 – Browse the Content of a Storage Zone](#task-2--browse-the-content-of-a-storage-zone)
   - [Task 3 – Download a Specific File or Folder](#task-3--download-a-specific-file-or-folder)
   - [Task 4 – Retrieve the Latest Forecast Data](#task-4--retrieve-the-latest-forecast-data)
   - [Task 5 – Generate a Map from Forecast Data](#task-5--generate-a-map-from-forecast-data)
   - [Task 6 – Understand Bulletin Generation](#task-6--understand-bulletin-generation)

## Task 1 – Explore Available Storage Zones

Use the endpoint:
GET /api/storage/list 

**Expected action**:
   - open the endpoint in the browser or Swagger; 
   - list the available storage zones ; 
   - identify the storage zone corresponding to the forecast data. 

**Questions** :
   - Which storage zones are available? 
   - What type of forecast chain does each zone represent?


## Task 2 – Browse the Content of a Storage Zone
Use the endpoint: `GET /api/storage/list/{zone_name}`
<img width="945" height="334" alt="image" src="https://github.com/user-attachments/assets/0540e23a-4cfb-49e1-843e-ebe14e8a50a5" />

**Expected action** :
   - select one storage zone; 
   - browse its files and folders; 
   - identify available forecast outputs.
 
**Questions**:
   - What folders or files are available? 
   - Can you identify NetCDF files or other forecast products?


## Task 3 – Download a Specific File or Folder
Use the endpoint: `GET /api/storage/download/{zone_name}/{file_path}`
<img width="945" height="349" alt="image" src="https://github.com/user-attachments/assets/bf0fde6a-ac7d-4c6f-895f-ef25176048ad" />

**Expected action**:
   - select one storage zone
   - select a file path; 
   - download it locally; 
   - verify the downloaded content. 

**Questions**:
   - What type of file did you download? 
   - Is the file directly usable for analysis or does it require processing?

## Task 4 – Retrieve the Latest Forecast Data

Use one of the following endpoints:
   - `GET /api/storage/latest/list/{zone_name}` 
   - `GET /api/storage/latest/download/{zone_name}`
<img width="945" height="297" alt="image" src="https://github.com/user-attachments/assets/f9e61f21-dae4-4680-9b3d-de8b4fbb2ad3" />
<img width="945" height="262" alt="image" src="https://github.com/user-attachments/assets/455676c9-6b3e-4803-9d17-576bad019336" />


**Expected action**:
   - identify the latest available forecast data; 
   - download the latest forecast package if needed. 
**Questions**:
   - What is the latest forecast date available? 
   - How could this endpoint support an automated operational workflow?

## Task 5 – Generate a Map from Forecast Data
Use the endpoint: `GET /api/visualize/map/{zone_name}/visualize`

<img width="945" height="483" alt="image" src="https://github.com/user-attachments/assets/7a0b2c73-fac0-489e-bf98-ff0a8ae05175" />

**Expected action**:
   - select a forecast file; 
   - choose the variable to visualize; 
   - optionally filter by country using the ISO 3166 alpha-3 country code; 
   - generate a map.
**Important parameters include**:
   - zone_name : Name of the storage zone
   - file_path : Relative path to the forecast file
   - variable : NetCDF variable to plot
   - country : Country filter using ISO 3166 alpha-3 code
   - bbox : Spatial filter: min_lon,min_lat,max_lon,max_lat
   - method : Aggregation method for multiple time steps, for example last or max
   - dpi : Image resolution

**Questions**:
   - Which variable did you visualize? 
   - Which country or area did you select? 
   - Does the generated map help identify flood-risk areas?

## Task 6 – Understand Bulletin Generation
Use the endpoint: GET /api/bulletin/generate/{zone_name}/bulletin
<img width="945" height="514" alt="image" src="https://github.com/user-attachments/assets/444b52a4-ebb1-4498-a82c-0c5b820adbe8" />

**Expected action**:
   - review the required and optional parameters; 
   - understand how the API can generate a draft Word bulletin; 
   - identify which parameters are needed for operational bulletin production. 

**Questions**:
   - Which inputs are required to generate a bulletin? 
   - How can this functionality support national hydrological services?
   - What types of forecast products or maps could be integrated into the generated bulletin?



