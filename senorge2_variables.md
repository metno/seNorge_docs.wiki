Input variables from the Norwegian’s Climate Database (KDVH)
============================================================

| VAR | description | unit |
|-----|-------------|------|
| TAMRR | Mean temperature (06-06 utc): arithmetic mean of 24 hourly values or a formula based mean value computed from fewer observations (06-06 utc) | Celsius |
| RR | Daily total of precipitation (precipitation day 06-06 utc) | mm |
| RR_1 | hourly accumulated precipitation | mm |
| TA |Air temperature at time of observation | Celsius |

seNorge2 Products
-----------------

| VAR | description | Input | Time range | unit | 2.0 | 2.1 |
|-----|-------------|-------|------------|------|-----|-----|
| TEMP1d | Mean temperature (yesterday at 06 / today at 06 UTC) | TAMRR | 1957.01.01 - | Celsius | x | x |
| TEMP1h | Air temperature at time of observation (hourly sampling rate) | TA | 2010.01.01 - | Celsius | x |  |
| TEMP1d24h | Mean temperature (yesterday at 06 / today at 06 UTC) | TAMRR, TEMP1h | 2010.01.01 - | Celsius | x |  |
| PREC1d | Daily total of precipitation (precipitation day definition: yesterday at 06 UTC / today at 06 UTC)  | RR | 1957.01.01 - | mm| x | x |
| PRECcor1d | Daily total of precipitation with exposure correction (precipitation day definition: yesterday at 06 UTC / today at 06 UTC) | RR, TEMP1d | 1957.01.01 - | mm | x |  |
| PREC1hRT | Amount of precipitation in 1 hour (for real-time applications) | RR1 | 2010.01.01 - | mm | x |  |
| PREC1h | Amount of precipitation in 1 hour (consistent with the daily total of precipitation) | RR1, PREC1d, PREC1hRT | 2010.01.01 - | mm | x |  |
| PREC3hRT | Amount of precipitation in 3 hour (for real-time applications) | RR1 | 2010.01.01 - | mm | x |  |
| PREC3h | Amount of precipitation in 3 hour (consistent with the daily total of precipitation) | RR1, PREC1d, PREC3hRT | 2010.01.01 - | mm | x |  |

Post-Processed (time aggregated) variables
------------------------------------------

| VAR | description | Input | Time range | unit | 2.0 | 2.1 |
|-----|-------------|-------|------------|------|-----|-----|
| TEMP1w | (Weekly) mean temperature ( (today-6days) at 06 - today at 06 UTC) | TEMP1d | 1957.01.07 - | Celsius| x | |
| TEMP1m | Monthly mean temperature | TEMP1d | 1957.01 - | Celsius| x | |
| TEMP1a | Annual mean temperature | TEMP1d | 1957 - | Celsius| x | |
| PREC1w | (Weekly) total precipitation ( (today-6days) at 06 - today at 06 UTC) | PREC1d | 1957.01.07 - | mm| x | |
| PREC1m | Monthly total precipitation | PREC1d | 1957.01 - | mm| x | |
| PREC1a | Annual total temperature | PREC1d | 1957 - | mm | x | |
| PRECcor1w | (Weekly) total precipitation, exposure corr ( (today-6days) at 06 - today at 06 UTC) | PRECcor1d | 1957.01.07 - | mm| x | |
| PRECcor1m | Monthly total precipitation, exposure corr | PRECcor1d | 1957.01 - | mm| x | |
| PRECcor1a | Annual total temperature, exposure corr | PRECcor1d | 1957 - | mm| x | |