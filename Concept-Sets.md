As we work through this list for Data Characterization, please **enter your name/date** in the "Concept Set" column.
Once you are satisfied with your concept set, **create a wiki page** for it, and 
* Include the concept set (in Atlas json format, preferably, for the Palantir folks)
    * Use the [json→sql converter](https://unite.nih.gov/workspace/slate/documents/ohdsi-json-to-sql)
* Include a link to the Palantir code that is most appropriate. (Note: access to our wiki page does NOT automatically provide the user with access to Palantir. Please see the appropriate team for such access.)
* Include on the page, as well, any issues that have arisen from your analysis. Do notify the DI&H team in particular if there are issues for them to deal with before the data set gets to Palantir.)

Variable | Data Type | Peer Review | Concept Sets
-- | -- | -- | --
Age, mean +/- SD | Qn | Cohort Paper |  [Age wiki page](https://github.com/National-COVID-Cohort-Collaborative/Data-Ingestion-and-Harmonization/wiki/Age)
Sex: Male | Nom | Cohort Paper |  
Sex: Female | Nom | Cohort Paper |  
Sex: Unknown | Nom | Cohort Paper |  
Race: Black or African American | Nom | Cohort Paper |  
Race: White | Nom | Cohort Paper |  
Race: Asian | Nom | Cohort Paper |  
Race: Native American/Alaskan | Nom | Cohort Paper |  
Race: Native Hawaiian or Other Pacific Islander | Nom | Cohort Paper |  
Race: Other | Nom | Cohort Paper |  
Race: Not stated | Nom | Cohort Paper |  
Race: Unknown | Nom | Cohort Paper |  
Ethnicity: Hispanic | Nom | Cohort Paper |  
Ethnicity: Not Hispanic | Nom | Cohort Paper |  
Ethnicity: Not stated | Nom | Cohort Paper |  
Ethnicity: Unknown | Nom | Cohort Paper |  
Insurance Payer | Nom | Cohort Paper |  
Smoking Status(?) | Nom | Cohort Paper | May be a phenotype
SARS-CoV-2 PCR tests, median (IQR) | Qn/Nom | Cohort Paper | Complex time course
Charlson Comorbidity Index, median (IQR) | Qn |   |  
Diabetes | Nom | Diabetes |  
Hypertension | Nom |   |  
Chronic Kidney Disease | Nom |   |  
Coronary Artery Disease | Nom |   |  
Heart Failure | Nom |   |  
Chronic Obstructive Pulmonary Disease | Nom |   |  
Asthma | Nom |   |  
Liver Disease | Nom |   |  
Cancer | Nom |   |  
HIV Infection | Nom |   |  
Body Mass Index, mean +/- SD | Qn | Cohort Paper |  
Respiratory Support | Phenotype | Critical Care | Atlas CS # 49
Supplemental Oxygen | Phenotype | Critical Care |  
HF NC | Phenotype | Critical Care |  
NIPPV | Phenotype | Critical Care |  
Invasive Ventilation | Phenotype | Critical Care |  
Clinical Course | Phenotype | Critical Care |  
Hospital LOS, median (IQR) | Qn/Derived | Critical Care |  
ICU LOS, median (IQR) | Qn/Derived | Critical Care |  
Ventilator Days, median (IQR) | Qn/Derived | Critical Care |  
SOFA (ICU admission) | Qn/Derived | Critical Care |  
Erythrocyte Sedimentation Rate (ESR), mm/hr | Qn | Critical Care |  Tanner Zhang 7/14/2020 
Procalcitonin, ng/mL | Qn | Critical Care |  Tanner Zhang 7/14/2020 
pH | Qn | Critical Care |  Tanner Zhang 7/14/2020
Lactate, mmol/L | Qn | Critical Care |  Tanner Zhang 7/14/2020
SvO2, [units] | Qn | Critical Care |  Tanner Zhang 7/14/2020
White blood cell count, cells 103/uL | Qn |   |Tanner Zhang 7/14/2020 
Absolute neutrophil count (ANC), cells 103/uL | Qn |   |  Tanner Zhang 7/14/2020
Hemoglobin, [units] | Qn |   |  Tanner Zhang 7/14/2020
Platelet count, [units] | Qn |   |  Tanner Zhang 7/14/2020
Blood Type | Qn |   |  Tanner Zhang 7/14/2020
eGFR, (> 60 ml/min/1.73m2) | Qn |   |  
Aspartate aminotransferase | Qn |   |  
Urinalysis | Nom |   | Multiple components
Troponin T > 0.01 | Qn |   |  
Creatine kinase, U/L | Qn |   |  
Brain-type Natriuretic Peptide, pg/mL | Qn |   |  
Hemoglobin A1c, % | Qn |   |  
Serum Sodium, [units] | Qn |   |  
Serum Potassium, [units] | Qn |   |  
Serum Chloride, [units] | Qn |   |  
Serum Bicarbonate, [units] | Qn |   |  
Blood Urea Nitrogen, [units] | Qn |   |  
Serum Creatinine, [units] | Qn |   |  
Serum Glucose, [units] | Qn |   |  
CRP | Qn |   |  
Ferritin | Qn |   |  
D-Dimer | Qn |   |  
IL-6 | Qn |   |  
ALC | Qn |   |  
HR | Qn |   |  
RR | Qn |   |  
Temp | Qn |   |  
SpO₂ | Qn |   |  
SBP | Qn |   |  
DBP | Qn |   |  
GCS | Qn | Critical Care |  
Max severity | Derived |   |  
Anti-infectives | Nom |   |  
Immunomodulation | Value set |   |  
Meds | Value set |   |  
Renal support | Value set |   |  
Transfusion FFP | Nom/Dose |   |  
Transfusion PRBC | Nom/Dose |   |  
Depression | Value set |   |  
  |   |   |  
Heterogeneity metrics (Carlos Saez) |   | Applicable methods |  
Luijkens, 2018 |   | Applicable methods |  
COVID Phenotype |   | Cohort paper | May be time dependent
Geographic distribution? |   |   | LDS vs SH