# Overview
Welcome to the N3C Data Ingestion Wiki!
This is a general overview of how N3C data is ingested in the pipeline. 

### 1. Data Partner Registration
> When a N3C data partner submits data to the N3C sFTP folder, a single row is added to the data partner registration dataset that contains basic information about the data partner, which contains data partner id that is used to set up the site's data pipeline. The unique number between 0 and 1023 is used as the data partner id, as the process of generating N3C primary keys reserves 10 bits for indicating a record's originating site. A dataset with a single row of data partner id, source CDM, sFTP folder name and the site's long and short name is generated and provided as an input to the template to set up the data ingestion pipeline. 

### 2. Setup sync to load the zip file
> A job is created to check for new dataset submission at every hour at the site's incoming folder through a Foundry's DataConnection app. sFTP folder is set up using the following sFTP folder convention: <site_abbriv_name>/incoming/.The following regex is used to ensure correct file is ingested: incoming/.*<site_name>_<cdm_name>.*.zip  