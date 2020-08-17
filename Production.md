Job scheduler (version 20.05)

Daily updates
-------------

| time | VAR | create the gridded field for ... | 
|------|-----|-------------------------|
| 03:00 UTC | TG | yesterday |
| 04:30 UTC | RR | yesterday |
| 06:35 UTC, 07:35 UTC , 08:35 UTC | TG | today |
| 07:45 UTC, 08:45 UTC , 09:45 UTC | RR | today |
| 10:00 UTC | TN | yesterday |
| 10:00 UTC | TX | yesterday |
| 18:35 UTC, 19:35 UTC , 20:35 UTC | TN | today | 
| 18:35 UTC, 19:35 UTC , 20:35 UTC | TX | today |
| 21:00 UTC | TG | 7 days ago |
| 22:45 UTC | RR | 7 days ago |
| 23:00 UTC | TX | 7 days ago |
| 23:00 UTC | TN | 7 days ago |

Notes:

* the production runs several times to take into account delays in the collection of observations
* RR depends on TG
* TN and TX are checked such that TX is always greater than TN

Additional tasks

* each day, at 01:00 UTC, files older than 90 days are removed from the daily updates on thredds
* each day, at 12:00 UTC and 23:00 UTC, the daily files for the current year are appended to the annual file in the Archive

Old Documentation (not valid anymore)
=====================================

Job scheduler (version 18.12)

Daily updates
-------------

| time | VAR | create the gridded field for ... | 
|------|-----|-------------------------|
| 05:30 UTC | TG | yesterday |
| 05:45 UTC | RR | yesterday |
| 06:30 UTC, 07:30 UTC , 08:30 UTC | TG | today |
| 06:45 UTC, 07:45 UTC , 08:45 UTC | RR | today |
| 17:30 UTC | TN | yesterday |
| 17:30 UTC | TX | yesterday |
| 18:30 UTC, 19:30 UTC , 20:30 UTC | TN | today | 
| 18:30 UTC, 19:30 UTC , 20:30 UTC | TX | today |

Notes:

* the production runs several times to take into account delays in the collection of observations
* RR depends on TG
* TN and TX are checked such that TX is always greater than TN

Additional tasks

* each day, at 01:00 UTC, files older than 90 days are removed from the daily updates on thredds
* each day, at 12:00 UTC and 23:00 UTC, the daily files for the current year are appended to the annual file in the Archive