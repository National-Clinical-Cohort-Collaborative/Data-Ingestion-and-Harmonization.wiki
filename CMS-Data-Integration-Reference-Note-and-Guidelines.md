### Visit Types - **note these were from 1% sample/ refer to CMS place of visits - these visit types are rolled up into the parent visits based on the OMOP vocabulary CMS place of visits hierarchy.

|	visit_concept_ids	|	visit_concept_name	|
|	---------|	---------------	|
|	9202	|	Outpatient Visit	|
|	9203	|	Emergency Room Visit	|
|	9201	|	Inpatient Hospital Stay	|
|	262	|	Emergency Room Visit and Inpatient Visit	|
|	42898160	|	Institutional Professional Consult	|
|	42898160	|	Non-Acute Institutional Stay or Non-hospital institution visit	|
|	581385	|	Observation Stay	|
|	5083	|	Telehealth	|
|	9201	|	Non-Acute Hospital Stay	|
|	9202	|	X Other Ambulatory Visit	|
|	9202	|	O Ambulatory Visit	|
|	9202	|	OP Outpatient Visit	|
|	0	|	No Information	|
|	0	|	Other	|
|	0	|	Unknown	|
|  38004677	|	Mammography Center|
|8650	|	Birthing Center|
| 38004696	|	Radiation Therapy Center|
|8976	|	Psychiatric Residential Treatment Center|
|8883	|	Ambulatory Surgical Center|
|581379| Inpatient critical care facility |


