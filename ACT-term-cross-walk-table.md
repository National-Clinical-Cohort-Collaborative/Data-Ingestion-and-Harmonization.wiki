### Encounter
| CDM_COLUMN_NAME | SRC_CODE | SRC_DESCRIPTION | TARGET_DOMAIN_ID | TARGET_CONCEPT_ID |
| ------ | ------ | ------ | ------ | ------ | 
|  ADMITTING_SOURCE | OT |  Other |  Meas Value |  45878142  |

### Value Flag
| CDM_COLUMN_NAME | SRC_CODE | SRC_DESCRIPTION | TARGET_DOMAIN_ID | TARGET_CONCEPT_ID |
| ------ | ------ | ------ | ------ | ------ | 
|       CDM_TBL_     |  SRC_CODE     |  SRC_CD_D     |  TARGET_D     |  TARGET_C     |
|       VALUEFLA     |  @            |  novalue      |               |         0     |
|       VALUEFLA     |  <            |  < Below      |               |         0     |
|       VALUEFLA     |  >            |  > Above      |               |         0     |
|       VALUEFLA     |  A            |  Abnormal     |  Meas Val     |  45878745     |
|       VALUEFLA     |  AA           |  AA Very      |               |         0     |
|       VALUEFLA     |  B            |  B Better     |               |         0     |
|       VALUEFLA     |  BORDERLI     |  Borderli     |  Meas Val     |  45880922     |
|       VALUEFLA     |  D            |  D Signif     |               |         0     |
|       VALUEFLA     |  detected     |  detected     |  Meas Val     |  45877985     |
|       VALUEFLA     |  E            |  Equal        |  Meas Val     |   4172703     |
|       VALUEFLA     |  ELEVATED     |  Elevated     |  Meas Val     |   4328749     |
|       VALUEFLA     |  G            |  Greater      |  Meas Val     |   4172704     |
|       VALUEFLA     |  GE           |  Greater      |  Meas Val     |   4171755     |
|       VALUEFLA     |  H            |  High         |  Meas Val     |  45876384     |
|       VALUEFLA     |  HH           |  Critical     |               |  45876384     |
|       VALUEFLA     |  I            |  I Interm     |               |         0     |
|       VALUEFLA     |  inconclu     |  inconclu     |  Meas Val     |  45877990     |
|       VALUEFLA     |  L            |  Low          |  Meas Val     |  45881666     |
|       VALUEFLA     |  LE           |  Less tha     |  Meas Val     |   4171754     |
|       VALUEFLA     |  LL           |  Critical     |               |  45881666     |
|       VALUEFLA     |  MS           |  MS Moder     |               |         0     |
|       VALUEFLA     |  N            |  Normal       |  Meas Val     |  45884153     |
|       VALUEFLA     |  NEG          |  neg          |  Meas Val     |  45878583     |
|       VALUEFLA     |  NEGATIVE     |  Negative     |  Meas Val     |  45878583     |
|       VALUEFLA     |  NI           |  No  Info     |  Meas Val     |         0     |
|       VALUEFLA     |  not dete     |  not dete     |  Meas Val     |  45880296     |
|       VALUEFLA     |  OT           |  Other        |  Meas Val     |         0     |
|       VALUEFLA     |  POS          |  pos          |  Meas Val     |  45884084     |
|       VALUEFLA     |  POSITIVE     |  Positive     |  Meas Val     |  45884084     |
|       VALUEFLA     |  presumpt     |  presumpt     |  Meas Val     |  45878583     |
|       VALUEFLA     |  presumpt     |  presumpt     |  Meas Val     |  36715206     |
|       VALUEFLA     |  R            |  R Resist     |               |         0     |
|       VALUEFLA     |  S            |  S Suscep     |               |         0     |
|       VALUEFLA     |  U            |  unknown      |  Meas Val     |         0     |
|       VALUEFLA     |  UN           |  Unknown      |  Meas Val     |         0     |
|       VALUEFLA     |  UNDETECT     |  Undetect     |  NA           |         0     |
|       VALUEFLA     |  UNDETERM     |  Undeterm     |  Meas Val     |  45880649     |
|       VALUEFLA     |  VS           |  VS Very      |               |         0     |
|       VALUEFLA     |  W            |  W Worse-     |               |         0     |


### TVAL Char
| CDM_COLUMN_NAME | SRC_CODE | SRC_DESCRIPTION | TARGET_DOMAIN_ID | TARGET_CONCEPT_ID |
| ------ | ------ | ------ | ------ | ------ | 
  CDM_TBL_COLUMN_NAME          |   SRC_CODE                 | SRC_CD_DESCRIPTION                                                                 | TARGET_DOMAIN_ID        | TARGET_CONCEPT_ID       |
