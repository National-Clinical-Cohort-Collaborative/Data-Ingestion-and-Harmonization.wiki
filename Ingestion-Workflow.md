Adeptia Workflow Steps: 
* Spin through SFTP Sites specific Directory to recognize new data
* Unzip dataPackets
* Queue up - Setup dataSet processing queue in order not to over write each other CDM Native data at the staging area
* Load manifest.csv & datacount.csv located at the root directory 
* Load dataSets in the datafiles sub-folder.
* Load data to the CDM Native tables - Note, data load will fail if the data does not conform to the CDM table structure or data types.
* Do Comparison - DataCount.Rowcount if counts mis-match generate status in the manifest table and update datacount table with diff counts.
* Native CDM Data Validation  - save DQStatus in the CDMH_STAGING.manifest table. Save additional report file on the server. ( Need to deploy to known server for review.) 
* Populate global domain id table with N3C ids - using siteid,domain, domain_sourceid, n3cid (siteid prepend sourceid), create date to prevent data colliding from multiple-sites.
* Map native CDM to OMOP5.3.1 target tables, fields and valuesSets using static and dynamicmapping view/lookup tables
* Locate and Fix/remap failed mappings 
1. **a. correct Mappings / try to re-map for those fields with 0 concept ids and nulls for COVID related fields. 
1. **b. address 0 concept_id when possible.
1. **c. have as many valid values as we can inform (e.g. correct LOINC codes from lab text names); 
1. **d. contains no overtly obsolete or invalid data. e. provide feedback loop with step 10
* OMOP Approved Data Quality Checks - generate DQOMOP_report - deploy json report file to a known server.
* Contribute current instance of dataSet to the N3C data store
* Create a backup of the current DataSet ( cycle three backup: N3C_instance_xxx1, N3_instance_xxx2, N3C_instance_xx3) 