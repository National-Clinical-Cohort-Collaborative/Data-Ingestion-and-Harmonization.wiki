# LONG COVID SPECIALTY CLINIC VISIT DATA 

CDMs are sending in Long COVID-19 specialty clinic visit data in various source tables. 
The mapping information is documented here and logic of how we are harvesting this data from the various CDMs. 

`source CDMs:` 
`OMOP CDM`
`PCORnet CDM`
`TriNetX CDM`
`ACT CDM`

### TriNetX CDM
* Encounter table will have a column named 'is_long_covid'.  The values will be either "t" or "f". 
If "t" then add this data to the observation with the following values: 

|observation domain| value|
|-------|--------|
|observation_concept_id|2004207791|
|observation_type_concept_id|32817|
|observation_source_value|N3C:LongCOVIDSpecialtyVisit|
|observation_source_concept_id|2004207791|

*** Encounter data should be processed for the visit_occurrence regardless of is_long_covid value of t or f.

### PCORNet CDM
* Obs_gen table will have data with obsg.obsgen_type = 'UD_CLINICTYPE' and obsg.obsgen_code = 'PASC' These should be mapped to Observation with observation_concept_id = 2004207791, which is N3C observation concept id for long COVID clinic visit 

### ACT CDM
* observation_fact table will have data where concept_cd will contain 'N3C:long-covid clinic' prefix. These should be mapped to Observation with the observation_conept_id = 2004207791, which is N3C observation concept id for long COVID clinic visit 