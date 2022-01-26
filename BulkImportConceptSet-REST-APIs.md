# Externally curated and defined Concept Set can be imported into the N3C Enclave using the following REST APIs
## Concept set is created by POST request. Concept set consists of concept set container, concept set version, concept set code system expression items
* Endpoint:  https:unite.nih.gov/actions
* header should contain the authentication bearer token
* Specify the “actionTypeRid”: in the data along with all of its parameters
* POST request to create the concept set container, concept set version, concept set expression items

### CreateNewConceptSetContainer parameters
* Concept Set Name: Enter a descriptive name for this Concept Set. This name must be unique and cannot be changed so choose carefully.
* Intention: Select the intended scope of the of Concept Set (Broad, Narrow, Mixed) then type in a short description of the scope of what the Concept Set represents e.g., “Broad - Asthma diagnoses that are primary and wide range of severity.”
Broad: A Concept Set that is as inclusive as possible, e.g., all systemic steroids.
Narrow: A Concept Set very specific, eg., arterial labs.
Mixed: Between Broad and Narrow
Other: e.g., “based on CPT coding”
* Assigned Informatician: Specify the informatician (or data liaison) for the Concept Set. This field is optional and can be edited later.
* Assigned SME: Specify the subject matter expert for the Concept Set. This field is optional and can be edited later.
* Research Project: Select the research project the Concept Set is initially being created for.
* Example of data
`data = {
    "actionTypeRid": "ri.actions.main.action-type.ef6f89de-d5e3-450c-91ea-17132c8636ae",
    "parameters": {
        "params": {
            "ri.actions.main.parameter.1b5cd6e9-b220-4551-b97d-245b9fa86807":
            {
                "type": "string",
                "string": "<concept name i.e. [VSAC BulkImport - Test] concept name goes here>"
            },
            "ri.actions.main.parameter.9e33b4d9-c7eb-4f27-81cd-152cc89f334b": {
                "type": "string",
                "string": "<intention text value goes here>"
            },
            "ri.actions.main.parameter.28448734-2b6c-41e7-94aa-9f0d2ac1936f": {
                "type": "string",
                "string": "<assigned informatician i.e.>"
            },
            "ri.actions.main.parameter.f04fd21f-4c97-4640-84e3-f7ecff9d1018": {
                "type": "string",
                "string": "<assigned sme>"
            },
            "ri.actions.main.parameter.2b3e7cd9-6704-40a0-9383-b6c734032eb3": {
                "type": "string",
                "string": "<status value set to>Under Construction"
            },
            "ri.actions.main.parameter.02dbf67e-0acc-43bf-a0a9-cc8d1007771b": {
                "type": "string",
                "string": "<stage value set to>Awaiting Edition"
            },
            "ri.actions.main.parameter.a3eace19-c42d-4ff5-aa63-b515f3f79bdd": {
                "type": "object",
                "object": "[RP-4A9E27]"
            },
        }
        }
}
`
### CreateNewDraftVersion parameters
* While creating a new concept set, the version will be always the first version. 
* concept set container (object) 
* current max version number (integer) 
* version to start with (object) 
* update message (string) 
* intention (string) : this text is build from VSAC 
* limitations (string) : limitation of this concept set
* provenance (string) : this text is generated from the concept set value set authoritative source
* intended research project (object): set to Data Ingest & Harmonization research project id RP-4A9E27
* domain team (object) : 

### CreateCodeSystemExpressionItem parameters
* Most of the externally curated and defined concept set expressions are defined in ICD10CM, ICD10PCS, LOINC, RxNorm, SNOMEDCT and other value set terminology terms. This API will allow to add the concept set expression items using the non-standard OMOP vocabulary. 