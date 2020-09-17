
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
|  CDM_TBL_COLUMN_NAME          |   SRC_CODE                | SRC_CD_DESCRIPTION       | TARGET_DOMAIN_ID       | TARGET_CONCEPT_ID       |
|  LANGUAGE_CD                  |   ALBANIAN                | ALBANIAN                 | Observation            |             4233048     |
|  LANGUAGE_CD                  |   AMER SIGN LANG          | AMER SIGN LANG           | Observation            |                   0     |
|  LANGUAGE_CD                  |   ARABIC                  | ARABIC                   | Observation            |             4153313     |
|  LANGUAGE_CD                  |   ARMENIAN                | ARMENIAN                 | Observation            |            44782878     |
|  LANGUAGE_CD                  |   BENGALI                 | BENGALI                  | Observation            |             4153314     |
|  LANGUAGE_CD                  |   BOSNIAN                 | BOSNIAN                  | Observation            |            46287222     |
|  LANGUAGE_CD                  |   BURMESE                 | BURMESE                  | Observation            |            44782882     |
|  LANGUAGE_CD                  |   CAMBODIAN               | CAMBODIAN                | Observation            |                   0     |
|  LANGUAGE_CD                  |   CHINESE                 | CHINESE                  | Observation            |            46285401     |
|  LANGUAGE_CD                  |   CHINESE MANDARI         | CHINESE MANDARI          | Observation            |                   0     |
|  LANGUAGE_CD                  |   DUTCH                   | DUTCH                    | Observation            |             4235407     |
|  LANGUAGE_CD                  |   ENGLISH                 | ENGLISH                  | Observation            |             4151757     |
|  LANGUAGE_CD                  |   ETHIOPIAN               | ETHIOPIAN                | Observation            |             4248656     |
|  LANGUAGE_CD                  |   FARSI                   | FARSI                    | Observation            |             4191849     |
|  LANGUAGE_CD                  |   FILIPINO                | FILIPINO                 | Observation            |            44802637     |
|  LANGUAGE_CD                  |   FRENCH                  | FRENCH                   | Observation            |             4153317     |
|  LANGUAGE_CD                  |   GERMAN                  | GERMAN                   | Observation            |             4253310     |
|  LANGUAGE_CD                  |   HAITIAN CREOLE          | HAITIAN CREOLE           | Observation            |            46287224     |
|  LANGUAGE_CD                  |   HINDE (INDIA)           | HINDE (INDIA)            | Observation            |                   0     |
|  LANGUAGE_CD                  |   INDIAN                  | INDIAN                   | Observation            |                   0     |
|  LANGUAGE_CD                  |   ITALIAN                 | ITALIAN                  | Observation            |             4233047     |
|  LANGUAGE_CD                  |   JAPANESE                | JAPANESE                 | Observation            |             4236302     |
|  LANGUAGE_CD                  |   KINYARWANDA             | KINYARWANDA              | Observation            |                   0     |
|  LANGUAGE_CD                  |   KOREAN                  | KOREAN                   | Observation            |             4250124     |
|  LANGUAGE_CD                  |   LINGALA                 | LINGALA                  | Observation            |             4256746     |
|  LANGUAGE_CD                  |   MANDARIN                | MANDARIN                 | Observation            |             4153318     |
|  LANGUAGE_CD                  |   MEXICO                  | MEXICO                   | Observation            |                   0     |
|  LANGUAGE_CD                  |   NEPALI                  | NEPALI                   | Observation            |            44784513     |
|  LANGUAGE_CD                  |   OTHER                   | OTHER                    | Observation            |                   0     |
|  LANGUAGE_CD                  |   PAMPANGO                | PAMPANGO                 | Observation            |                   0     |
|  LANGUAGE_CD                  |   PORTUGUESE              | PORTUGUESE               | Observation            |             4152251     |
|  LANGUAGE_CD                  |   PUNJABI                 | PUNJABI                  | Observation            |             4154083     |
|  LANGUAGE_CD                  |   ROMANIAN                | ROMANIAN                 | Observation            |            44784514     |
|  LANGUAGE_CD                  |   RUSSIAN                 | RUSSIAN                  | Observation            |             4151758     |
|  LANGUAGE_CD                  |   SERBO-CROATIAN          | SERBO-CROATIAN           | Observation            |            45491693     |
|  LANGUAGE_CD                  |   SPANISH                 | SPANISH                  | Observation            |             4152252     |
|  LANGUAGE_CD                  |   SWAHILI                 | SWAHILI                  | Observation            |             4152253     |
|  LANGUAGE_CD                  |   THAI                    | THAI                     | Observation            |                   0     |
|  LANGUAGE_CD                  |   UBU                     | UBU                      | Observation            |                   0     |
|  LANGUAGE_CD                  |   UKRAINIAN               | UKRAINIAN                | Observation            |             4233053     |
|  LANGUAGE_CD                  |   UNKNOWN/NOT AVA         | UNKNOWN/NOT AVA          | Observation            |                   0     |
|  LANGUAGE_CD                  |   VIETNAMESE              | VIETNAMESE               | Observation            |             4236304     |


