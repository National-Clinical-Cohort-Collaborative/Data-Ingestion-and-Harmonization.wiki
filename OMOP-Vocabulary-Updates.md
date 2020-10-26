OMOP Vocabulary updates are performed monthly or as needed if more frequent update is necessary. OMOP Vocabulary is downloaded from https://athena.ohdsi.org/vocabulary/list.

The following list of standardized vocabularies are included in the update:

* ICD10CM	-	International Classification of Diseases, Tenth Revision, Clinical Modification (NCHS)
* NUCC	-	National Uniform Claim Committee Health Care Provider Taxonomy Code Set (NUCC)
* Revenue Code	-	UB04/CMS1450 Revenue Codes (CMS)
* LOINC	-	Logical Observation Identifiers Names and Codes (Regenstrief Institute)
* SNOMED	-	Systematic Nomenclature of Medicine - Clinical Terms (IHTSDO)
* Gender	-	OMOP Gender
* NDC	-	National Drug Code (FDA and manufacturers)
* RxNorm Extension	-	RxNorm Extension (OHDSI)
* SPL	-	Structured Product Labeling (FDA)
* RxNorm	-	RxNorm (NLM)
* ICD9Proc	-	International Classification of Diseases, Ninth Revision, Clinical Modification, Volume 3 (NCHS)
* ATC	-	WHO Anatomic Therapeutic Chemical Classification
* Ethnicity	-	OMOP Ethnicity
* CPT4	-	Current Procedural Terminology version 4 (AMA)
* HCPCS	-	Healthcare Common Procedure Coding System (CMS)
* CMS Place of Service	-	Place of Service Codes for Professional Claims (CMS)
* Currency	-	International Currency Symbol (ISO 4217)
* Medicare Specialty	-	Medicare provider/supplier specialty codes (CMS)
* Race	-	Race and Ethnicity Code Set (USBC)
* ICD9CM	-	International Classification of Diseases, Ninth Revision, Clinical Modification, Volume 1 and 2 (NCHS)
* ABMS	-	Provider Specialty (American Board of Medical Specialties)
* OMOP Extension	-	OMOP Extension (OHDSI)
* CVX	-	CDC Vaccine Administered CVX (NCIRD)
* PPI	-	AllOfUs_PPI (Columbia)
* CIEL	Columbia International eHealth Laboratory (Columbia University)



* 	The CPT-4 vocabulary is reconstituted to the concept table manually and updated. 
See below for details.
1. unpack the zip files. 
1. After unpacking, simply open a command line in the directory you unpacked all the files into and run "java -Dumls-user=xxx -Dumls-password=xxx -jar cpt4.jar 5". Please replace "xxx" with UMLS username and password. (***Note, this step will update the CONCEPT.csv file by merging the CPT4 codes. It is a good practice to create a backup copy of the CONCEPT.csv before running this utility. )
1. Backup the OMOP vocabulary tables.
1. Truncate the OMOP vocabulary table. 
1. Load the newly downloaded/ updated  *.csv files into the OMOP vocabulary tables.


Important: All vocabularies are fully represented in the downloaded files with the exception of CPT-4: OHDSI does not have a distribution license to ship CPT-4 codes together with the descriptions. Therefore, CPT4 vocabularies are updated manually by logging into the UMLS site. 
