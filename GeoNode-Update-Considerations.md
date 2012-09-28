GeoNode update considerations 

we would like to see GeoNode updated to Ubuntu 12.04 because:

we want to move to Postgres 9.1 to be in better compatibility with the OpenQuake engine database.

we want to move to Django 1.4 This will support better logging for Django and offer support for Django-South 0.7.4.

we want to move to Django-South 0.7.4, this will (allegedly) solve the issue of creating a schema migration in the correct order. 

Django version < 1.3 will allow us to use the function direct_to_template to pass the RequestContext directly thought MEDIA_URL... allowing us to render css for static webpages. 