|  TVAL_CHAR                    |   @                        | novalue                                                                            |                         |                   0     |
|  TVAL_CHAR                    |   <                        | < Below absolute low-off instrument scale                                          | Meas Value Operator     |             4171756     |
|  TVAL_CHAR                    |   >                        | > Above absolute high-off instrument scale                                         | Meas Value Operator     |             4172704     |
|  TVAL_CHAR                    |   A                        | Abnormal                                                                           | Meas Value              |            45878745     |
|  TVAL_CHAR                    |   AA                       | AA Very abnormal (applies to non-numeric units, analogous to panic limits for      |                         |                   0     |
|  TVAL_CHAR                    |   B                        | B Better--use when direction not relevant                                          |                         |                   0     |
|  TVAL_CHAR                    |   BORDERLINE               | Borderline                                                                         | Meas Value              |            45880922     |
|  TVAL_CHAR                    |   D                        | D Significant change down                                                          |                         |                   0     |
|  TVAL_CHAR                    |   detected                 | detected                                                                           | Meas Value              |            45884084     |
|  TVAL_CHAR                    |   E                        | Equal                                                                              | Meas Value Operator     |             4172703     |
|  TVAL_CHAR                    |   ELEVATED                 | Elevated                                                                           | Meas Value              |             4328749     |
|  TVAL_CHAR                    |   G                        | Greater than                                                                       | Meas Value Operator     |             4172704     |
|  TVAL_CHAR                    |   GE                       | Greater than or equal                                                              | Meas Value Operator     |             4171755     |
|  TVAL_CHAR                    |   H                        | High                                                                               | Meas Value              |            45876384     |
|  TVAL_CHAR                    |   HH                       | Critically High                                                                    |                         |            45876384     |
|  TVAL_CHAR                    |   I                        | I Intermediate. Indicates for microbiology susceptibilities only.                  |                         |                   0     |
|  TVAL_CHAR                    |   inconclusive             | inconclusive                                                                       | Meas Value              |            45877990     |
|  TVAL_CHAR                    |   L                        | Low                                                                                | Meas Value              |            45881666     |
|  TVAL_CHAR                    |   LE                       | Less than or equal                                                                 | Meas Value Operator     |             4171754     |
|  TVAL_CHAR                    |   LL                       | Critically Low                                                                     |                         |            45881666     |
|  TVAL_CHAR                    |   MS                       | MS Moderately susceptible. Indicates for microbiology susceptibilities only.       |                         |                   0     |
|  TVAL_CHAR                    |   N                        | Normal                                                                             | Meas Value              |            45884153     |
|  TVAL_CHAR                    |   NEG                      | neg                                                                                | Meas Value              |            45878583     |
|  TVAL_CHAR                    |   NEGATIVE                 | Negative                                                                           | Meas Value              |            45878583     |
|  TVAL_CHAR                    |   NI                       | No  Information                                                                    | Meas Value              |                   0     |
|  TVAL_CHAR                    |   not detected             | not detected                                                                       | Meas Value              |            45878583     |
|  TVAL_CHAR                    |   OT                       | Other                                                                              | Meas Value              |                   0     |
|  TVAL_CHAR                    |   PENDING                  | Pending                                                                            | Meas Value              |             1177297     |
|  TVAL_CHAR                    |   POS                      | pos                                                                                | Meas Value              |            45884084     |
|  TVAL_CHAR                    |   POSITIVE                 | Positive                                                                           | Meas Value              |            45884084     |
|  TVAL_CHAR                    |   presumptive negative     | presumptive negative                                                               | Meas Value              |            45878583     |
|  TVAL_CHAR                    |   presumptive positive     | presumptive positive                                                               | Meas Value              |            45884084     |
|  TVAL_CHAR                    |   R                        | R Resistant. Indicates for microbiology susceptibilities only.                     |                         |                   0     |
|  TVAL_CHAR                    |   S                        | S Susceptible. Indicates for microbiology susceptibilities only.                   |                         |                   0     |
|  TVAL_CHAR                    |   U                        | unknown                                                                            | Meas Value              |            45877986     |
|  TVAL_CHAR                    |   UN                       | Unknown                                                                            | Meas Value              |                   0     |
|  TVAL_CHAR                    |   UNDETECTABLE             | Undetectable                                                                       | NA                      |                   0     |
|  TVAL_CHAR                    |   UNDETERMINED             | Undetermined                                                                       | Meas Value              |            45880649     |
|  TVAL_CHAR                    |   VS                       | VS Very susceptible. Indicates for microbiology susceptibilities only              |                         |                   0     |
|  TVAL_CHAR                    |   W                        | W Worse--use when direction not relevant                                           |                         |                   0     |


### Language
| CDM_COLUMN_NAME | SRC_CODE | SRC_DESCRIPTION | TARGET_DOMAIN_ID | TARGET_CONCEPT_ID |
| ------ | ------ | ------ | ------ | ------ | 
|  ADMITTING_SOURCE | OT |  Other |  Meas Value |  45878142  |

### Units
| CDM_COLUMN_NAME | SRC_CODE | SRC_DESCRIPTION | TARGET_DOMAIN_ID | TARGET_CONCEPT_ID |
| ------ | ------ | ------ | ------ | ------ | 
|  ADMITTING_SOURCE | OT |  Other |  Meas Value |  45878142  |