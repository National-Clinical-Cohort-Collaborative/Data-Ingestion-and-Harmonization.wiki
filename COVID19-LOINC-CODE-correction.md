# LOINC CODE FIX

It uses the covid19 testnorm tool developed by UTexas Health to correct LOINC code in native PCORNET CDM submitted to N3C.

## Prerequisite:

  * Python 3.6 and up
  * Local Oracle libraries or client

## Installation:   

Install the required python packages using

  pip install -r requirements.txt

Update loinc_update.py. Put the correct username and password and make sure the
table names and oracle connection string is correct. 

## Usage:

  python loinc_update.py <manifest_id> <data_partner_id>


## utilizing this tool we have corrected the following list of lab text with LOINC codes
raw_lab_name | new_lab_loinc 
-- | -- 
SARS-CoV-2| NAA	94309-2
Abbott SARS-CoV-2 Ab, IgG |	94563-4
SARS-CoV-2 Specimen Source |	94309-2
SARS-CoV-2 RNA PCR	| 94309-2
SARS-CoV-2 Antibodies	|94762-2
COVID-19 Send Out Result |	94309-2
COVID-19	| 94309-2
SARS-CoV-2 Antibody, IgA |	94562-6
SARS-CoV-2 Antibody, IgM |	94564-2