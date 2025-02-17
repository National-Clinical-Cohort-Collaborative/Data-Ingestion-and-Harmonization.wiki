# N3C or Tenant Data Pipeline - Data Ingestion Terminology Translation

The N3C Clinical Enclave and COVID data pipelines are implemented through a series of data transformation steps which include extracting, transforming, and loading the transformed data into an OMOP Common Data Model (CDM) instance. The data partners’ datasets terminology translation uses a unified version of the OMOP vocabulary tables in the Enclave. 
 
The data partners submit a compressed zip file into the pipeline in one of the predefined CDM layout formats used by the CTSA consortium (i.e. PCORnet, ACT, TriNetX, PEDSnet, and OMOP CDM). Currently there are five distinct ingest pipeline implementations, one for each CDM model as shown in Figure 1.  
![image](https://github.com/user-attachments/assets/834e8db0-deac-4d60-bd6d-802a8d492abb)
Figure 1.

## Non-OMOP CDM Data Ingestion Harmonizaion pipeline
When data is submitted in a non-OMOP CDM format, it undergoes multiple ingestion steps, including a terminology translation step that maps source-coded data to OMOP vocabulary concepts. This process ensures that research data from disparate healthcare systems is standardized using a unified version of the OMOP vocabulary tables.

By applying a single OMOP vocabulary version during translation, the characteristics of clinical codes in the source data are consistently and uniformly mapped, minimizing variability and ensuring alignment with OMOP standards. As a result, the “meaning” behind the coded clinical data is preserved, with each concept interpreted according to the standardized terminology assignment in the OMOP vocabulary. This single-version translation approach is applied uniformly across all submitted datasets, ensuring consistent mapping of OMOP concept IDs across sites.