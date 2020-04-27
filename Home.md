Welcome to the Data-Ingestion-and-Harmonization wiki!

Data Ingestion and Harmonization Process Overview

1.	Receive data and reply a “data-received" handshake notification confirming data has been received. Dataset details are noted on the manifest.csv 
2.	Reconstitute the CDM data into native database structure.
3.	Run CDM specific data quality checks – conduct baseline data integrity checks, at minimum check the data counts. Notify "data-ready-for-ingestion" status.
4.	Check the currency of the value sets and map them into OMOP vocabulary, build value sets crosswalk tables for ETL process
5.	Run ETL using the value set crosswalk table into OMOP database structure.
6.	Run OMOP Data Characterization (DC) query to validate the data for final “data-accepted-for-research” status.
7.	Contribute the dataset into N3C FedHub data repository.
8.	Provide OMOP DC dashboard metrics on N3C FedHub data repository.
