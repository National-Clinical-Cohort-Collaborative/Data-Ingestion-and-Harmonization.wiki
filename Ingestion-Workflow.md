Adeptia Workflow Steps: 
* Spin through SFTP Sites specific Directory to recognize new data
* Unzip dataPackets
* Queue up - Setup dataSet processing queue in order not to over write each other CDM Native data at the staging area
* Load manifest.csv & datacount.csv located at the root directory 
* Load dataSets in the datafiles sub-folder.
* Load data to the CDM Native tables - Note, data load will fail if the data does not conform to the CDM table structure or data types.
* Do Comparison - DataCount.Rowcount if counts mis-match generate DIH_datacount_report in the CDMH_STAGING_DataStatusInstance table.
* Native CDM Data Validation  - save DQStatus in the CDMH_STAGING_DataStatusInstance table.-DQCDM_report
* Populate global domain id table with N3C ids - using siteid,domain, domain_sourceid, n3cid (siteid prepend sourceid),datecreated to prevent data colliding from multiple-sites.
* Map to OMOP5.3.1 target tables and fields using static and dynamicmapping view/lookup tables
* Locate and Fix/remap failed mappings 
1. **a. correct Mappings / try to re-map for those fields with 0 concept ids and nulls 
1. **b. make the data conform to OMOP standard vocabulary as much as possible 
1. **c. have as many valid values as we can inform (e.g. correct LOINC codes from lab text names); 
1. **d. contains no overtly obsolete or invalid data. e. provide feedback loop with step 10
* OMOP Approved Data Quality Checks - generate DQOMOP_report - provide feeback loop to step 9
* Contribute current instance of dataSet to the N3C data store
* Create a backup of the current DataSet