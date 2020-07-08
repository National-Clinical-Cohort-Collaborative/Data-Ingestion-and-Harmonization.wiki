
The mapping information are built from the documentation provided from the Samvit. These documents are checked in [here.](https://github.com/National-COVID-Cohort-Collaborative/Data-Ingestion-and-Harmonization/tree/master/CDMDataMaps) 
Please refer to the following cross walk tables for the currently mapped valueSets concept ids that are used in transforming the PCORnet CDM data source terms to OMOP concept ids. 
The actual table definitions are found [here.](https://github.com/National-COVID-Cohort-Collaborative/Data-Ingestion-and-Harmonization/tree/master/ETLProcess/scripts)
Here are the cross walk table listing:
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


1. Please note the records in the Observation table have a concept in the Measurement domain (there are a couple other mismatched tables and domains as well). This is a known issue. We are working with the SMEs on this topic. 

2.	The “flavors of null” issue. 
1. a.	Inherently this is not a bad thing if you feel it makes more sense to keep the different null values. What I would suggest is two things:
i.	Choose the same concepts to represent the flavors of null so you always know what concepts will be in those fields. 
ii.	Change the thresholds in the dqd to reflect this choice of concepts so that these fails don’t flag again.