### Weak positve
* weak positives are only in the context of first wave COVID cases (before May 2020) when we had very poor ICD coding and lacked clinical guidance. The weak positive was a criteria we created for people who had 2 or more COVID-19 symptoms (different concepts) during the period of time prior to the CDC guidance. It was phased out in May 2020 when CDC guidance was issued.
People who meet weak positive would be: TWO or more of the “Weak Positive” diagnosis codes from the ICD-10 or SNOMED tables  during the same encounter or on the same date, on or prior to 5/1/2020 (start date is 1/1/2020)
*  Weak positive codes are in this [Wiki page: ](https://github.com/National-COVID-Cohort-Collaborative/Phenotype_Data_Acquisition/wiki/Latest-Phenotype)
i.e. Confidence level = Weak positive
* Same encounter = same visit same patient on the same date

# Medicare Source file terminology

|            source file    | description |vocabulary codes| source columns | visit/comments | 
|----------------|-------------------------------|-----------------------------|-------------------|--------|
| mbsf| Benefit member         |gender, race, ethnicity     | SEX_IDENT_CD, BENE_RACE_CD, RTI_RACE_CD|
| dm | Durable Medical Equipment         |ICD10CM, HCPCS| PDGNS_CD, LINEDGNS, HCPCS_CD, DGNSCD01 to DGNSCD12 | PLCSRVC - place of service |
| hh | Home Health            |ICD10CM, HCPCS        | PDGNS_CD, DGNS_E, DGNSCD01 to DGNSCD25, HCPSCD01 to HCPSCD45|
| hs | Hospice |ICD10CM, HCPCS| [PDGNS_CD, DGNS_E, DGNSCD01 to DGNSCD25, HCPSCD01 to HCPSCD45 |
| ip | Inpatient |ICD10CM, ICD10PCS | PDGNS_CD, DGNS_E, DGNSCD01-25,  PRCDRCD01-25, HCPSCD01-45 | RVCNTR01-45 -if column does not match, use TYPE_ADM for er ip visit|
| opl | Outpatient |ICD10CM, HCPCS | DGNS_E, PDGNS_CD, DGNSCD01 to DGNSCD25, HCPCS_CD, EDGNCD01-EDGNCD12 |
| pb | part B|ICD10CM |PDGNS_CD, LINEDGNS, HCPCS_CD, DGNSCD01 to DGNSCD12  |  PDGNS_CD-Claim Principal Diagnosis Code, LINEDGNS-Line Diagnosis Code
| pde | part D |11-digit NDC | PROD_SERVICE_ID |
| sn | Skilled Nursing |ICD10CM, HCPCS | PDGNS_CD, AD_DGNS, DGNS_E, DGNSCD01 to DGNSCD25, HCPSCD01 to HCPSCD45 |

*IP- place of service is used to map the visit_concept_id ( ip, op, iper)
TYPE_ADM in ( 1, 5) then erip(262) otherwise ip(9201)
*HCPCS: REV_DT dates of service used in all HCPCS codes in outpatient service. HH - service date should be present in all claims.  
### Medicare Dates for Visit_details / Visit_occurrence 
| source file| start dt| end dt | other information to consider |
|----|----|----|-------|
| ip| ADMSN_DT | DSCHRGDT |if TYPE_ADM is 1 or 5 then iper otherwise ip, PMT_AMT > 0, Revenue center code is also referenced. If the emergency room revenue code is present within the same person's claims for the specified start and end date, then it will get the IPER visit assignment.  |
| opl | FROM_DT | THRU_DT| REVPMT > 0 | 
| sn |ADMSN_DT | max( DSCHRGDT) |PMT_AMT must > 0 to complete the stay |
| hs |FROM_DT |THRU_DT | |
| dm | EXPNSDT1|EXPNSDT2 | |
| pb|EXPNSDT1 |EXPNSDT2 | |
| pde |RX_DOS_DT |RX_END_DT=RX_DOS_DT + ( days_supply) * refills | refills and days_supply not null |
| hh | FROM_DT |THRU_DT |PMT_AMT > 0 , REV_DT01-45 |

rev center codes let's us know that if ip from er
** [rev center codes:](https://resdac.org/cms-data/variables/revenue-center-code-ffs)
** [Claim Principal Diagnosis Code:](https://resdac.org/cms-data/variables/claim-principal-diagnosis-code-encounter)
** [type_adm codes:](https://resdac.org/cms-data/variables/admission-type-code)

# Medicaid Source file terminology

|            source file    | description |vocabulary codes| source columns | Notes/ Comments| 
|----------------|-------------------------------|-----------------------------|-------------------|--------|
| de_base| Demographics and Eligibility (DE) base    |gender, race, ethnicity     | SEX_CD, RACE_ETHNCTY_CD, RACE_ETHNCTY_CD |
| ip |Inpatient claims        |ICD10CM, ICD10PCS| DMTG_DGNS_CD, DGNS_CD_1-12 and  PRCDR_CD_1 to PRCDR_CD_6, NDC | split into two types of visits - ip or erip visit. The ip or erip visits are based on REV_CNTR_CD see list of REV_CNTR_CD values below for ERIP) |
| lt | Long-term care (Claims)      |ICD10CM      | ADMTG_DGNS_CD, DGNS_CD_1 - 5| 42898160 long term care visit or BILL_TYPE_CD 2nd digit classification code if =1 then inpatient if =3 outpatient or all other long term care facility which is mapped to 42898160 - non-hospital institutional visit) 
| ot | Other services (Claims) |ICD10CM, HCPCS|  DGNS_CD_1 - DGNS_CD_2 and  LINE_PRCDR_CD | outpatient or emergency room visit, based on REV_CNTR_CD ( 0450, 0451, 0452, 0456, 0459,0981)
|rx | Prescriptions (claims) | NDC | NDC | 32869=Pharmacy claims |

` REV_CNTR_CD for Erip  i.e. 0450 = Emergency room - general classification`
`    0451 = Emergency room - EMTALA emergency medical screening services`
`    0452 = Emergency room - ER beyond EMTALA screening`
`    0456 = Emergency room-urgent care`
    `0459 = Emergency room-other`
    `0981 = Professional fees-emergency room `
* BILL_TYPE_CD third digit classification-  1 Inpatient or  2 Inpatient or 8	Swing Bed for inpatient visit otherwise all other code should be set to outpatient visit

### Medicaid Dates for Encounters
| source file| start dt| end dt | other information to consider |
|----|----|----|-------|
| ip| ADMSN_DT | DSCHRGDT |REV_CNTR_CD in ("0450", "0451", "0452", "0456", "0459", "0981") determines ERIP, otherwise it is IP visit.  MDCD_PD_AMT>= 0 allow 0 but omit < 0 amount  ip and erip visits based on REV_CNTR_CD |
| lt |SRVC_BGN_DT| SRVC_END_DT| BILL_TYPE_CD_digit2 = 3 then outpatient or if BILL_TYPE_CD_digit2 = 1 then inpatient or otherwise long term care which non-hospital institution visit. Also note, if  LT claims are filed in group of months or weeks, so if the date are 1 day apart then they should get assigned to one visit. MDCD_PD_AMT allow 0 but omit < 0 amount and omit if CLM_TYPE_CD is not Z =denied (post processing may be required to collapse all mini-visits that are continuous. |
| ot |SRVC_BGN_DT| SRVC_END_DT| Outpatient or ER visit based on REV_CNTR_CD - MDCD_PD_AMT allow 0 but omit < 0 amount |
| rx |MDCD_PD_DT|RX_END_DT=MDCD_PD_DT+ ( DAYS_SUPPLY) if 0 refill or MDCD_PD_DT+ (( DAYS_SUPPLY) * if NEW_RX_REFILL_NUM > 0)| refills and days_supply not null, BILLED_AMT > 0 | 

### Person's duplicate demographic information
If duplicate demographic information exist for a person, then the latest year information is chosen and if the duplicate information exist within the same year then MDCD_ENRLMT_DAYS_YR value is use to select the data with maximum days.   