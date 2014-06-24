These are the main steps to install the OpenQuake Platform on Ubuntu 12.04 LTS in a production environment

## Clone the GitHub repo and sub-modules
```bash
cd ~
git clone http://github.com/gem/oq-platform.git
cd ~/oq-platform
git submodule init
git submodule update
```

## Execute the deployment script
```bash
cd ~
oq-platform/openquakeplatform/bin/deploy.sh --host <serverhost>
```
where ```<serverhost>``` is the FQDN of the server which hosts the installation (i.e. platform.openquake.org)

To see all the ```deploy.sh``` options execute:
```
oq-platform/openquakeplatform/bin/deploy.sh --help
```

## Extra optional steps 

### Change the PostgreSQL configuration

_This must be done if the OpenQuake Platform is used in conjunction with the OpenQuake Engine Server._

On top the `pg_hba.conf` add:

```
local   all             all                                     trust
host    all             all             <cidr-address>          md5
```
Where **&lt;cidr-address&gt;** (i.e.: 10.0.3.0/24) is the network containing the **OpenQuake Engine Server** and the **OpenQuake Platform** servers. If both are installed locally on the same machine the "host" line can be skipped.


In `postgresql.conf` change:

`listen_addresses = '*'`

Then restart PostgreSQL

### Tune local_settings

Customize the ```/etc/openquake/platform/local_settings.py``` as you need; for example add:
```python

EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'localhost'
EMAIL_PORT = 25

DEFAULT_FROM_EMAIL = 'info@mydomain.tld'
THEME_ACCOUNT_CONTACT_EMAIL = 'info@mydomain.tld'
```

### Speedups
To improve the performances see:
* [GeoServer speedups](https://github.com/gem/oq-platform/wiki/GeoServer-speedups)
* [HTTPS using NGiNX and uWSGI](https://github.com/gem/oq-platform/wiki/Using-nginx-and-uWSGI-in-HTTPS)