
# Data Ingestion and Harmonization Process Overview

* 1. Receive data and reply a “data-received" handshake notification confirming data has been received. Dataset details are noted on the manifest.csv

* 1. Reconstitute the CDM data into native database structure.

* tbd: generate drug_era, dose_era, condition_era derived tables.
* 1. Run CDM specific data quality checks – conduct baseline data integrity checks, at minimum check the data counts. Notify "data-ready-for-ingestion" status.

* 1. Check the currency of the value sets and map them into OMOP vocabulary, build value sets crosswalk tables for ETL process

* 1. Run ETL using the value set crosswalk table into OMOP database structure.
* 1. Apply COVID-19 specific code translation/ harmonization. 

* 1. Run OMOP Data Characterization (DC) query to validate the data for final “data-accepted-for-research” status.

* 1. Contribute the dataset into N3C FedHub data repository.

* 1. Provide OMOP DC dashboard metrics on N3C FedHub data repository.