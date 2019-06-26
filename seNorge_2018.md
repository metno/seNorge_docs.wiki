Variables
=========

| VAR | description | historical archive (v 18.12) | v 18.12 DOI | daily updates |  unit |
|-----|-------------|------------------------------|-------------|---------------|-------|
| TG  | Mean temperature (yesterday at 06 UTC / today at 06 UTC) | 1957-2017 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.2023997.svg)](https://doi.org/10.5281/zenodo.2023997) | 2018-01-01, today| Celsius |
| TX  | Maximum temperature (yesterday at 18 UTC / today at 18 UTC)  | 1957-2017 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.2559372.svg)](https://doi.org/10.5281/zenodo.2559372) | 2019-06-25, today | Celsius |
| TN  | Maximum temperature (yesterday at 18 UTC / today at 18 UTC)  | 1957-2017 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.2559354.svg)](https://doi.org/10.5281/zenodo.2559354) | 2019-06-25, today | Celsius |
| RR  | Daily total of precipitation (precipitation day definition: yesterday at 06 UTC / today at 06 UTC)  | 1957-2017 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.2082320.svg)](https://doi.org/10.5281/zenodo.2082320) | 2018-01-01, today | mm/day |

* The observations undergo an automatic quality control procedure [TITAN](https://github.com/metno/TITAN).
* The precipitation observations are adjusted for the wind-induced undercatch, the correction is inspired by the work of [Wolff et al, 2015 HESS](https://www.hydrol-earth-syst-sci.net/19/951/2015/).


* [Latest production](http://thredds.met.no/thredds/catalog/senorge/seNorge_2018/Latest/catalog.html) or "daily updates"
   * Latest 90 days
   * Data sources: the Norwegian Meteorological Institute’s Climate Database, the Swedish Meteorological and Hydrological Institute Open Data API, the Finnish Meteorological Institute open data API.

* [Archive, version 18.12](http://thredds.met.no/thredds/catalog/senorge/seNorge_2018/Archive/catalog.html)  
   * 1 file per year. 
   * Historical Archive version 18.12
      * date of creation: Dec 2018
      * Data sources: the Norwegian Meteorological Institute’s Climate Database, European Climate Assessment and Dataset (ECA&D).
   * Provisional archives for 2018 and 2019
       * Years 2018 and 2019 files includes the provisional analyses.
       * The plan is to prepare a seNorge2018 archive version 19.12 by the end of 2019 with a stable historical archive for 1957-2018.
