## OMOP CDM

|TABLE Name | REQUIRED OR OPTIONAL| comment|
|-------|-------|-----|
|PERSON	|Required||
|OBSERVATION_PERIOD|	Required|
|VISIT_OCCURRENCE|	Required|
|CONDITION_OCCURRENCE|	Required| |
|DRUG_EXPOSURE|	Required| |
|PROCEDURE_OCCURRENCE	|Required| |
|DEVICE_EXPOSURE	|Optional| |
|MEASUREMENT|	Required| |
|VISIT_DETAIL|	Optional| Required if participating in ADT|
|NOTE| Optional |	Required if participating in NLP|
|NOTE_NLP	|Optional |	Required if participating in NLP|
|OBSERVATION	|Required |
|SPECIMEN	|Optional|
|FACT_RELATIONSHIP|	Omit|
|LOCATION	|Required|
|CARE_SITE	|Required| care location|
|PROVIDER	|Required|
|PAYER_PLAN_PERIOD|	Optional|
|COST	|Omit|
|DRUG_ERA|	Required|
|DOSE_ERA|	Optional|
|CONDITION_ERA	|Required|
|METADATA	|Omit|
|CDM_SOURCE	|Omit|
|DEATH	|Required|

## PCORNet CDM
|TABLE Name | Required OR Optional	| Comments|
|-------|-------|-----|
|DEMOGRAPHIC|	Required	|
|ENCOUNTER|	Required| |	
|CONDITION|	Required| |	
|DEATH|	Required	| |
|DEATH_CAUSE	|Optional	|Many sites do not have this table populated. Great to have from those that do.|
|DIAGNOSIS	|Required| |	
|DISPENSING	|Optional| |	Many sites do not have this table populated. Great to have from those that do.|
|IMMUNIZATION	|Optional	||
|LAB_RESULT_CM	|Required	|Highly recommended to map at least COVID lab results to RESULT_QUAL field|
|LDS_ADDRESS_HISTORY	|Optional|	Highly recommended to populate at least most current ZIP|
|MED_ADMIN	|Required	||
|OBS_CLIN	|Optional	|Only needed if your site has opted to populate extra COVID variables in this table.|
|OBS_GEN	|Optional	|Only needed if your site has opted to populate extra COVID variables in this table.|
|PRESCRIBING	|Required	|
|PRO_CM	|Optional|	
|PROCEDURES	|Required	|
|PROVIDER	|Optional|	
|VITAL	|Required	|
|ENROLLMENT	|Omit	|
|PCORNET_TRIAL	|Omit	|
|HASH_TOKEN	|Omit	|
|HARVEST	|Omit	|