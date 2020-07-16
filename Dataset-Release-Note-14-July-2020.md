
# DataSet Release Date: 14 July 2020

Datasets released to the Palantir foundry includes three OMOP data sources and four PCORnet sources.

Please note, the mapping information are built from the documentation provided from the Samvit. These documents are checked in [here.](https://github.com/National-COVID-Cohort-Collaborative/Data-Ingestion-and-Harmonization/tree/master/CDMDataMaps) 
Please refer to the following cross walk tables for the currently mapped valueSets concept ids that are used in transforming the PCORnet CDM data source terms to OMOP concept ids. 
The actual table definitions and the values set to the terms are found [here.](https://github.com/National-COVID-Cohort-Collaborative/Data-Ingestion-and-Harmonization/tree/master/ETLProcess/scripts)
Here are the PCORnet data source terms cross walk table listing:
* N3c_xwalk_mapping.sql 
* p2o_vital_term_xwalk.sql
* n3c_xwalk_mapping.sql
* p2o_admitting_source_xwalk.sql
* p2o_death_term_xwalk.sql
* p2o_demo_term_xwalk.sql
* p2o_discharge_status_xwalk.sql
* p2o_dispense_source_xwalk.sql
* p2o_facility_type_xwalk.sql
* p2o_medadmin_term_xwalk.sql
* p2o_term_xwalk.sql

Updates from last realease:

1. We have applied the logic to add LOINC codes to the uncoded COVID tests. The tool leveraged in this case is [COVID-19 TestNorm](https://academic.oup.com/jamia/article/doi/10.1093/jamia/ocaa145/5860833). The corrections are not applied  when there are original LOINC codes present but only applied to those lab measures with missing LOINC codes, with the intention to help downstream analyses without obfuscating real data. Details on the corrections can be found at [COVID19 LOINC CODE correction](https://github.com/National-COVID-Cohort-Collaborative/Data-Ingestion-and-Harmonization/wiki/COVID19-LOINC--Corrected).
2. The COVID Lab tests list is aligned with scripts from [Phenotype_Data_Acquisition Workstream](https://github.com/National-COVID-Cohort-Collaborative/Phenotype_Data_Acquisition/wiki/Latest-Phenotype). This will be updated with the upstream phenotyping workstream.



Known Issues:
1. Please note the records in the Observation table have a concept in the Measurement domain (there are a couple other mismatched tables and domains as well). This is a known issue. We are working with the SMEs on this topic. 

2.	The “flavors of null” issue. This is a known issue. We may choose to change these values in the future for the current concept id values used for Unknown, No Information, Other. 




## Interpretation of Qualitative Results

Qualitative results are an important aspects of the lab measures. In our scenario, the qualitative results are essential for all COVID related patients with the expectation that most of their labs would be reported in qualitative results. Here is how we handled the qualitative results during the ETL process and these concept ids would be used to identify a specific subgroup of patients.
We are working to achieve gross mapping sufficient for the current level of sophistication in our users to be able to recognize positive and negatives, but that we are also anticipating a more refined perspective from the researchers in the future to be able to discern temporarily and thus are accommodating that by also preserving the original values.


|      Qualatitive results          | Concept ID    |Name for the Concept ID                    |
|----------------|-------------------------------|-----------------------------|
|positive|45884084            |[Positive](https://athena.ohdsi.org/search-terms/terms/45884084)           |
|negative      |45878583          |[Negative](https://athena.ohdsi.org/search-terms/terms/45878583)           |
|pos          | 45884084|[Positive](https://athena.ohdsi.org/search-terms/terms/45884084)|
|neg|45878583           |[Negative](https://athena.ohdsi.org/search-terms/terms/45878583)           |
|presumptive positive|45884084           |[Positive](https://athena.ohdsi.org/search-terms/terms/45884084)|
|presumptive negative|45878583|[Negative](https://athena.ohdsi.org/search-terms/terms/45878583)|
|detected|45884084           |[Positive](https://athena.ohdsi.org/search-terms/terms/45884084) |
|not detected |45878583        |[Negative](https://athena.ohdsi.org/search-terms/terms/45878583)|
|inconclusive|45877990|[Inconclusive](https://athena.ohdsi.org/search-terms/terms/45877990)|
|normal|45884153           |[Normal](https://athena.ohdsi.org/search-terms/terms/45884153)           |
|abnormal|45878745|[Abnormal](https://athena.ohdsi.org/search-terms/terms/45878745)           |
|low |45881666|[Low](https://athena.ohdsi.org/search-terms/terms/45881666)|
|high|45876384|[High](https://athena.ohdsi.org/search-terms/terms/45876384)|
|borderline|45880922|[Borderline](https://athena.ohdsi.org/search-terms/terms/45880922)            |
|elevated|4328749|[High](https://athena.ohdsi.org/search-terms/terms/4328749)            |
|undetermined|45880649|[Undetermined](https://athena.ohdsi.org/search-terms/terms/45880649)|
|undetectable|45878583|[Negative](https://athena.ohdsi.org/search-terms/terms/45878583)|
|un|0|Null         |
|unknown|0|Null            |
|no information|46237210|[No information](https://athena.ohdsi.org/search-terms/terms/46237210)|


| dataPartnerID | CDM     | CDM VERSON | LastUpdateDate |
| ------------- | ------- | ---------- |:--------------:|
| 1000          | PCORNET | 5.1        |   14-JUL-20    |
|2000|PCORNET | 5.1 | 14-JUL-20    |

