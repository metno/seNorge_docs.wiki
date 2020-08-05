
* [Latest production](http://thredds.met.no/thredds/catalog/senorge/seNorge_2018/Latest/catalog.html) (daily updates)
   * Latest 90 days
   * Data sources: the Norwegian Meteorological Institute’s Climate Database, the Swedish Meteorological and Hydrological Institute Open Data API, the Finnish Meteorological Institute open data API.

* [Archive, version 18.12](http://thredds.met.no/thredds/catalog/senorge/seNorge_2018/Archive/catalog.html)  
   * 1 file per year. 
   * Historical Archive version 18.12
      * date of creation: Dec 2018
      * Data sources: the Norwegian Meteorological Institute’s Climate Database, European Climate Assessment and Dataset (ECA&D).
   * Provisional archives for 2018 and 2019
       * Years 2018 and 2019 files include the provisional analyses. In practice, they are two big files where all the analyses created for [Latest production](http://thredds.met.no/thredds/catalog/senorge/seNorge_2018/Latest/catalog.html) are stored
       * The plan is to prepare a seNorge_2018 archive version 20.06 by June 2020 with a stable historical archive for 1957-2019.
       * **IMPORTANT**: there is a temporary problem with the file [seNorge2018_2019.nc](http://thredds.met.no/thredds/catalog/senorge/seNorge_2018/Archive/catalog.html?dataset=senorge/seNorge_2018/Archive/seNorge2018_2019.nc), please have a look at this [issue](https://github.com/metno/seNorge_docs/issues/2)

* [Indices, version 18.12](http://thredds.met.no/thredds/catalog/senorge/seNorge_2018/indices/catalog.html)
   * Climate Indices  recommended by the CCl/CLIVAR/JCOMM Expert Team on Climate Change Detection and Indices ([ETCCDI](http://www.clivar.org/organization/etccdi/etccdi.php)). More details on the calculation of the indices can be found [here](http://surfobs.climate.copernicus.eu/userguidance/indicesdictionary.php).

seNorge_2018 archive on the MET lustre file system is ``/lustre/storeB/project/metkl/senorge2/thredds/seNorge/seNorge_2018``

New stuff
=========


MET Norway's THREDDS server
----------------------------

| directory | description |
|-----------|-------------|
| [Archive](http://thredds.met.no/thredds/catalog/senorge/seNorge_2018/Archive/catalog.html) | 1 file per year. From 1957 to 2019: Historical Archive version 20.05. From 2020 onward: operational (provisional) archive. Daily updates. |
| [Latest](http://thredds.met.no/thredds/catalog/senorge/seNorge_2018/Latest/catalog.html) | 1 file per day. Latest 90 days. Daily updates.|
| [indices](http://thredds.met.no/thredds/catalog/senorge/seNorge_2018/indices/catalog.html) | source: Historical Archive version 18.12. 1 file per index. Climate Indices recommended by the CCl/CLIVAR/JCOMM Expert Team on Climate Change Detection and Indices ([ETCCDI](http://www.clivar.org/organization/etccdi/etccdi.php)). More details on the calculation of the indices can be found [here](http://surfobs.climate.copernicus.eu/userguidance/indicesdictionary.php). |


Zenodo
------

Zenodo is used to store and distribute historical archives.
The available versions are listed in the [Variables](https://github.com/metno/seNorge_docs/wiki/Variables) page.
The datasets can be accessed by clicking on the corresponding DOI.


Lustre (for MET Norway's internal use only)
-------------------------------------------

| data source | path |
|-------------|-------------|
| operational archive version 20.05 | /lustre/storeB/project/metkl/senorge2/archive/seNorge_2018_v20_05/operational |
| historical archive version 20.05 | /lustre/storeB/project/metkl/senorge2/archive/seNorge_2018_v20_05/archive_1957_2019 |
| operational archive version 18.12 |  /lustre/storeB/project/metkl/senorge2/archive/seNorge_2018 |
| historical archive version 18.12 | /lustre/storeB/project/metkl/senorge2/archive/seNorge_2018_v18_12/archive_1957_2017 |

See also the README file at /lustre/storeB/project/metkl/senorge2/archive/seNorge_2018_v20_05