### Units
| CDM_COLUMN_NAME | SRC_CODE | SRC_DESCRIPTION | TARGET_DOMAIN_ID | TARGET_CONCEPT_ID |
| ------ | ------ | ------ | ------ | ------ | 
|  CDM_TBL_COLUMN_NAME          |   SRC_CODE                | SRC_CD_DESCRIPTION                                                       | TARGET_DOMAIN_ID       | TARGET_CONCEPT_ID       |
|  UNITS_CD                     |   %                       | percent                                                                  | Unit                   |                8554     |
|  UNITS_CD                     |   %{abnormal}             | percent abnormal                                                         | Unit                   |                9216     |
|  UNITS_CD                     |   %{activity}             | percent activity                                                         | Unit                   |                8687     |
|  UNITS_CD                     |   %{aggregation}          | percent aggregation                                                      | -                      |                   0     |
|  UNITS_CD                     |   %{at_60_min}            | percent at 60 minute                                                     | Unit                   |                8800     |
|  UNITS_CD                     |   %{bacteria}             | percent of bacteria                                                      | Unit                   |                9227     |
|  UNITS_CD                     |   %{basal_activity}       | percent basal activity                                                   | Unit                   |                9217     |
|  UNITS_CD                     |   %{baseline}             | percent of baseline                                                      | Unit                   |                8688     |
|  UNITS_CD                     |   %{binding}              | percent binding                                                          | Unit                   |                9218     |
|  UNITS_CD                     |   %{blockade}             | percent blockade                                                         | Unit                   |                9219     |
|  UNITS_CD                     |   %{blocked}              | percent blocked                                                          | -                      |                   0     |
|  UNITS_CD                     |   %{bound}                | percent bound                                                            | Unit                   |                9220     |
|  UNITS_CD                     |   %{breakdown}            | percent breakdown                                                        | -                      |                   0     |
|  UNITS_CD                     |   %{cells}                | percent of cells                                                         | -                      |                   0     |
|  UNITS_CD                     |   %{deficient}            | percent deficient                                                        | -                      |                   0     |
|  UNITS_CD                     |   %{dose}                 | percent dose                                                             | -                      |                   0     |
|  UNITS_CD                     |   %{excretion}            | percent excretion                                                        | Unit                   |                9223     |
|  UNITS_CD                     |   %{Hb}                   | percent hemoglobin                                                       | Unit                   |                8737     |
|  UNITS_CD                     |   %{hemolysis}            | percent hemolysis                                                        | Unit                   |                9226     |
|  UNITS_CD                     |   %{index}                | percent index                                                            | -                      |                   0     |
|  UNITS_CD                     |   %{inhibition}           | percent inhibition                                                       | Unit                   |                8738     |
|  UNITS_CD                     |   %{loss_AChR}            | percent  loss of acetylcholine receptor                                  | -                      |                   0     |
|  UNITS_CD                     |   %{loss}                 | percent loss                                                             | -                      |                   0     |
|  UNITS_CD                     |   %{lysis}                | percent lysis                                                            | Unit                   |                9226     |
|  UNITS_CD                     |   %{normal}               | percent normal                                                           | Unit                   |                8648     |
|  UNITS_CD                     |   %{penetration}          | percent  penetration                                                     | -                      |                   0     |
|  UNITS_CD                     |   %{pooled_plasma}        | percent normal pooled plasma                                             | Unit                   |                9681     |
|  UNITS_CD                     |   %{positive}             | percent positive                                                         | Unit                   |                9231     |
|  UNITS_CD                     |   %{RBCs}                 | percent of red blood cells                                               | -                      |                   0     |
|  UNITS_CD                     |   %{reactive}             | percent reactive                                                         | -                      |                   0     |
|  UNITS_CD                     |   %{recovery}             | percent recovery                                                         | -                      |                   0     |
|  UNITS_CD                     |   %{reference}            | percent reference                                                        | -                      |                   0     |
|  UNITS_CD                     |   %{relative}             | relative percent                                                         | -                      |                   0     |
|  UNITS_CD                     |   %{residual}             | percent residual                                                         | -                      |                   0     |
|  UNITS_CD                     |   %{saturation}           | percent saturation                                                       | Unit                   |                8728     |
|  UNITS_CD                     |   %{total}                | percent total                                                            | Unit                   |                8632     |
|  UNITS_CD                     |   %{uptake}               | percent uptake                                                           | Unit                   |                8649     |
|  UNITS_CD                     |   %{viable}               | percent viable                                                           | -                      |                   0     |
|  UNITS_CD                     |   %{vol}                  | percent by volume                                                        | Unit                   |                9234     |
|  UNITS_CD                     |   %{WBCs}                 | percent of white blood cells                                             | Unit                   |                9229     |
|  UNITS_CD                     |   /(12.h)                 | per twelve hour                                                          | -                      |                   0     |
|  UNITS_CD                     |   /[arb'U]                | per arbitrary unit                                                       | Unit                   |                9235     |
|  UNITS_CD                     |   /[HPF]                  | per high power field                                                     | Unit                   |                8786     |
|  UNITS_CD                     |   /[IU]                   | per international unit                                                   | Unit                   |                8718     |
|  UNITS_CD                     |   /[IU]/mL                | per international unit per milliliter                                    | Unit                   |                8985     |
|  UNITS_CD                     |   /[LPF]                  | per low power field                                                      | Unit                   |                8765     |
|  UNITS_CD                     |   /{entity}               | per entity                                                               | Unit                   |                9236     |
|  UNITS_CD                     |   /{OIF}                  | per oil immersion field                                                  | -                      |                   0     |
|  UNITS_CD                     |   /10*10                  | per 10 billion                                                           | Unit                   |                9238     |
|  UNITS_CD                     |   /10*12                  | per trillion                                                             | Unit                   |                9239     |
|  UNITS_CD                     |   /10*12{RBCs}            | per trillion red blood cells                                             | Unit                   |                9240     |
|  UNITS_CD                     |   /10*3                   | per thousand                                                             | Unit                   |                8566     |
|  UNITS_CD                     |   /10*3{RBCs}             | per thousand red blood cells                                             | Unit                   |            44777576     |
|  UNITS_CD                     |   /10*4{RBCs}             | per 10 thousand red blood cells                                          | Unit                   |            44777576     |
|  UNITS_CD                     |   /10*6                   | per million                                                              | Unit                   |                9241     |
|  UNITS_CD                     |   /10*9                   | per billion                                                              | Unit                   |                9242     |
|  UNITS_CD                     |   /100                    | per 100                                                                  | Unit                   |                9243     |
|  UNITS_CD                     |   /100{cells}             | per 100 cells                                                            | Unit                   |                8783     |
|  UNITS_CD                     |   /100{neutrophils}       | per 100 neutrophils                                                      | -                      |                   0     |
|  UNITS_CD                     |   /100{spermatozoa}       | per 100 spermatozoa                                                      | Unit                   |                9244     |
|  UNITS_CD                     |   /100{WBCs}              | per 100 white blood cells                                                | Unit                   |                9032     |
|  UNITS_CD                     |   /a                      | per year                                                                 | Unit                   |            44777560     |
|  UNITS_CD                     |   /cm[H2O]                | per centimeter of water                                                  | Unit                   |                9547     |
|  UNITS_CD                     |   /d                      | per day                                                                  | -                      |                   0     |
|  UNITS_CD                     |   /dL                     | per deciliter                                                            | Unit                   |                9245     |
|  UNITS_CD                     |   /g                      | per gram                                                                 | Unit                   |                9246     |
|  UNITS_CD                     |   /g{creat}               | per gram of creatinine                                                   | Unit                   |                9247     |
|  UNITS_CD                     |   /g{Hb}                  | per gram of hemoglobin                                                   | Unit                   |                9248     |
|  UNITS_CD                     |   /g{tot_nit}             | per gram of total nitrogen                                               | Unit                   |                9249     |
|  UNITS_CD                     |   /g{tot_prot}            | per gram of total protein                                                | Unit                   |                9250     |
|  UNITS_CD                     |   /g{wet_tis}             | per gram of wet tissue                                                   | Unit                   |                9251     |
|  UNITS_CD                     |   /h                      | per hour                                                                 | Unit                   |            44777557     |
|  UNITS_CD                     |   /kg                     | per kilogram                                                             | Unit                   |                9252     |
|  UNITS_CD                     |   /kg{body_wt}            | per kilogram of body weight                                              | Unit                   |                9253     |
|  UNITS_CD                     |   /L                      | per liter                                                                | Unit                   |                9254     |
|  UNITS_CD                     |   /m2                     | per square meter                                                         | Unit                   |                9255     |
|  UNITS_CD                     |   /m3                     | per cubic meter                                                          | Unit                   |            44777558     |
|  UNITS_CD                     |   /mg                     | per milligram                                                            | Unit                   |                9256     |
|  UNITS_CD                     |   /min                    | per minute                                                               | Unit                   |                8541     |
|  UNITS_CD                     |   /mL                     | per milliliter                                                           | Unit                   |                9257     |
|  UNITS_CD                     |   /mm                     | per millimeter                                                           | Unit                   |                8588     |
|  UNITS_CD                     |   /mmol{creat}            | per millimole of creatinine                                              | Unit                   |            44777619     |
|  UNITS_CD                     |   /mo                     | per month                                                                | Unit                   |            44777658     |
|  UNITS_CD                     |   /s                      | per second                                                               | Unit                   |            44777659     |
|  UNITS_CD                     |   /U                      | per enzyme unit                                                          | -                      |                   0     |
|  UNITS_CD                     |   /uL                     | per microliter                                                           | Unit                   |                8647     |
|  UNITS_CD                     |   /wk                     | per week                                                                 | Unit                   |            44777559     |
|  UNITS_CD                     |   [APL'U]                 | IgA anticardiolipin unit**                                               | Unit                   |                9099     |
|  UNITS_CD                     |   [APL'U]/mL              | IgA anticardiolipin unit per milliliter**                                | Unit                   |                9156     |
|  UNITS_CD                     |   [arb'U]                 | arbitrary unit                                                           | Unit                   |                9260     |
|  UNITS_CD                     |   [arb'U]/mL              | arbitrary unit per milliliter                                            | Unit                   |                8980     |
|  UNITS_CD                     |   [AU]                    | allergy unit                                                             | -                      |                   0     |
|  UNITS_CD                     |   [bdsk'U]                | Bodansky unit                                                            | Unit                   |                9262     |
|  UNITS_CD                     |   [beth'U]                | Bethesda unit                                                            | Unit                   |                9161     |
|  UNITS_CD                     |   [CFU]                   | colony forming unit                                                      | Unit                   |                9278     |
|  UNITS_CD                     |   [CFU]/L                 | colony forming unit per liter                                            | Unit                   |                9423     |
|  UNITS_CD                     |   [CFU]/mL                | colony forming unit per milliliter                                       | Unit                   |                9423     |
|  UNITS_CD                     |   [Ch]                    | French (catheter gauge)                                                  | Unit                   |                9279     |
|  UNITS_CD                     |   [cin_i]                 | cubic inch (international)                                               | Unit                   |                9283     |
|  UNITS_CD                     |   [degF]                  | degree Fahrenheit                                                        | Unit                   |                9289     |
|  UNITS_CD                     |   [dr_av]                 | dram  (US and British)                                                   | Unit                   |                9295     |
|  UNITS_CD                     |   [drp]                   | drop (1/12 milliliter)                                                   | Unit                   |                9296     |
|  UNITS_CD                     |   [foz_us]                | fluid ounce (US)                                                         | Unit                   |                9304     |
|  UNITS_CD                     |   [ft_i]                  | foot (international)                                                     | Unit                   |                9306     |
|  UNITS_CD                     |   [gal_us]                | gallon (US)                                                              | Unit                   |                9515     |
|  UNITS_CD                     |   [GPL'U]                 | IgG anticardiolipin unit**                                               | Unit                   |                9100     |
|  UNITS_CD                     |   [GPL'U]/mL              | IgG anticardiolipin unit per milliliter**                                | Unit                   |                9157     |
|  UNITS_CD                     |   [HPF]                   | high power field                                                         | Unit                   |                8786     |
|  UNITS_CD                     |   [in_i]                  | inch (international)                                                     | Unit                   |                9327     |
|  UNITS_CD                     |   [in_i'H2O]              | inch (international) of water                                            | Unit                   |                9328     |
|  UNITS_CD                     |   [IU]                    | international unit                                                       | Unit                   |                8718     |
|  UNITS_CD                     |   [IU]/(2.h)              | international unit per 2 hour                                            | Unit                   |                9687     |
|  UNITS_CD                     |   [IU]/(24.h)             | international unit per 24 hour                                           | Unit                   |            44777564     |
|  UNITS_CD                     |   [IU]/10*9{RBCs}         | international unit per billion red blood cells                           | Unit                   |                9031     |
|  UNITS_CD                     |   [IU]/d                  | international unit per day                                               | Unit                   |                8923     |
|  UNITS_CD                     |   [IU]/dL                 | international unit per deciliter                                         | Unit                   |                9332     |
|  UNITS_CD                     |   [IU]/g                  | international unit per gram                                              | Unit                   |                9333     |
|  UNITS_CD                     |   [IU]/g{Hb}              | international unit per gram of hemoglobin                                | Unit                   |                9334     |
|  UNITS_CD                     |   [IU]/h                  | international unit per hour                                              | Unit                   |                9687     |
|  UNITS_CD                     |   [IU]/kg                 | international unit per kilogram                                          | Unit                   |                9335     |
|  UNITS_CD                     |   [IU]/kg/d               | international unit per kilogram per day                                  | Unit                   |                9335     |
|  UNITS_CD                     |   [IU]/kg/h               | international unit per kilogram per hour                                 | Unit                   |                9335     |
|  UNITS_CD                     |   [IU]/L                  | international unit per liter                                             | Unit                   |                8923     |
|  UNITS_CD                     |   [IU]/L{37Cel}           | international unit per liter at 37 degrees Celsius                       | Unit                   |                8923     |
|  UNITS_CD                     |   [IU]/mg{creat}          | international unit per milligram of creatinine                           | Unit                   |            45891019     |
|  UNITS_CD                     |   [IU]/min                | international unit per minute                                            | Unit                   |                8923     |
|  UNITS_CD                     |   [IU]/mL                 | international unit per milliliter                                        | Unit                   |                8985     |
|  UNITS_CD                     |   [ka'U]                  | King Armstrong unit                                                      | Unit                   |                9339     |
|  UNITS_CD                     |   [knk'U]                 | Kunkel unit                                                              | Unit                   |                9342     |
|  UNITS_CD                     |   [lb_av]                 | pound (US and British)                                                   | Unit                   |                8739     |
|  UNITS_CD                     |   [LPF]                   | low power field                                                          | Unit                   |                8765     |
|  UNITS_CD                     |   [mclg'U]                | Maclagan unit                                                            | Unit                   |                9358     |
|  UNITS_CD                     |   [mi_i]                  | mile (international)                                                     | Unit                   |                9362     |
|  UNITS_CD                     |   [MPL'U]                 | IgM anticardiolipin unit**                                               | Unit                   |                9101     |
|  UNITS_CD                     |   [MPL'U]/mL              | IgM anticardiolipin unit per milliliter**                                | Unit                   |                9158     |
|  UNITS_CD                     |   [oz_av]                 | ounce (US and British)                                                   | Unit                   |                9373     |
|  UNITS_CD                     |   [oz_tr]                 | Troy ounce                                                               | Unit                   |                9374     |
|  UNITS_CD                     |   [pH]                    | pH                                                                       | Unit                   |                8482     |
|  UNITS_CD                     |   [ppb]                   | part per billion                                                         | Unit                   |                8703     |
|  UNITS_CD                     |   [ppm]                   | part per million                                                         | Unit                   |                9387     |
|  UNITS_CD                     |   [ppm]{v/v}              | part per million in volume per volume                                    | Unit                   |                9241     |
|  UNITS_CD                     |   [ppth]                  | part per thousand                                                        | Unit                   |                9154     |
|  UNITS_CD                     |   [pptr]                  | part per trillion                                                        | Unit                   |                9155     |
|  UNITS_CD                     |   [psi]                   | pound per square inch                                                    | Unit                   |                9389     |
|  UNITS_CD                     |   [pt_us]                 | pint (US)                                                                | Unit                   |                9391     |
|  UNITS_CD                     |   [qt_us]                 | quart (US)                                                               | Unit                   |                9394     |
|  UNITS_CD                     |   [sft_i]                 | square foot (international)                                              | Unit                   |                9403     |
|  UNITS_CD                     |   [sin_i]                 | square inch (international)                                              | Unit                   |                9404     |
|  UNITS_CD                     |   [syd_i]                 | square yard (international)                                              | Unit                   |                9411     |
|  UNITS_CD                     |   [tbs_us]                | tablespoon (US)                                                          | Unit                   |                9412     |
|  UNITS_CD                     |   [tb'U]                  | tuberculin unit                                                          | Unit                   |                9413     |
|  UNITS_CD                     |   [todd'U]                | Todd unit                                                                | Unit                   |                9415     |
|  UNITS_CD                     |   [tsp_us]                | teaspoon (US)                                                            | Unit                   |                9416     |
|  UNITS_CD                     |   [yd_i]                  | yard (international)                                                     | Unit                   |                9420     |
|  UNITS_CD                     |   {#}                     | number                                                                   | -                      |                   0     |
|  UNITS_CD                     |   {#}/[HPF]               | number per high power field                                              | Unit                   |                8786     |
|  UNITS_CD                     |   {#}/[LPF]               | number per low power field                                               | Unit                   |                8765     |
|  UNITS_CD                     |   {#}/{platelet}          | molecule per platelet                                                    | -                      |                   0     |
|  UNITS_CD                     |   {#}/L                   | number per liter                                                         | Unit                   |            44777604     |
|  UNITS_CD                     |   {#}/min                 | number per minute                                                        | -                      |                   0     |
|  UNITS_CD                     |   {#}/mL                  | number per milliliter                                                    | Unit                   |            45891033     |
|  UNITS_CD                     |   {#}/uL                  | number per microliter                                                    | Unit                   |                8647     |
|  UNITS_CD                     |   {absorbance}            | absorbance                                                               | -                      |                   0     |
|  UNITS_CD                     |   {activity}              | activity                                                                 | -                      |                   0     |
|  UNITS_CD                     |   {AHF'U}                 | American Hospital Formulary unit                                         | -                      |                   0     |
|  UNITS_CD                     |   {APS'U}                 | IgA antiphosphatidylserine unit                                          | -                      |                   0     |
|  UNITS_CD                     |   {ARU}                   | aspirin response unit                                                    | -                      |                   0     |
|  UNITS_CD                     |   {beats}/min             | heart beats per minute                                                   | -                      |                   0     |
|  UNITS_CD                     |   {binding_index}         | binding index                                                            | -                      |                   0     |
|  UNITS_CD                     |   {CAE'U}                 | complement activity enzyme unit                                          | Unit                   |                8998     |
|  UNITS_CD                     |   {CAG_repeats}           | CAG trinucleotide repeats                                                | -                      |                   0     |
|  UNITS_CD                     |   {cells}                 | cells                                                                    | Unit                   |            45744812     |
|  UNITS_CD                     |   {cells}/[HPF]           | cells per high power field                                               | Unit                   |                8889     |
|  UNITS_CD                     |   {cells}/uL              | cells per microliter                                                     | Unit                   |                8784     |
|  UNITS_CD                     |   {CH100'U}               | complement CH100 unit                                                    | -                      |                   0     |
|  UNITS_CD                     |   {clock_time}            | clock time e.g 12:30PM                                                   | -                      |                   0     |
|  UNITS_CD                     |   {copies}                | copies                                                                   | Unit                   |            44777570     |
|  UNITS_CD                     |   {copies}/mL             | copies per milliliter                                                    | Unit                   |                8799     |
|  UNITS_CD                     |   {copies}/ug             | copies per microgram                                                     | Unit                   |                9655     |
|  UNITS_CD                     |   {count}                 | count                                                                    | -                      |                   0     |
|  UNITS_CD                     |   {CPM}                   | counts per minute                                                        | Unit                   |                8483     |
|  UNITS_CD                     |   {CPM}/10*3{cell}        | counts per minute per thousand cells                                     | Unit                   |                8483     |
|  UNITS_CD                     |   {delta_OD}              | change in (delta) optical density                                        | -                      |                   0     |
|  UNITS_CD                     |   {dilution}              | dilution                                                                 | -                      |                   0     |
|  UNITS_CD                     |   {Ehrlich'U}             | Ehrlich unit                                                             | Unit                   |                8480     |
|  UNITS_CD                     |   {Ehrlich'U}/(2.h)       | Ehrlich unit per 2 hour                                                  | Unit                   |                8480     |
|  UNITS_CD                     |   {Ehrlich'U}/100.g       | Ehrlich unit per 100 gram                                                | Unit                   |                9425     |
|  UNITS_CD                     |   {Ehrlich'U}/d           | Ehrlich unit per day                                                     | Unit                   |                8829     |
|  UNITS_CD                     |   {Ehrlich'U}/dL          | Ehrlich unit per deciliter                                               | Unit                   |                8829     |
|  UNITS_CD                     |   {EIA_index}             | EIA index                                                                | -                      |                   0     |
|  UNITS_CD                     |   {EIA_titer}             | EIA titer                                                                | -                      |                   0     |
|  UNITS_CD                     |   {EIA'U}                 | EIA unit                                                                 | Unit                   |                8556     |
|  UNITS_CD                     |   {EIA'U}/U               | EIA unit per enzyme unit                                                 | Unit                   |                8556     |
|  UNITS_CD                     |   {ELISA'U}               | ELISA unit                                                               | Unit                   |                8600     |
|  UNITS_CD                     |   {EV}                    | EIA value                                                                | -                      |                   0     |
|  UNITS_CD                     |   {FIU}                   | fluorescent intensity unit                                               | Unit                   |            44777563     |
|  UNITS_CD                     |   {fraction}              | fraction                                                                 | -                      |                   0     |
|  UNITS_CD                     |   {GAA_repeats}           | GAA trinucleotide repeats                                                | -                      |                   0     |
|  UNITS_CD                     |   {genomes}/mL            | genomes per milliliter                                                   | Unit                   |                9257     |
|  UNITS_CD                     |   {Globules}/[HPF]        | globules (drops)  per high power field                                   | Unit                   |                8786     |
|  UNITS_CD                     |   {GPS'U}                 | IgG antiphosphatidylserine unit                                          | -                      |                   0     |
|  UNITS_CD                     |   {HA_titer}              | influenza hemagglutination titer                                         | -                      |                   0     |
|  UNITS_CD                     |   {IFA_index}             | immunofluorescence assay index                                           | -                      |                   0     |
|  UNITS_CD                     |   {IFA_titer}             | Immunofluorescence assay titer                                           | -                      |                   0     |
|  UNITS_CD                     |   {ImmuneComplex'U}       | immune complex unit                                                      | -                      |                   0     |
|  UNITS_CD                     |   {index_val}             | index value                                                              | Unit                   |            44777565     |
|  UNITS_CD                     |   {INR}                   | international normalized ratio                                           | -                      |                   0     |
|  UNITS_CD                     |   {ISR}                   | immune status ratio                                                      | Unit                   |                8488     |
|  UNITS_CD                     |   {JDF'U}                 | Juvenile Diabetes Foundation unit                                        | Unit                   |                8560     |
|  UNITS_CD                     |   {JDF'U}/L               | Juvenile Diabetes Foundation unit per liter                              | Unit                   |                8560     |
|  UNITS_CD                     |   {KCT'U}                 | kaolin clotting time                                                     | -                      |                   0     |
|  UNITS_CD                     |   {KRONU'U}/mL            | Kronus unit per milliliter                                               | Unit                   |                8763     |
|  UNITS_CD                     |   {Log_copies}/mL         | log (base 10) copies per milliliter                                      | Unit                   |                8873     |
|  UNITS_CD                     |   {Log_IU}                | log (base 10) international unit                                         | Unit                   |                8718     |
|  UNITS_CD                     |   {Log_IU}/mL             | log (base 10) international unit per milliliter                          | Unit                   |                9084     |
|  UNITS_CD                     |   {Log}                   | log base 10                                                              | -                      |                   0     |
|  UNITS_CD                     |   {Lyme_index_value}      | Lyme index value                                                         | Unit                   |            44777565     |
|  UNITS_CD                     |   {M.o.M}                 | multiple of the median                                                   | Unit                   |                8494     |
|  UNITS_CD                     |   {minidrop}/min          | minidrop per minute                                                      | -                      |                   0     |
|  UNITS_CD                     |   {minidrop}/s            | minidrop per second                                                      | Unit                   |            44777659     |
|  UNITS_CD                     |   {mm/dd/yyyy}            | month-day-year                                                           | Unit                   |                9355     |
|  UNITS_CD                     |   {MPS'U}                 | IgM antiphosphatidylserine unit                                          | -                      |                   0     |
|  UNITS_CD                     |   {MPS'U}/mL              | IgM antiphosphatidylserine unit per milliliter                           | -                      |                   0     |
|  UNITS_CD                     |   {mutation}              | mutation                                                                 | -                      |                   0     |
|  UNITS_CD                     |   {OD_unit}               | optical density unit                                                     | -                      |                   0     |
|  UNITS_CD                     |   {Pan_Bio'U}             | panbio unit                                                              | -                      |                   0     |
|  UNITS_CD                     |   {percentile}            | percentile                                                               | -                      |                   0     |
|  UNITS_CD                     |   {phenotype}             | phenotype                                                                | -                      |                   0     |
|  UNITS_CD                     |   {ratio}                 | ratio                                                                    | Unit                   |                8523     |
|  UNITS_CD                     |   {RBC}/uL                | red blood cell per microliter                                            | Unit                   |                9428     |
|  UNITS_CD                     |   {rel_saturation}        | relative saturation                                                      | -                      |                   0     |
|  UNITS_CD                     |   {Rubella_virus}         | rubella virus                                                            | -                      |                   0     |
|  UNITS_CD                     |   {s_co_ratio}            | signal to cutoff ratio                                                   | Unit                   |                8779     |
|  UNITS_CD                     |   {saturation}            | saturation                                                               | -                      |                   0     |
|  UNITS_CD                     |   {shift}                 | shift                                                                    | -                      |                   0     |
|  UNITS_CD                     |   {spermatozoa}/mL        | spermatozoa per milliliter                                               | Unit                   |                9430     |
|  UNITS_CD                     |   {STDV}                  | standard deviation                                                       | -                      |                   0     |
|  UNITS_CD                     |   {titer}                 | titer                                                                    | Unit                   |                8525     |
|  UNITS_CD                     |   {TSI_index}             | thyroid-stimulating immunoglobulin index                                 | -                      |                   0     |
|  UNITS_CD                     |   {WBCs}                  | white blood cells                                                        | -                      |                   0     |
|  UNITS_CD                     |   10*12/L                 | trillion per liter                                                       | Unit                   |                8734     |
|  UNITS_CD                     |   10*3                    | thousand                                                                 | Unit                   |                8566     |
|  UNITS_CD                     |   10*3/L                  | thousand per liter                                                       | Unit                   |                9435     |
|  UNITS_CD                     |   10*3/mL                 | thousand per milliliter                                                  | Unit                   |                9436     |
|  UNITS_CD                     |   10*3/uL                 | thousand per microliter                                                  | Unit                   |                8848     |
|  UNITS_CD                     |   10*3{copies}/mL         | thousand copies per milliliter                                           | Unit                   |                9437     |
|  UNITS_CD                     |   10*3{RBCs}              | thousand red blood cells                                                 | Unit                   |                9434     |
|  UNITS_CD                     |   10*4/uL                 | 10 thousand per microliter                                               | Unit                   |               32706     |
|  UNITS_CD                     |   10*5                    | one hundred thousand                                                     | Unit                   |                9438     |
|  UNITS_CD                     |   10*6                    | million                                                                  | Unit                   |                8549     |
|  UNITS_CD                     |   10*6.[CFU]/L            | million colony forming unit per liter                                    | Unit                   |                9423     |
|  UNITS_CD                     |   10*6.[IU]               | million international unit                                               | Unit                   |                8718     |
|  UNITS_CD                     |   10*6/(24.h)             | million per 24 hour                                                      | Unit                   |                8910     |
|  UNITS_CD                     |   10*6/kg                 | million per kilogram                                                     | Unit                   |                9252     |
|  UNITS_CD                     |   10*6/L                  | million per liter                                                        | Unit                   |                9442     |
|  UNITS_CD                     |   10*6/mL                 | million per milliliter                                                   | Unit                   |                8816     |
|  UNITS_CD                     |   10*6/uL                 | million per microliter                                                   | Unit                   |                8815     |
|  UNITS_CD                     |   10*8                    | 100 million                                                              | Unit                   |                9443     |
|  UNITS_CD                     |   10*9/L                  | billion per liter                                                        | Unit                   |                9444     |
|  UNITS_CD                     |   10*9/mL                 | billion per milliliter                                                   | Unit                   |                9445     |
|  UNITS_CD                     |   10*9/uL                 | billion per microliter                                                   | Unit                   |                9446     |
|  UNITS_CD                     |   10.L/(min.m2)           | 10 liter per minute per square meter                                     | Unit                   |               32710     |
|  UNITS_CD                     |   10.L/min                | 10 liter per minute                                                      | Unit                   |                8698     |
|  UNITS_CD                     |   10.uN.s/(cm5.m2)        | 10 micronewton second per centimeter to the fifth power per square m     | Unit                   |               32703     |
|  UNITS_CD                     |   24.h                    | 24 hour                                                                  | -                      |                   0     |
|  UNITS_CD                     |   A                       | ampere                                                                   | Unit                   |                8543     |
|  UNITS_CD                     |   a                       | year                                                                     | Unit                   |                9448     |
|  UNITS_CD                     |   A/m                     | ampere per meter                                                         | Unit                   |                8543     |
|  UNITS_CD                     |   ag/{cell}               | attogram per cell                                                        | Unit                   |               32695     |
|  UNITS_CD                     |   atm                     | atmosphere                                                               | Unit                   |                9454     |
|  UNITS_CD                     |   bar                     | bar                                                                      | Unit                   |                9464     |
|  UNITS_CD                     |   Bq                      | Becquerel                                                                | Unit                   |                9469     |
|  UNITS_CD                     |   cal                     | calorie                                                                  | Unit                   |                9472     |
|  UNITS_CD                     |   Cel                     | degree Celsius                                                           | Unit                   |              586323     |
|  UNITS_CD                     |   cg                      | centigram                                                                | Unit                   |                9479     |
|  UNITS_CD                     |   cL                      | centiliter                                                               | Unit                   |                9482     |
|  UNITS_CD                     |   cm                      | centimeter                                                               | Unit                   |                8582     |
|  UNITS_CD                     |   cm[H2O]                 | centimeter of water                                                      | Unit                   |            44777590     |
|  UNITS_CD                     |   cm[H2O]/L/s             | centimeter of water per liter per second                                 | Unit                   |               32738     |
|  UNITS_CD                     |   cm[H2O]/s/m             | centimeter of water per second per meter                                 | Unit                   |               32738     |
|  UNITS_CD                     |   cm[Hg]                  | centimeter of mercury                                                    | Unit                   |                9548     |
|  UNITS_CD                     |   cm2                     | square centimeter                                                        | Unit                   |                9483     |
|  UNITS_CD                     |   cm2/s                   | square centimeter per second                                             | Unit                   |            44777607     |
|  UNITS_CD                     |   cP                      | centipoise                                                               | Unit                   |                8479     |
|  UNITS_CD                     |   cSt                     | centistoke                                                               | -                      |                   0     |
|  UNITS_CD                     |   d                       | day                                                                      | Unit                   |                8512     |
|  UNITS_CD                     |   daL/min                 | dekaliter per minute                                                     | Unit                   |                8698     |
|  UNITS_CD                     |   daL/min/m2              | dekaliter per minute per square meter                                    | Unit                   |               32710     |
|  UNITS_CD                     |   dB                      | decibel                                                                  | Unit                   |            44777591     |
|  UNITS_CD                     |   deg                     | degree (plane angle)                                                     | Unit                   |                9484     |
|  UNITS_CD                     |   deg/s                   | degree per second                                                        | -                      |                   0     |
|  UNITS_CD                     |   dg                      | decigram                                                                 | Unit                   |                9485     |
|  UNITS_CD                     |   dL                      | deciliter                                                                | Unit                   |                9486     |
|  UNITS_CD                     |   dm                      | decimeter                                                                | Unit                   |                9487     |
|  UNITS_CD                     |   dm2/s2                  | square decimeter per square second                                       | Unit                   |            44777607     |
|  UNITS_CD                     |   dyn.s/(cm.m2)           | dyne second per centimeter per square meter                              | Unit                   |            44777607     |
|  UNITS_CD                     |   dyn.s/cm                | dyne second per centimeter                                               | Unit                   |               32738     |
|  UNITS_CD                     |   eq                      | equivalent                                                               | Unit                   |                9489     |
|  UNITS_CD                     |   eq/L                    | equivalent per liter                                                     | Unit                   |                9490     |
|  UNITS_CD                     |   eq/mL                   | equivalent per milliliter                                                | Unit                   |                9491     |
|  UNITS_CD                     |   eq/mmol                 | equivalent per millimole                                                 | Unit                   |                9492     |
|  UNITS_CD                     |   eq/umol                 | equivalent per micromole                                                 | Unit                   |                9493     |
|  UNITS_CD                     |   erg                     | erg                                                                      | Unit                   |                9494     |
|  UNITS_CD                     |   eV                      | electron Volt                                                            | Unit                   |                9495     |
|  UNITS_CD                     |   F                       | Farad                                                                    | Unit                   |                8517     |
|  UNITS_CD                     |   fg                      | femtogram                                                                | Unit                   |                9496     |
|  UNITS_CD                     |   fL                      | femtoliter                                                               | Unit                   |                8583     |
|  UNITS_CD                     |   fm                      | femtometer                                                               | Unit                   |                9497     |
|  UNITS_CD                     |   fmol                    | femtomole                                                                | Unit                   |                9498     |
|  UNITS_CD                     |   fmol/g                  | femtomole per gram                                                       | Unit                   |                9499     |
|  UNITS_CD                     |   fmol/L                  | femtomole per liter                                                      | Unit                   |                8745     |
|  UNITS_CD                     |   fmol/mg                 | femtomole per milligram                                                  | Unit                   |                9500     |
|  UNITS_CD                     |   fmol/mg{cyt_prot}       | femtomole per milligram of cytosol protein                               | Unit                   |                9500     |
|  UNITS_CD                     |   fmol/mg{prot}           | femtomole per milligram of protein                                       | Unit                   |                9500     |
|  UNITS_CD                     |   fmol/mL                 | femtomole per milliliter                                                 | Unit                   |                9501     |
|  UNITS_CD                     |   g                       | gram                                                                     | Unit                   |                8504     |
|  UNITS_CD                     |   g.m                     | gram meter                                                               | Unit                   |                9504     |
|  UNITS_CD                     |   g.m/{beat}              | gram meter per heart beat                                                | Unit                   |                9507     |
|  UNITS_CD                     |   g/(100.g)               | gram per 100 gram                                                        | Unit                   |                9508     |
|  UNITS_CD                     |   g/(12.h)                | gram per 12 hour                                                         | Unit                   |            44777593     |
|  UNITS_CD                     |   g/(24.h)                | gram per 24 hour                                                         | Unit                   |                8807     |
|  UNITS_CD                     |   g/(3.d)                 | gram per 3 days                                                          | -                      |                   0     |
|  UNITS_CD                     |   g/(4.h)                 | gram per 4 hour                                                          | Unit                   |            44777594     |
|  UNITS_CD                     |   g/(48.h)                | gram per 48 hour                                                         | -                      |                   0     |
|  UNITS_CD                     |   g/(5.h)                 | gram per 5 hour                                                          | Unit                   |                8791     |
|  UNITS_CD                     |   g/(6.h)                 | gram per 6 hour                                                          | Unit                   |            44777594     |
|  UNITS_CD                     |   g/(72.h)                | gram per 72 hour                                                         | Unit                   |            45891023     |
|  UNITS_CD                     |   g/(8.h){shift}          | gram per 8 hour shift                                                    | -                      |                   0     |
|  UNITS_CD                     |   g/{specimen}            | gram per specimen                                                        | Unit                   |                9657     |
|  UNITS_CD                     |   g/{total_output}        | gram per total output                                                    | -                      |                   0     |
|  UNITS_CD                     |   g/{total_weight}        | gram per total weight                                                    | Unit                   |                9509     |
|  UNITS_CD                     |   g/cm3                   | gram per cubic centimeter                                                | Unit                   |            45956701     |
|  UNITS_CD                     |   g/d                     | gram per day                                                             | -                      |                   0     |
|  UNITS_CD                     |   g/dL                    | gram per deciliter                                                       | Unit                   |                8713     |
|  UNITS_CD                     |   g/g                     | gram per gram                                                            | Unit                   |                9510     |
|  UNITS_CD                     |   g/g{creat}              | gram per gram of creatinine                                              | Unit                   |                9511     |
|  UNITS_CD                     |   g/g{globulin}           | gram per gram of globulin                                                | Unit                   |                9510     |
|  UNITS_CD                     |   g/g{tissue}             | gram per gram of tissue                                                  | Unit                   |                9510     |
|  UNITS_CD                     |   g/h                     | gram per hour                                                            | Unit                   |            44777594     |
|  UNITS_CD                     |   g/h/m2                  | gram per hour per square meter                                           | Unit                   |                9513     |
|  UNITS_CD                     |   g/kg                    | gram per kilogram                                                        | Unit                   |                9512     |
|  UNITS_CD                     |   g/kg/(8.h)              | gram per  kilogram per 8 hour                                            | Unit                   |                9690     |
|  UNITS_CD                     |   g/kg/(8.h){shift}       | gram per kilogram per 8 hour shift                                       | Unit                   |                9512     |
|  UNITS_CD                     |   g/kg/d                  | gram per kilogram per day                                                | Unit                   |                9512     |
|  UNITS_CD                     |   g/kg/h                  | gram per kilogram per hour                                               | Unit                   |                9690     |
|  UNITS_CD                     |   g/kg/min                | gram per kilogram per minute                                             | Unit                   |                9688     |
|  UNITS_CD                     |   g/L                     | gram per liter                                                           | Unit                   |                8636     |
|  UNITS_CD                     |   g/m2                    | gram per square meter                                                    | Unit                   |                9513     |
|  UNITS_CD                     |   g/mg                    | gram per milligram                                                       | Unit                   |                9565     |
|  UNITS_CD                     |   g/min                   | gram per minute                                                          | Unit                   |                8774     |
|  UNITS_CD                     |   g/mL                    | gram per milliliter                                                      | Unit                   |                9514     |
|  UNITS_CD                     |   g/mmol                  | gram per millimole                                                       | Unit                   |               32702     |
|  UNITS_CD                     |   g/mol{creat}            | gram per mole of creatinine                                              | Unit                   |                9511     |
|  UNITS_CD                     |   g{creat}                | gram of creatinine                                                       | Unit                   |            44777596     |
|  UNITS_CD                     |   g{Hb}                   | gram of hemoglobin                                                       | Unit                   |            44777597     |
|  UNITS_CD                     |   g{total_nit}            | gram of total nitrogen                                                   | Unit                   |                9249     |
|  UNITS_CD                     |   g{total_prot}           | gram of total protein                                                    | Unit                   |            44777599     |
|  UNITS_CD                     |   g{wet_tissue}           | gram of wet tissue                                                       | Unit                   |                9251     |
|  UNITS_CD                     |   Gy                      | Gray                                                                     | Unit                   |                9519     |
|  UNITS_CD                     |   H                       | Henry                                                                    | Unit                   |                8518     |
|  UNITS_CD                     |   h                       | hour                                                                     | Unit                   |                8505     |
|  UNITS_CD                     |   Hz                      | Hertz                                                                    | Unit                   |                9521     |
|  UNITS_CD                     |   J                       | joule                                                                    | Unit                   |                9522     |
|  UNITS_CD                     |   J/L                     | joule per liter                                                          | Unit                   |                9522     |
|  UNITS_CD                     |   K                       | degree Kelvin                                                            | Unit                   |                9523     |
|  UNITS_CD                     |   K/W                     | degree Kelvin per Watt                                                   | Unit                   |                9524     |
|  UNITS_CD                     |   k[IU]/L                 | kilo international unit per liter                                        | Unit                   |                8923     |
|  UNITS_CD                     |   k[IU]/mL                | kilo international unit per milliliter                                   | Unit                   |                8985     |
|  UNITS_CD                     |   kat                     | katal                                                                    | Unit                   |                9526     |
|  UNITS_CD                     |   kat/kg                  | katal per kilogram                                                       | Unit                   |                9527     |
|  UNITS_CD                     |   kat/L                   | katal per liter                                                          | Unit                   |            44777601     |
|  UNITS_CD                     |   kcal                    | kilocalorie                                                              | Unit                   |                9528     |
|  UNITS_CD                     |   kcal/[oz_av]            | kilocalorie per ounce (US and British)                                   | Unit                   |                9528     |
|  UNITS_CD                     |   kcal/d                  | kilocalorie per day                                                      | -                      |                   0     |
|  UNITS_CD                     |   kcal/h                  | kilocalorie per hour                                                     | Unit                   |                9528     |
|  UNITS_CD                     |   kcal/kg/(24.h)          | kilocalorie per kilogram per 24 hour                                     | Unit                   |                9512     |
|  UNITS_CD                     |   kg                      | kilogram                                                                 | Unit                   |                9529     |
|  UNITS_CD                     |   kg.m/s                  | kilogram meter per second                                                | Unit                   |            44777606     |
|  UNITS_CD                     |   kg/(s.m2)               | kilogram per second per square meter                                     | Unit                   |                9531     |
|  UNITS_CD                     |   kg/h                    | kilogram per hour                                                        | Unit                   |                9690     |
|  UNITS_CD                     |   kg/L                    | kilogram per liter                                                       | Unit                   |                9530     |
|  UNITS_CD                     |   kg/m2                   | kilogram per square meter                                                | Unit                   |                9531     |
|  UNITS_CD                     |   kg/m3                   | kilogram per cubic meter                                                 | Unit                   |                9532     |
|  UNITS_CD                     |   kg/min                  | kilogram per minute                                                      | Unit                   |                9688     |
|  UNITS_CD                     |   kg/mol                  | kilogram per mole                                                        | Unit                   |                9533     |
|  UNITS_CD                     |   kg/s                    | kilogram per second                                                      | Unit                   |                9533     |
|  UNITS_CD                     |   kL                      | kiloliter                                                                | Unit                   |                9535     |
|  UNITS_CD                     |   km                      | kilometer                                                                | Unit                   |                9536     |
|  UNITS_CD                     |   kPa                     | kilopascal                                                               | Unit                   |            44777602     |
|  UNITS_CD                     |   ks                      | kilosecond                                                               | Unit                   |                9537     |
|  UNITS_CD                     |   kU                      | kilo enzyme unit                                                         | -                      |                   0     |
|  UNITS_CD                     |   kU/g                    | kilo enzyme unit per gram                                                | Unit                   |                9538     |
|  UNITS_CD                     |   kU/L                    | kilo enzyme unit per liter                                               | Unit                   |                8810     |
|  UNITS_CD                     |   kU/L{class}             | kilo enzyme unit per liter class                                         | Unit                   |                8924     |
|  UNITS_CD                     |   kU/mL                   | kilo enzyme unit per milliliter                                          | Unit                   |                8763     |
|  UNITS_CD                     |   L                       | liter                                                                    | Unit                   |                8519     |
|  UNITS_CD                     |   L/(24.h)                | liter per 24 hour                                                        | Unit                   |                8857     |
|  UNITS_CD                     |   L/(8.h)                 | liter per 8 hour                                                         | Unit                   |            44777603     |
|  UNITS_CD                     |   L/(min.m2)              | liter per minute per square meter                                        | Unit                   |               32710     |
|  UNITS_CD                     |   L/d                     | liter per day                                                            | -                      |                   0     |
|  UNITS_CD                     |   L/h                     | liter per hour                                                           | Unit                   |            44777603     |
|  UNITS_CD                     |   L/kg                    | liter per kilogram                                                       | Unit                   |                9542     |
|  UNITS_CD                     |   L/L                     | liter per liter                                                          | Unit                   |            44777604     |
|  UNITS_CD                     |   L/min                   | liter per minute                                                         | Unit                   |                8698     |
|  UNITS_CD                     |   L/s                     | liter per second                                                         | Unit                   |               32700     |
|  UNITS_CD                     |   L/s/s2                  | liter per second per square second                                       | Unit                   |            44777607     |
|  UNITS_CD                     |   lm                      | lumen                                                                    | Unit                   |                9543     |
|  UNITS_CD                     |   lm.m2                   | lumen square meter                                                       | Unit                   |            44777549     |
|  UNITS_CD                     |   m                       | meter                                                                    | Unit                   |                9546     |
|  UNITS_CD                     |   m/s                     | meter per second                                                         | Unit                   |            44777606     |
|  UNITS_CD                     |   m/s2                    | meter per square second                                                  | Unit                   |            44777607     |
|  UNITS_CD                     |   m[IU]/L                 | milli international unit per liter                                       | Unit                   |                8923     |
|  UNITS_CD                     |   m[IU]/mL                | milli  international unit per milliliter                                 | Unit                   |                8985     |
|  UNITS_CD                     |   m2                      | square meter                                                             | Unit                   |                8617     |
|  UNITS_CD                     |   m2/s                    | square meter per second                                                  | Unit                   |            44777607     |
|  UNITS_CD                     |   m3/s                    | cubic meter per second                                                   | Unit                   |            44777523     |
|  UNITS_CD                     |   mA                      | milliampere                                                              | Unit                   |                8543     |
|  UNITS_CD                     |   mbar                    | millibar                                                                 | -                      |                   0     |
|  UNITS_CD                     |   mbar.s/L                | millibar second per liter                                                | Unit                   |            44777614     |
|  UNITS_CD                     |   mbar/L/s                | millibar per liter per second                                            | Unit                   |            44777614     |
|  UNITS_CD                     |   meq                     | milliequivalent                                                          | Unit                   |                9551     |
|  UNITS_CD                     |   meq/(2.h)               | milliequivalent per 2 hour                                               | Unit                   |            44777582     |
|  UNITS_CD                     |   meq/(24.h)              | milliequivalent per 24 hour                                              | Unit                   |            44777582     |
|  UNITS_CD                     |   meq/(8.h)               | milliequivalent per 8 hour                                               | Unit                   |            44777582     |
|  UNITS_CD                     |   meq/{specimen}          | milliequivalent per specimen                                             | Unit                   |                9552     |
|  UNITS_CD                     |   meq/{total_volume}      | milliequivalent per total volume                                         | Unit                   |                9551     |
|  UNITS_CD                     |   meq/d                   | milliequivalent per day                                                  | Unit                   |                9551     |
|  UNITS_CD                     |   meq/dL                  | milliequivalent per deciliter                                            | Unit                   |                9553     |
|  UNITS_CD                     |   meq/g                   | milliequivalent per gram                                                 | Unit                   |                9554     |
|  UNITS_CD                     |   meq/g{creat}            | milliequivalent per gram of creatinine                                   | Unit                   |                9555     |
|  UNITS_CD                     |   meq/h                   | milliequivalent per hour                                                 | Unit                   |            44777582     |
|  UNITS_CD                     |   meq/kg                  | milliequivalent per kilogram                                             | Unit                   |                9556     |
|  UNITS_CD                     |   meq/kg/h                | milliequivalent per kilogram per hour                                    | Unit                   |                9556     |
|  UNITS_CD                     |   meq/L                   | milliequivalent per liter                                                | Unit                   |                9557     |
|  UNITS_CD                     |   meq/m2                  | milliequivalent per square meter                                         | Unit                   |                9558     |
|  UNITS_CD                     |   meq/min                 | milliequivalent per minute                                               | Unit                   |                9559     |
|  UNITS_CD                     |   meq/mL                  | milliequivalent per milliliter                                           | Unit                   |                9559     |
|  UNITS_CD                     |   mg                      | milligram                                                                | Unit                   |                8576     |
|  UNITS_CD                     |   mg/(10.h)               | milligram per 10 hour                                                    | Unit                   |            44777610     |
|  UNITS_CD                     |   mg/(12.h)               | milligram per 12 hour                                                    | Unit                   |                8908     |
|  UNITS_CD                     |   mg/(2.h)                | milligram per 2 hour                                                     | Unit                   |            44777610     |
|  UNITS_CD                     |   mg/(24.h)               | milligram per 24 hour                                                    | Unit                   |                8909     |
|  UNITS_CD                     |   mg/(6.h)                | milligram per 6 hour                                                     | Unit                   |            44777610     |
|  UNITS_CD                     |   mg/(72.h)               | milligram per 72 hour                                                    | Unit                   |            45891022     |
|  UNITS_CD                     |   mg/(8.h)                | milligram per 8 hour                                                     | Unit                   |            44777610     |
|  UNITS_CD                     |   mg/{collection}         | milligram per collection                                                 | Unit                   |                9565     |
|  UNITS_CD                     |   mg/{specimen}           | milligram per specimen                                                   | Unit                   |                8724     |
|  UNITS_CD                     |   mg/{total_output}       | milligram per total output                                               | Unit                   |                9560     |
|  UNITS_CD                     |   mg/{total_volume}       | milligram per total volume                                               | Unit                   |                9560     |
|  UNITS_CD                     |   mg/d                    | milligram per day                                                        | Unit                   |            45890997     |
|  UNITS_CD                     |   mg/d/{1.73_m2}          | milligram per day per 1.73 square meter                                  | Unit                   |                9117     |
|  UNITS_CD                     |   mg/dL                   | milligram per deciliter                                                  | Unit                   |                8840     |
|  UNITS_CD                     |   mg/dL{RBCs}             | milligram per deciliter of red blood cells                               | Unit                   |                9659     |
|  UNITS_CD                     |   mg/g                    | milligram per gram                                                       | Unit                   |                8723     |
|  UNITS_CD                     |   mg/g{creat}             | milligram per gram of creatinine                                         | Unit                   |                9017     |
|  UNITS_CD                     |   mg/g{dry_tissue}        | milligram per gram of dry tissue                                         | Unit                   |                8723     |
|  UNITS_CD                     |   mg/g{feces}             | milligram per gram of feces                                              | Unit                   |                8723     |
|  UNITS_CD                     |   mg/g{tissue}            | milligram per gram of tissue                                             | Unit                   |                8723     |
|  UNITS_CD                     |   mg/g{wet_tissue}        | milligram per gram of wet tissue                                         | Unit                   |                9251     |
|  UNITS_CD                     |   mg/h                    | milligram per hour                                                       | Unit                   |            44777610     |
|  UNITS_CD                     |   mg/kg                   | milligram per kilogram                                                   | Unit                   |                9562     |
|  UNITS_CD                     |   mg/kg/(8.h)             | milligram per kilogram per 8 hour                                        | Unit                   |                9691     |
|  UNITS_CD                     |   mg/kg/d                 | milligram per kilogram per day                                           | Unit                   |                9562     |
|  UNITS_CD                     |   mg/kg/h                 | milligram per kilogram per hour                                          | Unit                   |                9691     |
|  UNITS_CD                     |   mg/kg/min               | milligram per kilogram per minute                                        | Unit                   |                9692     |
|  UNITS_CD                     |   mg/L                    | milligram per liter                                                      | Unit                   |                8751     |
|  UNITS_CD                     |   mg/L{RBCs}              | milligram per liter of red blood cells                                   | Unit                   |                9113     |
|  UNITS_CD                     |   mg/m2                   | milligram per square meter                                               | Unit                   |                9563     |
|  UNITS_CD                     |   mg/m3                   | milligram per cubic meter                                                | Unit                   |                9564     |
|  UNITS_CD                     |   mg/mg                   | milligram per milligram                                                  | Unit                   |                9565     |
|  UNITS_CD                     |   mg/mg{creat}            | milligram per milligram of creatinine                                    | Unit                   |                9074     |
|  UNITS_CD                     |   mg/min                  | milligram per minute                                                     | Unit                   |            44777611     |
|  UNITS_CD                     |   mg/mL                   | milligram per milliliter                                                 | Unit                   |                8861     |
|  UNITS_CD                     |   mg/mmol                 | milligram per millimole                                                  | Unit                   |            44777612     |
|  UNITS_CD                     |   mg/mmol{creat}          | milligram per millimole of creatinine                                    | Unit                   |                9075     |
|  UNITS_CD                     |   mg/wk                   | milligram per week                                                       | Unit                   |            44777559     |
|  UNITS_CD                     |   mg{FEU}/L               | milligram fibrinogen equivalent unit per liter                           | Unit                   |            44777663     |
|  UNITS_CD                     |   min                     | minute                                                                   | Unit                   |                8550     |
|  UNITS_CD                     |   mL                      | milliliter                                                               | Unit                   |                8587     |
|  UNITS_CD                     |   mL/(10.h)               | milliliter per 10 hour                                                   | Unit                   |            44777613     |
|  UNITS_CD                     |   mL/(12.h)               | milliliter per 12 hour                                                   | Unit                   |            44777664     |
|  UNITS_CD                     |   mL/(2.h)                | milliliter per 2 hour                                                    | Unit                   |            44777613     |
|  UNITS_CD                     |   mL/(24.h)               | milliliter per 24 hour                                                   | Unit                   |                8930     |
|  UNITS_CD                     |   mL/(4.h)                | milliliter per 4 hour                                                    | Unit                   |            44777613     |
|  UNITS_CD                     |   mL/(5.h)                | milliliter per 5 hour                                                    | Unit                   |            44777613     |
|  UNITS_CD                     |   mL/(6.h)                | milliliter per 6 hour                                                    | Unit                   |            44777613     |
|  UNITS_CD                     |   mL/(72.h)               | milliliter per 72 hour                                                   | Unit                   |            45891022     |
|  UNITS_CD                     |   mL/(8.h)                | milliliter per 8 hour                                                    | Unit                   |            44777613     |
|  UNITS_CD                     |   mL/(8.h)/kg             | milliliter per 8 hour per kilogram                                       | Unit                   |                9571     |
|  UNITS_CD                     |   mL/[sin_i]              | milliliter per square inch (international)                               | Unit                   |                9327     |
|  UNITS_CD                     |   mL/{beat}               | milliliter per heart beat                                                | Unit                   |                9569     |
|  UNITS_CD                     |   mL/{beat}/m2            | milliliter per heart beat per  square meter                              | Unit                   |               32739     |
|  UNITS_CD                     |   mL/cm[H2O]              | milliliter per centimeter of water                                       | Unit                   |            45891033     |
|  UNITS_CD                     |   mL/d                    | milliliter per day                                                       | Unit                   |                9570     |
|  UNITS_CD                     |   mL/dL                   | milliliter per deciliter                                                 | Unit                   |                9570     |
|  UNITS_CD                     |   mL/h                    | milliliter per hour                                                      | Unit                   |            44777613     |
|  UNITS_CD                     |   mL/kg                   | milliliter per kilogram                                                  | Unit                   |                9571     |
|  UNITS_CD                     |   mL/kg/(8.h)             | milliliter per kilogram per 8 hour                                       | Unit                   |                9571     |
|  UNITS_CD                     |   mL/kg/d                 | milliliter per kilogram per day                                          | Unit                   |                9571     |
|  UNITS_CD                     |   mL/kg/h                 | milliliter per kilogram per hour                                         | Unit                   |                9571     |
|  UNITS_CD                     |   mL/kg/min               | milliliter per kilogram per minute                                       | Unit                   |                9571     |
|  UNITS_CD                     |   mL/m2                   | milliliter per square meter                                              | Unit                   |               32739     |
|  UNITS_CD                     |   mL/mbar                 | milliliter per millibar                                                  | Unit                   |            45891033     |
|  UNITS_CD                     |   mL/min                  | milliliter per minute                                                    | Unit                   |                8795     |
|  UNITS_CD                     |   mL/min/{1.73_m2}        | milliliter per minute per 1.73 square meter                              | Unit                   |                9117     |
|  UNITS_CD                     |   mL/min/m2               | milliliter per minute per square meter                                   | Unit                   |               32710     |
|  UNITS_CD                     |   mL/mm                   | milliliter per millimeter                                                | Unit                   |            45891033     |
|  UNITS_CD                     |   mL/s                    | milliliter per second                                                    | Unit                   |            44777614     |
|  UNITS_CD                     |   mL{fetal_RBCs}          | milliliter of fetal red blood cells                                      | Unit                   |                9083     |
|  UNITS_CD                     |   mm                      | millimeter                                                               | Unit                   |                8588     |
|  UNITS_CD                     |   mm/h                    | millimeter per hour                                                      | Unit                   |                8752     |
|  UNITS_CD                     |   mm/min                  | millimeter per minute                                                    | Unit                   |                8795     |
|  UNITS_CD                     |   mm[H2O]                 | millimeter of water                                                      | Unit                   |                8588     |
|  UNITS_CD                     |   mm[Hg]                  | millimeter of mercury                                                    | Unit                   |                8876     |
|  UNITS_CD                     |   mm2                     | square millimeter                                                        | Unit                   |                9572     |
|  UNITS_CD                     |   mmol                    | millimole                                                                | Unit                   |                9573     |
|  UNITS_CD                     |   mmol/(12.h)             | millimole per 12 hour                                                    | Unit                   |            44777664     |
|  UNITS_CD                     |   mmol/(2.h)              | millimole per 2 hour                                                     | Unit                   |                8910     |
|  UNITS_CD                     |   mmol/(24.h)             | millimole per 24 hour                                                    | Unit                   |                8910     |
|  UNITS_CD                     |   mmol/(5.h)              | millimole per 5 hour                                                     | Unit                   |                8910     |
|  UNITS_CD                     |   mmol/(6.h)              | millimole per 6 hour                                                     | Unit                   |                8910     |
|  UNITS_CD                     |   mmol/(8.h)              | millimole per 8 hour                                                     | Unit                   |                8910     |
|  UNITS_CD                     |   mmol/{ejaculate}        | millimole per ejaculate                                                  | -                      |                   0     |
|  UNITS_CD                     |   mmol/{specimen}         | millimole per specimen                                                   | Unit                   |            44777615     |
|  UNITS_CD                     |   mmol/{total_vol}        | millimole per total volume                                               | Unit                   |                9574     |
|  UNITS_CD                     |   mmol/d                  | millimole per day                                                        | Unit                   |            44777618     |
|  UNITS_CD                     |   mmol/dL                 | millimole per deciliter                                                  | Unit                   |                9575     |
|  UNITS_CD                     |   mmol/g                  | millimole per gram                                                       | Unit                   |                9576     |
|  UNITS_CD                     |   mmol/g{creat}           | millimole per gram of creatinine                                         | Unit                   |                9018     |
|  UNITS_CD                     |   mmol/h                  | millimole per hour                                                       | Unit                   |                8752     |
|  UNITS_CD                     |   mmol/h/mg{Hb}           | millimole per hour per milligram of hemoglobin                           | Unit                   |            44777642     |
|  UNITS_CD                     |   mmol/h/mg{prot}         | millimole per hour per milligram of protein                              | Unit                   |                9145     |
|  UNITS_CD                     |   mmol/kg                 | millimole per kilogram                                                   | Unit                   |                9577     |
|  UNITS_CD                     |   mmol/kg/(8.h)           | millimole per kilogram per 8 hour                                        | Unit                   |                9577     |
|  UNITS_CD                     |   mmol/kg/d               | millimole per kilogram per day                                           | Unit                   |                9577     |
|  UNITS_CD                     |   mmol/kg/h               | millimole per kilogram per hour                                          | Unit                   |                9577     |
|  UNITS_CD                     |   mmol/kg/min             | millimole per kilogram per minute                                        | Unit                   |                9577     |
|  UNITS_CD                     |   mmol/L                  | millimole per liter                                                      | Unit                   |                8753     |
|  UNITS_CD                     |   mmol/L{RBCs}            | millimole per liter of red blood cells                                   | Unit                   |                9083     |
|  UNITS_CD                     |   mmol/m2                 | millimole per square meter                                               | Unit                   |                9578     |
|  UNITS_CD                     |   mmol/min                | millimole per minute                                                     | Unit                   |            44777618     |
|  UNITS_CD                     |   mmol/mmol               | millimole per millimole                                                  | Unit                   |            44777618     |
|  UNITS_CD                     |   mmol/mmol{creat}        | millimole per millmole of creatinine                                     | Unit                   |            44777619     |
|  UNITS_CD                     |   mmol/mmol{urea}         | millimole per millimole of urea                                          | Unit                   |            44777618     |
|  UNITS_CD                     |   mmol/mol                | millimole per mole                                                       | Unit                   |                9579     |
|  UNITS_CD                     |   mmol/mol{creat}         | millimole per mole of creatinine                                         | Unit                   |                9019     |
|  UNITS_CD                     |   mmol/s/L                | millimole per second per liter                                           | Unit                   |                8753     |
|  UNITS_CD                     |   mo                      | month                                                                    | Unit                   |                9580     |
|  UNITS_CD                     |   mol                     | mole                                                                     | Unit                   |                9584     |
|  UNITS_CD                     |   mol/kg                  | mole per kilogram                                                        | Unit                   |                9585     |
|  UNITS_CD                     |   mol/kg/s                | mole per kilogram per second                                             | Unit                   |                9585     |
|  UNITS_CD                     |   mol/L                   | mole per liter                                                           | Unit                   |                9586     |
|  UNITS_CD                     |   mol/m3                  | mole per cubic meter                                                     | Unit                   |                9587     |
|  UNITS_CD                     |   mol/mL                  | mole per milliliter                                                      | Unit                   |                9588     |
|  UNITS_CD                     |   mol/mol                 | mole per mole                                                            | Unit                   |                9674     |
|  UNITS_CD                     |   mol/s                   | mole per second                                                          | Unit                   |            44777621     |
|  UNITS_CD                     |   mosm                    | milliosmole                                                              | Unit                   |                8605     |
|  UNITS_CD                     |   mosm/kg                 | milliosmole per kilogram                                                 | Unit                   |                8862     |
|  UNITS_CD                     |   mosm/L                  | milliosmole per liter                                                    | Unit                   |                9591     |
|  UNITS_CD                     |   mPa                     | millipascal                                                              | Unit                   |            44777623     |
|  UNITS_CD                     |   mPa.s                   | millipascal second                                                       | Unit                   |            44777622     |
|  UNITS_CD                     |   Ms                      | megasecond                                                               | Unit                   |                9592     |
|  UNITS_CD                     |   ms                      | millisecond                                                              | Unit                   |                9593     |
|  UNITS_CD                     |   mU/g                    | milli  enzyme unit per gram                                              | Unit                   |                8629     |
|  UNITS_CD                     |   mU/g{Hb}                | milli enzyme unit per gram of hemoglobin                                 | Unit                   |                9651     |
|  UNITS_CD                     |   mU/g{prot}              | milli enzyme unit per gram of protein                                    | Unit                   |                8979     |
|  UNITS_CD                     |   mU/L                    | milli enzyme unit per liter                                              | Unit                   |            45890995     |
|  UNITS_CD                     |   mU/mg                   | milli enzyme unit per milligram                                          | Unit                   |            45891030     |
|  UNITS_CD                     |   mU/mg{creat}            | milli enzyme unit per milligram of creatinine                            | Unit                   |                9074     |
|  UNITS_CD                     |   mU/mL                   | milli  enzyme unit per milliliter                                        | Unit                   |                8763     |
|  UNITS_CD                     |   mU/mL/min               | milli  enzyme unit per milliliter per minute                             | Unit                   |                8795     |
|  UNITS_CD                     |   mU/mmol{creat}          | milli  enzyme unit per millimole of creatinine                           | Unit                   |            44777619     |
|  UNITS_CD                     |   mU/mmol{RBCs}           | milli  enzyme unit per millimole of red blood cells                      | Unit                   |                9083     |
|  UNITS_CD                     |   mV                      | millivolt                                                                | Unit                   |                9459     |
|  UNITS_CD                     |   N                       | Newton                                                                   | Unit                   |                9599     |
|  UNITS_CD                     |   N.cm                    | Newton centimeter                                                        | -                      |                   0     |
|  UNITS_CD                     |   N.s                     | Newton second                                                            | -                      |                   0     |
|  UNITS_CD                     |   ng                      | nanogram                                                                 | Unit                   |                9600     |
|  UNITS_CD                     |   ng/(24.h)               | nanogram per 24 hour                                                     | Unit                   |            44777624     |
|  UNITS_CD                     |   ng/(8.h)                | nanogram per 8 hour                                                      | Unit                   |            44777624     |
|  UNITS_CD                     |   ng/10*6                 | nanogram per million                                                     | Unit                   |                8818     |
|  UNITS_CD                     |   ng/10*6{RBCs}           | nanogram per million red blood cells                                     | Unit                   |                9113     |
|  UNITS_CD                     |   ng/d                    | nanogram per day                                                         | Unit                   |                8701     |
|  UNITS_CD                     |   ng/dL                   | nanogram per deciliter                                                   | Unit                   |                8817     |
|  UNITS_CD                     |   ng/g                    | nanogram per gram                                                        | Unit                   |                8701     |
|  UNITS_CD                     |   ng/g{creat}             | nanogram per gram of creatinine                                          | Unit                   |                9601     |
|  UNITS_CD                     |   ng/h                    | nanogram per hour                                                        | Unit                   |            44777594     |
|  UNITS_CD                     |   ng/kg                   | nanogram per kilogram                                                    | Unit                   |                9602     |
|  UNITS_CD                     |   ng/kg/(8.h)             | nanogram per kilogram per 8 hour                                         | Unit                   |                9602     |
|  UNITS_CD                     |   ng/kg/h                 | nanogram per kilogram per hour                                           | Unit                   |                9602     |
|  UNITS_CD                     |   ng/kg/min               | nanogram per kilogram per minute                                         | Unit                   |                9602     |
|  UNITS_CD                     |   ng/L                    | nanogram per liter                                                       | Unit                   |                8725     |
|  UNITS_CD                     |   ng/m2                   | nanogram per square meter                                                | Unit                   |                9603     |
|  UNITS_CD                     |   ng/mg                   | nanogram per milligram                                                   | Unit                   |                8818     |
|  UNITS_CD                     |   ng/mg/h                 | nanogram per milligram per hour                                          | Unit                   |                8818     |
|  UNITS_CD                     |   ng/mg{creat}            | nanogram per milligram of creatinine                                     | Unit                   |            44777625     |
|  UNITS_CD                     |   ng/mg{prot}             | nanogram per milligram of protein                                        | Unit                   |                9604     |
|  UNITS_CD                     |   ng/min                  | nanogram per minute                                                      | Unit                   |                8774     |
|  UNITS_CD                     |   ng/mL                   | nanogram per millliiter                                                  | Unit                   |                8842     |
|  UNITS_CD                     |   ng/mL/h                 | nanogram per milliliter per hour                                         | Unit                   |                9020     |
|  UNITS_CD                     |   ng/mL{RBCs}             | nanogram per milliliter of red blood cells                               | Unit                   |                9113     |
|  UNITS_CD                     |   ng/s                    | nanogram per second                                                      | Unit                   |                8701     |
|  UNITS_CD                     |   ng/U                    | nanogram per enzyme unit                                                 | Unit                   |                8701     |
|  UNITS_CD                     |   ng{FEU}/mL              | nanogram fibrinogen equivalent unit per milliliter                       | Unit                   |               32707     |
|  UNITS_CD                     |   NI                      | No information                                                           | Meas Value             |                   0     |
|  UNITS_CD                     |   nkat                    | nanokatal                                                                | Unit                   |            44777626     |
|  UNITS_CD                     |   nL                      | nanoliter                                                                | Unit                   |                9606     |
|  UNITS_CD                     |   nm                      | nanometer                                                                | Unit                   |                8577     |
|  UNITS_CD                     |   nm/s/L                  | nanometer per second per liter                                           | Unit                   |                8955     |
|  UNITS_CD                     |   nmol                    | nanomole                                                                 | Unit                   |                9607     |
|  UNITS_CD                     |   nmol/(24.h)             | nanomole per 24 hour                                                     | Unit                   |            44777627     |
|  UNITS_CD                     |   nmol/d                  | nanomole per day                                                         | Unit                   |                9614     |
|  UNITS_CD                     |   nmol/dL                 | nanomole per deciliter                                                   | Unit                   |                9608     |
|  UNITS_CD                     |   nmol/dL{GF}             | nanomole per deciliter of glomerular filtrate                            | Unit                   |                9608     |
|  UNITS_CD                     |   nmol/g                  | nanomole per gram                                                        | Unit                   |                9609     |
|  UNITS_CD                     |   nmol/g{creat}           | nanomole per gram of creatinine                                          | Unit                   |                9610     |
|  UNITS_CD                     |   nmol/g{dry_wt}          | nanomole per gram of dry weight                                          | Unit                   |            44777648     |
|  UNITS_CD                     |   nmol/h/L                | nanomole per hour per liter                                              | Unit                   |            44777630     |
|  UNITS_CD                     |   nmol/h/mg{prot}         | nanomole per hour per milligram of protein                               | Unit                   |                9145     |
|  UNITS_CD                     |   nmol/L                  | nanomole per liter                                                       | Unit                   |                8736     |
|  UNITS_CD                     |   nmol/L/mmol{creat}      | nanomole per liter per millimole of creatinine                           | Unit                   |                9063     |
|  UNITS_CD                     |   nmol/L{RBCs}            | nanomole per liter of red blood cells                                    | Unit                   |            44777632     |
|  UNITS_CD                     |   nmol/m/mg{prot}         | nanomole per meter per milligram of protein                              | Unit                   |                9611     |
|  UNITS_CD                     |   nmol/mg                 | nanomole per milligram                                                   | Unit                   |                9611     |
|  UNITS_CD                     |   nmol/mg/h               | nanomole per milligram per hour                                          | Unit                   |                8993     |
|  UNITS_CD                     |   nmol/mg{creat}          | nanomole per milligram of creatinine                                     | Unit                   |            44777634     |
|  UNITS_CD                     |   nmol/mg{prot}           | nanomole per milligram of protein                                        | Unit                   |                9611     |
|  UNITS_CD                     |   nmol/mg{prot}/h         | nanomole per milligram of protein per hour                               | Unit                   |                8993     |
|  UNITS_CD                     |   nmol/min                | nanomole per minute                                                      | Unit                   |                9614     |
|  UNITS_CD                     |   nmol/min/10*6{cells     | nanomole per minute per million cells                                    | Unit                   |            44777635     |
|  UNITS_CD                     |   nmol/min/mg{Hb}         | nanomole per minute per milligram of hemoglobin                          | Unit                   |            44777642     |
|  UNITS_CD                     |   nmol/min/mg{prot}       | nanomole per minute per milligram of protein                             | Unit                   |                9611     |
|  UNITS_CD                     |   nmol/min/mL             | nanomole per minute per milliliter                                       | Unit                   |            44777635     |
|  UNITS_CD                     |   nmol/mL                 | nanomole per milliliter                                                  | Unit                   |                8843     |
|  UNITS_CD                     |   um/s                    | microns per second                                                       | Unit                   |            44777659     |
|  UNITS_CD                     |   umol                    | micromole                                                                | Unit                   |                9667     |
|  UNITS_CD                     |   umol/(2.h)              | micromole per 2 hour                                                     | Unit                   |                8907     |
|  UNITS_CD                     |   umol/(24.h)             | micromole per 24 hour                                                    | Unit                   |                8907     |
|  UNITS_CD                     |   umol/(8.h)              | micromole per 8 hour                                                     | Unit                   |                8907     |
|  UNITS_CD                     |   umol/d                  | micromole per day                                                        | Unit                   |                9674     |
|  UNITS_CD                     |   umol/dL                 | micromole per deciliter                                                  | Unit                   |                8838     |
|  UNITS_CD                     |   umol/dL{GF}             | micromole per deciliter of glomerular filtrate                           | Unit                   |                8839     |
|  UNITS_CD                     |   umol/g                  | micromole per gram                                                       | Unit                   |                9668     |
|  UNITS_CD                     |   umol/g{creat}           | micromole per gram of creatinine                                         | Unit                   |                9015     |
|  UNITS_CD                     |   umol/g{Hb}              | micromole per gram of hemoglobin                                         | Unit                   |                9669     |
|  UNITS_CD                     |   umol/h                  | micromole per hour                                                       | Unit                   |            44777652     |
|  UNITS_CD                     |   umol/kg                 | micromole per kilogram                                                   | Unit                   |            44777654     |
|  UNITS_CD                     |   umol/kg{feces}          | micromole per kilogram of feces                                          | Unit                   |            44777654     |
|  UNITS_CD                     |   umol/L                  | micromole per liter                                                      | Unit                   |                8749     |
|  UNITS_CD                     |   umol/L/h                | micromole per liter per hour                                             | Unit                   |            44777652     |
|  UNITS_CD                     |   umol/L{RBCs}            | micromole per liter of red blood cells                                   | Unit                   |                9428     |
|  UNITS_CD                     |   umol/mg                 | micromole per milligram                                                  | Unit                   |                9670     |
|  UNITS_CD                     |   umol/mg{creat}          | micromole per milligram of creatinine                                    | Unit                   |                9671     |
|  UNITS_CD                     |   umol/min                | micromole per minute                                                     | Unit                   |            44777655     |
|  UNITS_CD                     |   umol/min/g              | micromole per minute per gram                                            | Unit                   |                9672     |
|  UNITS_CD                     |   umol/min/g{mucosa}      | micromole per minute per gram of mucosa                                  | Unit                   |            44777655     |
|  UNITS_CD                     |   umol/min/g{prot}        | micromole per minute per gram of protein                                 | Unit                   |            44777655     |
|  UNITS_CD                     |   umol/min/L              | micromole per minute per liter                                           | Unit                   |            44777655     |
|  UNITS_CD                     |   umol/mL                 | micromole per milliliter                                                 | Unit                   |                9673     |
|  UNITS_CD                     |   umol/mL/min             | micromole per milliliter per minute                                      | Unit                   |                9673     |
|  UNITS_CD                     |   umol/mmol               | micromole per millimole                                                  | Unit                   |            44777656     |
|  UNITS_CD                     |   umol/mmol{creat}        | micromole per millimole of creatinine                                    | Unit                   |                9073     |
|  UNITS_CD                     |   umol/mol                | micromole per mole                                                       | Unit                   |                9674     |
|  UNITS_CD                     |   umol/mol{creat}         | micromole per mole of creatinine                                         | Unit                   |                9675     |
|  UNITS_CD                     |   umol/mol{Hb}            | micromole per mole of hemoglobin                                         | Unit                   |            44777657     |
|  UNITS_CD                     |   umol/umol               | micromole per micromole                                                  | Unit                   |                9674     |
|  UNITS_CD                     |   umol/umol{creat}        | micromole per micromole of creatinine                                    | Unit                   |                9675     |
|  UNITS_CD                     |   umol{BCE}/mol           | micromole bone collagen equivalent per mole                              | Unit                   |                9683     |
|  UNITS_CD                     |   UN                      | Unknown                                                                  | Meas Value             |                   0     |
|  UNITS_CD                     |   uOhm                    | microOhm                                                                 | Unit                   |                9618     |
|  UNITS_CD                     |   us                      | microsecond                                                              | Unit                   |                9676     |
|  UNITS_CD                     |   uU/g                    | micro enzyme unit per gram                                               | Unit                   |                8629     |
|  UNITS_CD                     |   uU/L                    | micro enzyme unit per liter                                              | Unit                   |                8750     |
|  UNITS_CD                     |   uU/mL                   | micro enzyme unit per milliliter                                         | Unit                   |                8860     |
|  UNITS_CD                     |   uV                      | microvolt                                                                | Unit                   |                9461     |
|  UNITS_CD                     |   V                       | volt                                                                     | Unit                   |                9677     |
|  UNITS_CD                     |   Wb                      | Weber                                                                    | Unit                   |                9679     |
|  UNITS_CD                     |   wk                      | week                                                                     | Unit                   |                8511     |
