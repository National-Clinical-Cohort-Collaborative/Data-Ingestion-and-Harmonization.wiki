Missing VS mappings from the Mapping document and incrementally added ETL rules for TrinetX data is be documented here. 
* UMLS:HL7V3.0:VisitType:AMB	Visit: Field	- use 9202 Ambulatory Visit
* UMLS:HL7V3.0:VisitType:EMER	Visit: Field	- use 9203 Emergency Department Visit
* Reference: https://www.hl7.org/fhir/v3/ActEncounterCode/vs.html
* same encounter id for the same patient on the same date with two different visit type of ER and IP are merged as one EI

* No pk field is present in the TrinetX tables. We will be adding the pk field column to Diagnosis, Lab_result, Medication, Procedures table. 
* Uniqueness -TrinetX does not enforce uniqueness of the data in Diagnosis, Lab_result, Medication, Procedure tables. For example, a patient receiving the same drug twice in the same day or getting the same lab test every 30 minute can be a real scenario.  Unlike the medication table, in Diagnosis table, same diagnosis code for the same patient and on the same encounter date should not be entered twice as that is considered duplicate row. (per meeting with Matvey on Aug.13th tech Q&A session). Each columns in the table will need to be investigated in order to define which columns should be used to generate a pk field.
* Following rules will be used to ETL TrinetX data: 
1.	For all TrinetX table, de-dup using specific columns in the table. This is due to the fact that using all columns to generate the pk id field resulted in a duplicate row as explained above.
2.	Create and assign a pk value for each row and use that to process the data. Use specific columns in the table to identify the uniqueness of the row.  TrinetX do not enforce uniqueness of the row in their table, as a result we are seeing duplicate rows in the data.


* Medication table - rx_code can contain different src code.
use the following set of columns to identify the unique row: patient_id,encounter_id,rx_code,rx_source, start_date,mapped_code_system,mapped_code from the medication table where mapped_code is not null. 
For example, multiple source rx_code exist for the same patient on a same encounter that is mapped to the same rx_code.

|     rx_code | mapped_code |
| :-----------:|:-----------: |
| UNMC-897696 | 3423        |
| UNMC-225549 | 3423        |
| UNMC-203177 | 3423        |
|UNMC-897698 |   3423|
