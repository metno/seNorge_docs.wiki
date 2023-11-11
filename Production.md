Job scheduler (version 23.11)

Regular Daily updates
---------------------

| time | VAR | create the gridded field for ... | 
|------|-----|-------------------------|
| 03:00 UTC | TG | yesterday |
| 04:30 UTC | RR | yesterday |
| 06:35 UTC, 07:35 UTC , 08:35 UTC | TG | today |
| 07:45 UTC, 08:45 UTC , 09:45 UTC | RR | today |
| 10:00 UTC | TN | yesterday |
| 10:00 UTC | TX | yesterday |
| 18:35 UTC, 19:35 UTC , 21:35 UTC | TN | today | 
| 18:35 UTC, 19:35 UTC , 21:35 UTC | TX | today |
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
* If necessary, operational production may be rerun at irregular times throughout the day to eliminate any erroneous observations that might affect the spatial analysis.