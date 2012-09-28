In this tutorial we will modify a postgres table then take data from a sql table and convert it to a shape file with pgsql2shp, then to a Geotiff with GDAL_Rasterize. 
This is related to bug: https://bugs.launchpad.net/openquake/+bug/952806

* Note, I am not directly converting the sql to Geotiff because the shapefile is used to identify the GeoTiffs bounding box. This could be done directly by using a PostGIS script to capture the tables Geometry extent, but I have chosen not to go that route.

The table I am using in my database has lat and long coordinates, so the first step in my case is to add a geometry column and  populate it using PostGIS.
First I will add a Geometry column (please note that you must have a POSTGIS spatially enabled DB to do this)

`SELECT AddGeometryColumn ('gem','pop_vals_jpn','the_geom',4326,'POINT',2);`

then populate the geometry column from the lat log columns with: 

`update gem.pop_vals_jpn
set
the_geom=geomfromtext('POINT(' || lon || ' ' || lat || ')',4326);`

Next I created two new tables one for Urban and one for Rural pop values with:

`CREATE TABLE gem.pop_vals_che_rural
(
  lat double precision,
  lon double precision,
  pop_value double precision,
  is_urban boolean,
  the_geom geometry,
  CONSTRAINT enforce_dims_the_geom CHECK (st_ndims(the_geom) = 2),
  CONSTRAINT enforce_geotype_the_geom CHECK (geometrytype(the_geom) = 'POINT'::text OR the_geom IS NULL),
  CONSTRAINT enforce_srid_the_geom CHECK (st_srid(the_geom) = 4326)
)
WITH (
  OIDS=FALSE
);
ALTER TABLE gem.pop_vals_che_rural
  OWNER TO geonode;
`

and populate them with data:

`INSERT INTO gem.pop_vals_che_rural(
SELECT
	    lon,
	    lat,
            pop_value, 
            is_urban, 
            the_geom
FROM gem.pop_vals_che
WHERE is_urban = FALSE
            );`

Next convert the sql table to a shapefile:

`pgsql2shp -u geonode geonode_temp gem.pop_vals_jpn  pop_vals_jpn`

than make a geotiff:

`gdal_rasterize -a pop_value -ts 360 180 -te 7 46.85 18.40 37.77 -l pop_vals_jpn pop_vals_jpn.shp test_jpn.tif`

here is the final result:

[[https://benwyss.files.wordpress.com/2012/04/screen-shot-2012-04-06-at-12-03-35-pm.png]]

and then styled with GeoServer:

[[https://benwyss.files.wordpress.com/2012/04/screen-shot-2012-04-06-at-12-03-54-pm1.png]]