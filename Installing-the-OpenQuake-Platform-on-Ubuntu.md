These are the main steps to install the OpenQuake Platform on Ubuntu 12.04 LTS using the Django development server

## Install the base dependencies

```bash
sudo apt-get install build-essential python-dev python-imaging python-virtualenv git postgresql-9.1 postgresql-server-dev-9.1 postgresql-9.1-postgis openjdk-6-jre libxml2 libxml2-dev libxslt1-dev libxslt1.1 libblas-dev liblapack-dev curl wget xmlstarlet imagemagick gfortran
```

## Change the PostgreSQL configuration

On top the `pg_hba.conf` add:

```
local   all             all                                     trust
host    all             all             <cidr-address>          md5
```
Where **&lt;cidr-address&gt;** (i.e.: 10.0.3.0/24) is the network containing the **OpenQuake Engine Server** and the **OpenQuake Platform** servers. If both are installed locally on the same machine the "host" line can be skipped.


In `postgresql.conf` change:

`listen_addresses = '*'`

Then restart PostgreSQL

## Clone the GitHub repo and sub-modules
```bash
git clone http://github.com/gem/oq-platform.git
cd ~/oq-platform
git submodule init
git submodule update
```

## Create the virtualenv
```bash
cd ~/oq-platform
virtualenv platform-env
. platform-env/bin/activate
```

## Install the software local dependencies
```bash
cd ~/oq-platform
# Workaround for https://github.com/scipy/scipy/pull/453
pip install numpy==1.6.1
pip install -e openquakeplatform
```

## Execute bootstrap
```bash
cd ~/oq-platform/openquakeplatform
fab bootstrap
```
And follow given instructions. At the end
```bash
fab stop
```

## Adjust the python configuration
```bash
cd ~/oq-platform/openquakeplatform/openquakeplatform
vim local_settings.py
```

## Start GeoServer and Django webserver
```bash
fab start
```