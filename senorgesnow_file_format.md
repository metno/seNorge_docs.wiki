[NetCDF](http://cfconventions.org) file format is used.

Example of ncdump of a file (swepr_2022.nc from 20.12.2022) follows:

```
netcdf swepr_2022 {
dimensions:
	y = 1550 ;
	x = 1195 ;
	time = UNLIMITED ; // (354 currently)
variables:
	double UTM_Zone_33 ;
		UTM_Zone_33:scale_factor_at_central_meridian = 0.9996 ;
		UTM_Zone_33:longitude_of_central_meridian = 15. ;
		UTM_Zone_33:latitude_of_projection_origin = 0. ;
		UTM_Zone_33:false_easting = 500000. ;
		UTM_Zone_33:false_northing = 0. ;
		UTM_Zone_33:_FillValue = -1. ;
		UTM_Zone_33:grid_mapping_name = "transverse_mercator" ;
		UTM_Zone_33:utm_zone_number = 33 ;
		UTM_Zone_33:inverse_flattening = 298.257222101 ;
		UTM_Zone_33:semi_major_axis = 6378137. ;
		UTM_Zone_33:proj4 = "+proj=utm +zone=33 +datum=WGS84 +units=m +no_defs +ellps=WGS84 +towgs84=0,0,0" ;
		UTM_Zone_33:_CoordinateTransformType = "Projection" ;
		UTM_Zone_33:_CoordinateAxisType = "GeoX GeoY" ;
	double lat(y, x) ;
		lat:Name = "lat" ;
		lat:units = "degree_north" ;
		lat:long_name = "latitude" ;
		lat:standard_name = "latitude" ;
	double lon(y, x) ;
		lon:Name = "lon" ;
		lon:units = "degree_east" ;
		lon:long_name = "longitude" ;
		lon:standard_name = "longitude" ;
	float snow_water_equivalent_percentage(time, y, x) ;
		snow_water_equivalent_percentage:_FillValue = NaNf ;
		snow_water_equivalent_percentage:coordinates = "lon lat" ;
		snow_water_equivalent_percentage:name = "swepr" ;
		snow_water_equivalent_percentage:units = "%" ;
		snow_water_equivalent_percentage:standard_name = "snow_water_equivalent_percentage" ;
		snow_water_equivalent_percentage:longname = "snow water equivalent compared to daily normal" ;
		snow_water_equivalent_percentage:grid_mapping = "UTM_Zone_33" ;
	double time(time) ;
                time:Name = "time" ;
		time:long_name = "time" ;
		time:standard_name = "time" ;
		time:calendar = "standard" ;
		time:units = "seconds since 1900-01-01 00:00:00 +00:00" ;
	double x(x) ;
		x:Name = "x" ;
		x:standard_name = "projection_x_coordinate" ;
		x:long_name = "projection_x_coordinate" ;
		x:axis = "X" ;
		x:units = "meters" ;
	double y(y) ;
		y:Name = "y" ;
		y:standard_name = "projection_y_coordinate" ;
		y:long_name = "projection_y_coordinate" ;
		y:axis = "Y" ;
		y:units = "meters" ;

// global attributes:
		:title = "Snow Water Equivalent compared to daily normal 1991-2020" ;
		:institution = "NVE" ;
		:source = "ConvertTo-Grid" ;
		:references = "http://www.nve.no/" ;
		:comment = "Snow Water Equivalent from SeNorge SnowModel v 2.0.1 forced by seNorge2018_v22.09 data. Daily swe value compared to daily normal 1991-2020. Units in percent. (Model evaluation see https://www.the-cryosphere.net/6/1323/2012/tc-6-1323-2012.pdf)" ;
		:Conventions = "CF-1.6" ;
		:NCO = "\"4.5.4\"" ;
		:history_of_appended_files = "Tue Dec 20 10:04:06 2022: Appended file /hdata/grid2/metdata/seNorge2018_v22.09/archive/2022/seNorge2018_20220101.nc had no \"history\" attribute\n" ;
		:history = "Tue Dec 20 10:04:15 2022: ncks -x -v projection_info /hdata/grid/tmp/external_transfer/nve2met_seNorge2018/swepr_2022_tmp5.nc /hdata/grid/tmp/external_transfer/nve2met_seNorge2018/swepr_2022.nc\nTue Dec 20 10:04:13 2022: ncatted -a units,y,o,c,meters /hdata/grid/tmp/external_transfer/nve2met_seNorge2018/swepr_2022_tmp5.nc\nTue Dec 20 10:04:11 2022: ncatted -a units,x,o,c,meters /hdata/grid/tmp/external_transfer/nve2met_seNorge2018/swepr_2022_tmp5.nc\nTue Dec 20 10:04:09 2022: ncatted -a grid_mapping,snow_water_equivalent_percentage,o,c,UTM_Zone_33 /hdata/grid/tmp/external_transfer/nve2met_seNorge2018/swepr_2022_tmp4.nc /hdata/grid/tmp/external_transfer/nve2met_seNorge2018/swepr_2022_tmp5.nc\nTue Dec 20 10:04:06 2022: ncks -A -v UTM_Zone_33 /hdata/grid2/metdata/seNorge2018_v22.09/archive/2022/seNorge2018_20220101.nc /hdata/grid/tmp/external_transfer/nve2met_seNorge2018/swepr_2022_tmp4.nc\nTue Dec 20 10:03:17 2022: ncks --fix_rec_dmn y -O /hdata/grid/tmp/external_transfer/nve2met_seNorge2018/swepr_2022_tmp3.nc /hdata/grid/tmp/external_transfer/nve2met_seNorge2018/swepr_2022_tmp4.nc\nTue Dec 20 10:02:32 2022: ncks --fix_rec_dmn x -O /hdata/grid/tmp/external_transfer/nve2met_seNorge2018/swepr_2022_tmp2.nc /hdata/grid/tmp/external_transfer/nve2met_seNorge2018/swepr_2022_tmp3.nc\nTue Dec 20 10:01:49 2022: ncks -d time,2022-01-01,2022-12-20 -O /hdata/grid/tmp/external_transfer/nve2met_seNorge2018/swepr_2022_tmp1.nc /hdata/grid/tmp/external_transfer/nve2met_seNorge2018/swepr_2022_tmp2.nc\nInitial" ;
}

```