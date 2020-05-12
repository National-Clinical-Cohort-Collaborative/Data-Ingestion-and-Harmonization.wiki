Each submitted data payload zip file should follow the naming convention.
SiteAbbrevName_CDMName_CDMVersion_dateSubmitted.zip

* manifest.csv
* datacount.csv - table_name| row_count
* data conformance query report - data will not load if the data do not conform to the CDM table specifications
* data conformance query
* \datafiles - data files should be placed in the "datafiles" sub-folder

manifest table specification :
* Data Element	Type
* SITE_NAME	varchar(200)
* SITE_ABBREV_NAME	varchar (20)
* CONTACT_NAME	varchar (200)
* CONTACT_EMAIL	varchar (200)
* CDM_NAME	varchar (200)
* CDM_VERSION	varchar (20)
* N3C_PHENOTYPE_YN	varchar (5)
* N3C_PHENOTYPE_VERSION	numeric 
* RUN_DATE	date
* UPDATE_DATE	date
* NEXT_SUBMISSION_DATE	date
* dataStatus varchar(200) - internal use
* data_partner_id numeric - internal use

datacount table specification
* table_name varchar(50)
* row_count numeric


