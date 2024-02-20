# Vaue set mapping table structure Explained. 

The static iteration of the value set mapping table is established once for each Common Data Model (CDM) model. Conversely, the dynamically generated rendition of the mapping table is freshly generated within every pipeline ingestion process, specifically tailored to accommodate terminology-based codes found in the each data partner's source data. This approach guarantees the adaptability of the mapping table to the unique needs of each data source transformation, offering flexibility and precision in concept translation throughout the conversion of source data to the OMOP CDM.

***
| columns | description |
| -------- | ------- |
| CDM_Data_SOURCE| It name of the data source refers to the source data Common Data Model abbreviated name, i.e. OMOP, ACT, TriNetX, or PCORnet.    |
| CDM_TBL_NAME | CDM table name where specifid value is found in the data source     |
| CDM_TABLE_COLUMN_NAME | column name within the table list in the CDM_TBL_NAME column where the data values is found.   |

* CDM_Data_SOURCE - It name of the data source refers to the source data Common Data Model abbreviated name, i.e. OMOP, ACT, TriNetX, or PCORnet. 
* CDM_TBL_NAME - CDM table name found in the CDM data source
* CDM_TABLE_COLUMN_NAME - column name within the table list in the CDM_TBL_NAME column where the data values is found.
* SRC_CD - permissible data values, it is often an enumerated list of permissble values found in the source data.
* SRC_CD_DESCRIPTION - Description of the value listed in the SRC_CD column. 
* TARGET_CONCEPT_ID - 
* TARGET_CONCEPT_NAME
* TARGET_DOMAIN_ID
* TARGET_VOCABULARY_ID
* TARGET_CONCEPT_CLASS_ID
* TARGET_STANDARD_CONCEPT
* TARGET_CONCEPT_CODE
* TARGET_TBL_COLUMN_NAME - used as a reference to specify the location of data element in the source data.  



