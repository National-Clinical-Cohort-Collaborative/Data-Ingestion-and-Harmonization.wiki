* UMLS:HL7V3.0:VisitType:AMB	Visit: Field	- use 9202 Ambulatory Visit
* UMLS:HL7V3.0:VisitType:EMER	Visit: Field	- use 9203 Emergency Department Visit


* Medication table - rx_code can contain different src code.
use the following set of columns to identify the unique row: patient_id,encounter_id,rx_code_system, rx_code,rx_description,rx_source, start_date,mapped_code_system,mapped_code from the medicaiton table.
