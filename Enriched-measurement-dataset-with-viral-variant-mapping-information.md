# The enriched measurement dataset with the viral variant mapping is built using the following mapping rules

*If sites submit viral summary data to N3C, the following mapping is applied to the viral variant enriched measurement dataset
- measurement_concept_id is map to SNOMEDCT of LOINC [96741-4](https://loinc.org/96741-4/)
- pango lineage is mapped as value_as_concept_id 
- the free text summary is stored in the value_as_source_value
> i.e. a free text summary for the variant that should include at minimum the WHO variant name (i.e., Greek letter name, for example "Omicron") OR the Pango lineage (e.g., "B.1.1.529")	B.1.617.2|21J (Delta)|USA: Connecticut|CDCBI-CRSP_2Y5TF7OE6OJLBO74

* The the Pango lineage from the Viral_Variant_Summary is referenced and the value_as_concept_id will contain the concept id that is equivalent to the SNOMEDCT measurement qualifier value concept id. 
> i.e. Greek letter omicron (qualifier value) is mapped to 4228611

* Note, the visit_occurrence_id in this measurement dataset is left blank as it may not be a visit to an hospital location but a visit to a pharmacy or lab site.