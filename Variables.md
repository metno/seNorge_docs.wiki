
Historical Archive version 20.05 (available on Zenodo, click on the DOIs. Daily updates still under production, refer to version 18.12)
----------------------------------------------------------------------------------

| VAR | nc | description | Time period | DOI | daily updates |  unit |
|-----|----|-------------|------------------------------|-------------|---------------|-------|
| TG  | tg |Mean temperature (yesterday at 06 UTC / today at 06 UTC) | 1957-2019 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3923706.svg)](https://doi.org/10.5281/zenodo.3923706) | 2020-01-01, today| Celsius degrees |
| TX  | tx | Maximum temperature (yesterday at 18 UTC / today at 18 UTC)  | 1957-2019 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3923700.svg)](https://doi.org/10.5281/zenodo.3923700) | 2020-01-01, today | Celsius degrees |
| TX alt | txa | Maximum temperature without checking for consistency with TG/TN  | 1957-2019 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3923700.svg)](https://doi.org/10.5281/zenodo.3923700) | none | Celsius degrees |
| TN  | tn | Minimum temperature (yesterday at 18 UTC / today at 18 UTC)  | 1957-2019 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3923697.svg)](https://doi.org/10.5281/zenodo.3923697) | 2020-01-01, today | Celsius degrees |
| TN alt | tna | Minimum temperature without checking for consistency with TG/TX | 1957-2019 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3923697.svg)](https://doi.org/10.5281/zenodo.3923697) | none | Celsius degrees |
| RR  | rr | Daily total of precipitation (precipitation day definition: yesterday at 06 UTC / today at 06 UTC)  | 1957-2019 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3923703.svg)](https://doi.org/10.5281/zenodo.3923703) | 2020-01-01, today | mm/day |
| RR alt | rra | Daily total of precipitation without adjustment for the wind undercatch | 1957-2019 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3923703.svg)](https://doi.org/10.5281/zenodo.3923703) | none | mm/day |


Historical Archive version 18.12 (produced in December 2018)
------------------------------------------------------------

| VAR | nc | description | Time period | DOI | daily updates |  unit |
|-----|----|-------------|------------------------------|-------------|---------------|-------|
| TG  | tg |Mean temperature (yesterday at 06 UTC / today at 06 UTC) | 1957-2017 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.2023997.svg)](https://doi.org/10.5281/zenodo.2023997) | 2018-01-01, today| Celsius degrees |
| TX  | tx | Maximum temperature (yesterday at 18 UTC / today at 18 UTC)  | 1957-2017 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.2559372.svg)](https://doi.org/10.5281/zenodo.2559372) | 2019-06-25, today | Celsius degrees |
| TN  | tn | Minimum temperature (yesterday at 18 UTC / today at 18 UTC)  | 1957-2017 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.2559354.svg)](https://doi.org/10.5281/zenodo.2559354) | 2019-06-25, today | Celsius degrees |
| RR  | rr | Daily total of precipitation (precipitation day definition: yesterday at 06 UTC / today at 06 UTC)  | 1957-2017 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.2082320.svg)](https://doi.org/10.5281/zenodo.2082320) | 2018-01-01, today | mm/day |

Notes
-----

* "nc" is the abbreviation used in the netcdf files
* The observations undergo an automatic quality control procedure [TITAN](https://github.com/metno/TITAN).
* The precipitation observations are adjusted for the wind-induced undercatch