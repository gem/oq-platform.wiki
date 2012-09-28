To add fixtures for a Django application 

First make a 'fixtures' directory in the root application directory
next set your virtual environment with:

`source /var/lib/geonode/bin/activate`


`cd /var/lib/geonode/src/GeoNodePy/geonode/`


`export DJANGO_SCHEMATA_DOMAIN=<YOURAPPLICATIONNAME>`

then dump the data with:

`python ./manage.py dumpdata --format=json --indent=4 <myapp> > </path/to/myapp/fixtures/initial_data.json>`
