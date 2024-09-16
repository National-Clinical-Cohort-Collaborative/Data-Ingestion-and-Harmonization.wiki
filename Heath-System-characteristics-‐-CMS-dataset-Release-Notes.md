# Medicare
# health_system (formerly known as care_site_year)
###  Additionally care_site characteristic data elements are approved and added to the health_system dataset
* teaching_intensity

| Teaching Intensity categories | values |
| -------- | ------- |
| Minor Teaching  | 1|
| Major Teaching | 2|
| No Teaching    | 0  |
| Not specified | null|

* multistate

| Multistate categories | values |
| -------- | ------- |
| one state | 1|
| two states   | 2  |
| three or more states   | 3  |
| Not specified  | null |

* care_site_size_category - annual percentile is calculated based on the total number of reported beds in the system compared to other systems in a given year.

| care_site size categories | values |
| -------- | ------- |
| small | 0 to 30 percentile |
| medium   | 31 to 60 percentile  |
| large  | 61 to 95 percentile |
| extra large | >= 95 percentile |