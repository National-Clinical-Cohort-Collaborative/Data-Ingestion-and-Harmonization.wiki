
### DataSet submitted will come in four different flavors: PCori, i2b2ACT, TrinetX, OMOP
Dataset should be a zip and the file name should contain sitename and date of submission, i.e. DataSitemmddyy.csv

The content of the zip file should include:  data files (*.csv), dataSetManifest.csv, data integrity query, and data integrity report. 

dataSetManifest.csv – this data contains one row with the following information. 
Below is the dataSet manifest table structure: 
* 	CONTACT_NAME	Full name of N3C technical contact at your site  
*       CONTACT_EMAIL	Email address of N3C technical contact at your site
* 	CDM_NAME	Choose one: OMOP | PCORNET | ACT | TRINETX
* 	CDM_VERSION	Numbered version of your chosen CDM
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

Field name	Definition	Sample value	Static or changing
SITE_ABBREV	Unique abbreviation for your site; will be provided by N3C	“UNC”	Static
CONTACT_NAME	Full name of N3C technical contact at your site 	“Jane Doe”	Static
CONTACT_EMAIL	Email address of N3C technical contact at your site	“jane_doe@unc.edu”
Static
CDM_NAME	Choose one: OMOP | PCORNET | ACT | TRINETX	“PCORNET”	Static
CDM_VERSION	Numbered version of your chosen CDM	“5.1”	Static
N3C_PHENOTYPE_YN	Enter Y if you are using the N3C phenotype code to define your cohort; enter N if you are using a local definition	“Y”	Static
N3C_PHENOTYPE_VERSION	If using the N3C phenotype, which numbered version was used for this run? (Enter “NA” if not using the N3C phenotype)	“1.6”	Generally static but may need occasional updating
RUN_DATE	Date the current extract was run.	“2020-05-05”	Changing (use SYSDATE)
UPDATE_DATE	Date for which the data in this extract is current (i.e., the maximum date present in your dataset) 	“2020-05-04”	Changing (use SYSDATE - # days latency at your site)
NEXT_SUBMISSION_DATE	Date on which you will submit your next extract	“2020-05-07”	Changing (use SYSDATE + # days between submissions)

			
