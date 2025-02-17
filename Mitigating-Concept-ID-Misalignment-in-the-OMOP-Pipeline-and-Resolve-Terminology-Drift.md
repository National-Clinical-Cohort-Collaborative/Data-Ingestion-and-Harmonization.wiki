# N3C or Tenant Data Pipeline - Data Ingestion Terminology Translation

The N3C Clinical Enclave and COVID data pipelines are implemented through a series of data transformation steps which include extracting, transforming, and loading the transformed data into an OMOP Common Data Model (CDM) instance. The data partners’ datasets terminology translation uses a unified version of the OMOP vocabulary tables in the Enclave. 
 
The data partners submit a compressed zip file into the pipeline in one of the predefined CDM layout formats used by the CTSA consortium (i.e. PCORnet, ACT, TriNetX, PEDSnet, and OMOP CDM). Currently there are five distinct ingest pipeline implementations, one for each CDM model as shown in Figure 1.  
![image](https://github.com/user-attachments/assets/834e8db0-deac-4d60-bd6d-802a8d492abb)
Figure 1.

## Non-OMOP CDM Data Ingestion Harmonizaion pipeline
When data is submitted in a non-OMOP CDM format, it undergoes multiple ingestion steps, including a terminology translation step that maps source-coded data to OMOP vocabulary concepts. This process ensures that research data from disparate healthcare systems is standardized using a unified version of the OMOP vocabulary tables.

By applying a single OMOP vocabulary version during translation, the characteristics of clinical codes in the source data are consistently and uniformly mapped, minimizing variability and ensuring alignment with OMOP standards. As a result, the “meaning” behind the coded clinical data is preserved, with each concept interpreted according to the standardized terminology assignment in the OMOP vocabulary. This single-version translation approach is applied uniformly across all submitted datasets, ensuring consistent mapping of OMOP concept IDs across sites.

## OMOP-CDM
When site data is submitted in the OMOP CDM format, we skip the terminology translation step in the ingest pipeline. The data is already in the OMOP CDM format with prior translation previously applied at the data_partner site where the OMOP terminology coded concept is in the form of <domain>_concept_ids.
However,  semantic drift occurs when different versions of OMOP vocabulary tables are used prior to data submission. Below is the list of OMOP vocabulary versions used by the site. 

![image](https://github.com/user-attachments/assets/7481317e-56e0-42c9-8051-891fb05b543a)

Figure 2. 
This results in data quality issues in the N3C Enclave where the newest unified version of the OMOP vocabulary tables are used. The older versions have deprecated, deleted, updated, or added concepts compared to the new. As a result the OMOP CDM data that used the older version of the vocabulary tables to perform the ETL will contain data with terminology drift which has a downstream effect on concept sets used in various phenotype definitions. The terminology gap is compounded as the OMOP vocabulary version gap increases since an increased number of concepts may become non-standard with updated versions of the OMOP vocabulary tables. 

