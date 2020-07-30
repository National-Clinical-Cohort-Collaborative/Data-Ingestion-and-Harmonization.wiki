## N3C Safe Harbor Requirement:

* Zip code is clipped to first 3 digits

* All patient level date fields are shifted by keeping two sets of random +- 180 number. One number is used to shift the time part and the other number is used to shift the date part.  

* This shift is maintained for each subsequent payloads, such that same number is used for the patient initially and thereafter. 

* Time shifts +/-180 minutes from the actual time.

* The time shift should be consistent, but should have a +/-10 "fuzz" factor for each shift within a patient. 

* Date part is shifted +/-180 days after the time shift.  

* The time/date offsets number is stored per patient with the respective N3C ID to be consistently applied in the subsequent payload. 

* Following structure is maintained per n3c person: 

`select person_id,data_partner_id,create_date, `
`trunc((DBMS_RANDOM.VALUE()-0.5)*360,0) as delta_date,`
`trunc((DBMS_RANDOM.VALUE()-0.5)*360,0) as delta_time`
`from n3c_person;`

* Function: fn_shiftdatetime
`create or replace function fn_shiftdatetime `
`(`
  `input_date in date `
`, input_datetime in date  `
`, input_time_varchar in varchar2 `
`, delta_date in number `
`, delta_time in number `
`) `
`return date as `
    `rt_shift_datetime date := '';`
`begin`
    `if length(input_time_varchar) > 0 then`
        `-- step 1: time shift with fuzz for passing string time`
        `rt_shift_datetime := TO_TIMESTAMP(to_char(input_date,'YYYY-MM-DD') || ' ' || input_time_varchar, 'YYYY-MM-DD HH24:MI') `
        `+ delta_time/1440`
        `+ trunc((DBMS_RANDOM.VALUE()-0.5)*20,0)/1440;`
    `elsif length(input_datetime) > 0 then`
        `-- step 1: time shift with fuzz for passing timestamp`
        `rt_shift_datetime := input_datetime`
        `+ delta_time/1440`
        `+ trunc((DBMS_RANDOM.VALUE()-0.5)*20,0)/1440;`
    `else`
        `rt_shift_datetime := input_date;`
    `end if;`
    
    `-- step 2: date shift`
    `rt_shift_datetime := rt_shift_datetime + delta_date;`
    
  `return rt_shift_datetime;`
`end fn_shiftdatetime;`
