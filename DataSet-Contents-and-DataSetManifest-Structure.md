
### DataSet submitted will come in four different flavors: PCori, i2b2ACT, TrinetX, OMOP
Dataset should be a zip and the file name should contain sitename and date of submission, i.e. DataSite<submitdate-MMDDYY>.zip

The content of the zip file should include:  data files (*.csv | pipe delimited), Manifest.csv, data count query and data count, dataSetDDL.sql. 

Manifest.csv – this data contains one row with the following information. 
Below is the dataSet manifest table structure: 
* 	CONTACT_NAME	-Full name of N3C technical contact at your site  
* 	CONTACT_EMAIL	-Email address of N3C technical contact at your site  
* 	CDM_NAME	-Choose one: OMOP | PCORNET | ACT | TRINETX
* 	CDM_VERSION	-Numbered version of your chosen CDM
* 	N3C_PHENOTYPE_YN - Enter Y if you are using the N3C phenotype code to define your cohort; 
* 	N3C_PHENOTYPE_VERSION	-If using the N3C phenotype, which numbered version was used for this run?
* 	SITE_NAME       – name of the site
* 	RUN_DATE	- Date the current extract was run.
* 	UPDATE_DATE - Date for which the data in this extract is current (i.e., the maximum date present in your dataset)
* 	DATETIME_FORMAT - i.e timestamp format MM-DD-YYYY or MM/DD/YYYY
* 	COMMENT - i.e timestamp format MM-DD-YYYY or MM/DD/YYYY
* 	Internal code – leave it blank, used by N3C, code used to identify site
*       Resolved - An issue about this structure is found here: 
[#4](https://github.com/National-COVID-Cohort-Collaborative/Data-Ingestion-and-Harmonization/issues/4)



			
