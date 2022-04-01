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
| route_of_administration | Oral | Oral route (qualifier value) | 4132161 |
| route_of_administration | IV Push | Intravenous route (qualifier value) | 4171047 |
| route_of_administration | IVPB | Intravenous route (qualifier value) | 4171047 |
| route_of_administration | Intramuscular | Intramuscular route | 4302612 |
| route_of_administration | SubCutaneous | Subcutaneous route (qualifier value) | 4142048 |
| route_of_administration | Topical | Topical route (qualifier value) | 4263689 |
| route_of_administration | Intramuscular route | Intramuscular route | 4302612 |
| route_of_administration | By Mouth | Oral route (qualifier value) | 4132161 |
| route_of_administration | MISC | No matching concept | 0 |
| route_of_administration | Continuous IV | Intravenous route (qualifier value) | 4171047 |
| route_of_administration | IntraMuscular | Intramuscular route | 4302612 |
| route_of_administration | Bolus IV | Intravenous route (qualifier value) | 4171047 |
| route_of_administration | NEB | Nebulized | 4219814 |
| route_of_administration | MDI | metered dose inhaler | 40486069 |
| route_of_administration | Per Rectum | Rectal route (qualifier value) | 4290759 |
| route_of_administration | GTUBE | Gastrostomy route | 4132254 |
| route_of_administration | "Eye  Both" | Ophthalmic route (qualifier value) | 4184451 |
| route_of_administration | Inhalation | Respiratory tract route (qualifier value) | 40486069 |
| route_of_administration | Local Infiltration | Infiltration route (qualifier value) | 37397638 |
| route_of_administration | IntraNasal | Respiratory tract route (qualifier value) | 40486069 |
| route_of_administration | Mod Sed IV Push | Intravenous route (qualifier value) | 4171047 |
| route_of_administration | IM | IM route | 4302612 |
| route_of_administration | Inhale | Respiratory tract route (qualifier value) | 40486069 |
| route_of_administration | Subcutaneous | Subcutaneous route (qualifier value) | 4142048 |
| route_of_administration | Epidural | Epidural route (qualifier value) | 4225555 |
| route_of_administration | Sublingual | Sublingual route (qualifier value) | 4292110 |
| route_of_administration | IntraTheCal | Intrathecal route (qualifier value) | 4217202 |
| route_of_administration | TransDermal | Transdermal route (qualifier value) | 4262099 |
| route_of_administration | "Eye  Right" | Ophthalmic route (qualifier value) | 4184451 |
| route_of_administration | "Eye  Left" | Ophthalmic route (qualifier value) | 4184451 |
| route_of_administration | Vaginal | Vaginal route (qualifier value) | 4057765 |
| route_of_administration | Oral route | Oral route (qualifier value) | 4132161 |
| route_of_administration | PeriNeural | Perineural use | 4157761 |
| route_of_administration | rectally | Rectal route (qualifier value) | 4290759 |
| route_of_administration | Buccal | Buccal route (qualifier value) | 4181897 |
| route_of_administration | SL | sublingual | 4292110 |
| route_of_administration | IntraVesical | Intravesical use | 4186838 |
| route_of_administration | IntraArticular | Intra-articular route (qualifier value) | 4006860 |
| route_of_administration | "Ear  Both" | Otic route (qualifier value) | 4023156 |
| route_of_administration | VIA Gastrostomy Tube | Gastrostomy route | 4132254 |
| route_of_administration | NGT | naso-gastric tube | 4132711 |
| route_of_administration | IntraCath | Intrathecal route (qualifier value) | 4217202 |


