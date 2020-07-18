Each submitted data payload zip file should follow the naming convention.
SiteAbbrevName_CDMName_CDMVersion_dateSubmitted.zip

* manifest.csv
* datacount.csv - table_name| row_count
* data conformance query report - data will not load if the data do not conform to the CDM table specifications
* data conformance query, if provided we will run it.
* \datafiles\filec.csv - data files should be placed in the "datafiles" sub-folder. Data files should be pipe delimited. Use all lowercase for filesnames and use the .csv extension.

manifest table specification :
|                |Data Element                          |Type                         |
|----------------|-------------------------------|-----------------------------|
|1|SITE_NAME            |varchar(200)            |
|2          |SITE_ABBREV_NAME            |varchar (20)            |
|3          |CONTACT_NAME|varchar (200)|
|4          |CONTACT_EMAIL|varchar (200)|
|5          |CDM_NAME	|varchar (200)|
|6          |CDM_VERSION	|varchar (20)|
|7          |N3C_PHENOTYPE_YN|varchar (5)|
|8          |N3C_PHENOTYPE_VERSION|numeric|
|9          |RUN_DATE|date|
|10          |UPDATE_DATE|date|
|11          |NEXT_SUBMISSION_DATE|date|

datacount table specification:
|                |Data Element                          |Type                         |
|----------------|-------------------------------|-----------------------------|
|1|table_name            |varchar(50)            |
|2          |row_count            |numeric            |


