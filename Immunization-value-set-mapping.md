## PCORnet CDM
* Only the immunization with completed status should be included in the drug_exposure. i.e. vx_status = 'CP' Other values of vx_status are ER, ND, IC, NI, UN, OT. 
* CP = Completed.
* vx_code_type can be CX, ND, CH, RX, NI, UN, OT. i.e. CX=CVX, ND=NDC, CH=CPT or HCPCS, RX=RxNorm, NI=No Information, UN=Unknown, OT=Other
* immunization table values set mapping information is listed below.
* Immunization: vx_source

|cdm table column name | src_code| src_code_description | concept_id|
|----|----|----|----|
|VX_SOURCE	|DR	|DR=Derived	|0|
|VX_SOURCE	|NI	|NI=No information	|0|
|VX_SOURCE	|OT	|OT=Other	|0|
|VX_SOURCE	|PR	|PR=Patient-reported	|44787730|
|VX_SOURCE	|UN	|UN=Unknown	|0|
|VX_SOURCE	|OD	|OD=Internal administration 	|32818
|VX_SOURCE	|EF	|EF=External Feed	|32818|
|VX_SOURCE	|IS	|IS=Immunization Information Systems	|32818|

* Immunization: vx_route

|cdm table column name | src_code| src_code_description | concept_id|
|----|----|----|----|
|VX_ROUTE	|INTRAMUSCULAR	|Intramuscular route	|4302612|
|VX_ROUTE	|SUBCUTANEOUS	|Subcutaneous route (qualifier value)	|4142048|
|VX_ROUTE	|NASAL	|Nasal route (qualifier value)	|4262914
|VX_ROUTE	|ORAL	|Oral route (qualifier value)	|4132161
|VX_ROUTE	|INTRAVENOUS	|Intravenous route (qualifier value)	|4171047
|VX_ROUTE	|INTRADERMAL	|Intradermal route (qualifier value)	|4156706
|VX_ROUTE	|OT	|OT=Other|	0|

## TriNetX CDM
* medication table value set mappings
* medication: rx_source

|cdm table column name | src_code| src_code_description | concept_id|
|----|----|----|----|
|rx_source	|A	|Medication administration	|581373	|
|rx_source	|O	|Medication order	|38000275	|
|rx_source	|P	|Prescription	|38000177	|
|rx_source	|H	|Medication history	|44787730	|

* medication: route_of_administration

|cdm table column name | src_code| src_code_description | concept_id|
|----|----|----|----|


