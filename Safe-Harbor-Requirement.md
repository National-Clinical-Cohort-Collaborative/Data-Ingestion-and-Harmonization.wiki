## N3C Safe Harbor Requirement:

* Zip code is clipped to first 3 digits

* All patient level date fields are shifted by keeping two sets of random +- 180 number. One number is used to shift the time part and the other number is used to shift the date part.  

* This shift is maintained for each subsequent payloads, such that same number is used for the patient initially and thereafter. 

* Time shifts +/-180 minutes from the actual time.

* The time shift should be consistent, but should have a +/-10 "fuzz" factor for each shift within a patient. 

* Date part is shifted +/-180 days after the time shift.  

* The time/date offsets number is stored per patient with the respective N3C ID to be consistently applied in the subsequent payload. 

* Following structure is maintained per n3c person: 

| Column              | DataType           |
| ------------------- | ------------------ |
| N3CDS_DOMAIN_MAP_ID | NUMBER(18,0)       |
| DATA_PARTNER_ID     | NUMBER(38,0)       |
| PERSON_SOURCE_ID    | VARCHAR2(200 BYTE) |
| DELTA_DATE          |  NUMBER                  |
| DELTA_TIME          | NUMBER |
| INSERT_DATETIME     | DATE                   |

`select `
`person_id,`
`data_partner_id,`
`person_source_id,`
`trunc((DBMS_RANDOM.VALUE()-0.5)*360,0) as delta_date,`
`trunc((DBMS_RANDOM.VALUE()-0.5)*360,0) as delta_time,`
`sysdate as insert_datetime`
`from n3c_person;`

