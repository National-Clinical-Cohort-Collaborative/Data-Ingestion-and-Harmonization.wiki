
### DataSet submitted will come in four different flavors: PCori, i2b2ACT, TrinetX, OMOP
Dataset should be a zip and the file name should contain sitename and date of submission, i.e. DataSitemmddyy.csv

The content of the zip file should include:  data files (*.csv), dataSetManifest.csv, data integrity query, and data integrity report. 

dataSetManifest.csv – this data contains one row with the following information. 
Below is the dataSet manifest table structure: 
* 	Contact person at site (email) – person who is responsible for handling all dataset issues 
* 	Timestamp of data processed (R)
* 	Data submission date – date of data submission (R)
* 	Data latency at site
* 	Phenotype version used (R)
* 	Using local covid phenotype (Y/N)
* 	Link to or description of local phenotype ruleset, if yes to above
* 	Site name – name of the site
* 	Site holder – name of the organization responsible for the data
* 	Site url – web address of the organization
* 	CDM name – CDM used,  i.e. PCORi, i2b2Act, TriNetX, OMOP - (R)
*       CDM version - CDM version number
* 	Data source description – a description of the source data origin, e.g. “EHR” or claims, etc. 
* 	CDM DDL reference url – link to CDM DDL reference URL
* 	Vocabulary ontology version – version number of the standard vocab/ ontology
* 	Vocabulary ontology url – where to download the ontology
* 	Internal code – leave it blank, used by N3C 
*       An issue about this structure is found here: 
[#4](https://github.com/National-COVID-Cohort-Collaborative/Data-Ingestion-and-Harmonization/issues/4)