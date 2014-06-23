These are the main steps to install the OpenQuake Platform on Ubuntu 12.04 LTS in a production environment

## Install the base dependencies
```bash
sudo apt-get update
sudo apt-get install python-pip imagemagick xmlstarlet
sudo pip install Pillow==2.3.1 --no-deps
sudo pip install South==0.8.4 --no-deps
sudo pip install django-photologue==2.6.1 --no-deps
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