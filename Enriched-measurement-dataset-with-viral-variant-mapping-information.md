# The enriched measurement dataset with the viral variant mapping is built using the following mapping rules

*If sites submit viral summary data to N3C, the following mapping is applied to the viral variant enriched measurement dataset
- measurement_concept_id is map to SNOMEDCT of LOINC [96741-4](https://loinc.org/96741-4/)
- pango lineage is mapped as value_as_concept_id. The pango_lineage must be an exact match and it is based on a public source. 
- the free text summary is stored in the value_as_source_value
> i.e. the value_as_concept_id is mapped using the free text summary data for the variant which should include at minimum the WHO variant name (i.e., Greek letter name, for example "Omicron") OR the Pango lineage (e.g., "B.1.1.529")	B.1.617.2|21J (Delta)|USA: Connecticut|CDCBI-CRSP_2Y5TF7OE6OJLBO74

* value_as_concept_id is the categorical result of the viral variant lab test and will be noted with the the concept_id of the greek letter qualifier from the SNOMEDCT vocabruary.
 
* the original viral variant summary text will be stored in the value_source_value field as the verbatim result value of the source data .

* Note, visit_occurrence_id in the measurement dataset may not be available. The specimen date value may be used to approximate the visit date. The person_id will be set if the PPRL matched person exist. 

* This mapping table will get updated when the new pango_lineage becomes available from the public source. 
* pango_lineage and who_label will be added to the measurement domain for reference. If the sub_lineage information is available it will be present in the sub_lineage column.  

|target_domain	|target_concept_id |pango_lineage  |who_label       |value_as_concept_id|
|----------------|----------------|----------------|----------------|----------------|
|MEASUREMENT	|36033667	|B.1.1.7	|Alpha	|4137015|
|MEASUREMENT	|36033667	|B.1.351	|Beta	|4126030|
|MEASUREMENT	|36033667	|P.1	|Gamma	|4224573|
|MEASUREMENT	|36033667	|B.1.427	|Epsilon	|4129283|
|MEASUREMENT	|36033667	|B.1.429	|Epsilon	|4129283|
|MEASUREMENT	|36033667	|B.1.525	|Eta	|4224574|
|MEASUREMENT	|36033667	|B.1.526	|Iota	|4127655|
|MEASUREMENT	|36033667	|B.1.617.1	|Kappa	|4126534|
|MEASUREMENT	|36033667	|B.1.617.3	|N/A	|45884396|
|MEASUREMENT	|36033667	|P.2	|Zeta	|4226646|
|MEASUREMENT	|36033667	|B.1.621	|Mu	|4134629|
|MEASUREMENT	|36033667	|B.1.621.1	|Mu	|4134629|
|MEASUREMENT	|36033667	|C.37	|Lambda	|4228772|
|MEASUREMENT	|36033667	|B.1.617.2	|Delta	|4129645|
|MEASUREMENT	|36033667	|B.1.1.529	|Omicron	|4228611|
|MEASUREMENT	|36033667	|Q.	|Alpha	|4137015|
|MEASUREMENT	|36033667	|B.1	|Alpha	|4137015|
|MEASUREMENT	|36033667	|P.1	|Gamma	|4224573|
|MEASUREMENT	|36033667	|AY.	|Delta	|4129645|
|MEASUREMENT	|36033667	|BA.	|Omicron	|4228611|

* N3C PPRL viral variant info [page](https://discovery.biothings.io/faq/n3c#parsing-info)
* CDC on viral variant info [page](https://www.cdc.gov/coronavirus/2019-ncov/variants/variant-classifications.html)
