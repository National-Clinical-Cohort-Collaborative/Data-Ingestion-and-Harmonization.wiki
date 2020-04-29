
Dataset will be submitted in four different flavors: PCori, i2b2ACT, TrinetX, OMOP
Dataset should be named: <datasitenamemmddyy>.zip 
The zip file contains n number of  *.csv files, one *.csv file per CDM domain table.  
All dataset should include DataSiteNameManifestmmddyy.csv and datacount.csv

DataSiteNameManifestmmddyy.csv – this data contains one row with the following information. 
Below is the dataSet manifest table structure: 
* •	Contact person at site (email) – person who is responsible for handling all dataset issues 
* •	Timestamp of data pull
* •	Data latency at site
* •	Phenotype version used
* •	Using local covid phenotype (Y/N)
* •	Link to or description of local phenotype ruleset, if yes to above
* •	Site name – name of the site
* •	Site holder – name of the organization responsible for the data
* •	Site url – web address of the organization
* •	CDM name – CDM used,  i.e. PCORi, i2b2Act, TriNetX, OMOP
* •	Data source description – a description of the source data origin, e.g. “EHR” or claims, etc. 
* •	CDM DDL reference url – link to CDM DDL reference URL
* •	Data submission date – date of data submission
* •	Datacount.csv – should contain total data counts
* •	Vocabulary ontology version – version number of the standard vocab/ ontology
* •	Vocabulary ontology url – where to download the ontology
* •	Internal code – leave it blank, used by N3C 
