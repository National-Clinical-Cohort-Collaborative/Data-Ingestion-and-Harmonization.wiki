DataSet Release Date: 7 July 2020

DataSet Released to the Palantir foundry includes two OMOP data sources and three PCORnet sources.

Please note, the mapping information are built from the documentation provided from the Samvit. These documents are checked in [here.](https://github.com/National-COVID-Cohort-Collaborative/Data-Ingestion-and-Harmonization/tree/master/CDMDataMaps) 
Please refer to the following cross walk tables for the currently mapped valueSets concept ids that are used in transforming the PCORnet CDM data source terms to OMOP concept ids. 
The actual table definitions and the values set to the terms are found [here.](https://github.com/National-COVID-Cohort-Collaborative/Data-Ingestion-and-Harmonization/tree/master/ETLProcess/scripts)
Here are the PCORnet data source terms cross walk table listing:
* N3c_xwalk_mapping.sql 
* p2o_vital_term_xwalk.sql
* n3c_xwalk_mapping.sql
* p2o_admitting_source_xwalk.sql
* p2o_death_term_xwalk.sql
* p2o_demo_term_xwalk.sql
* p2o_discharge_status_xwalk.sql
* p2o_dispense_source_xwalk.sql
* p2o_facility_type_xwalk.sql
* p2o_medadmin_term_xwalk.sql
* p2o_term_xwalk.sql

Known Issues:
1. Please note the records in the Observation table have a concept in the Measurement domain (there are a couple other mismatched tables and domains as well). This is a known issue. We are working with the SMEs on this topic. 

2.	The “flavors of null” issue. This is a known issue. We may choose to change these values in the future for the current concept id values used for Unknown, No Information, Other. 

3. We have not yet applied the logic to correct the un-coded LOINC codes to correct OMOP concept ids, i.e. COVID-19 tests.
