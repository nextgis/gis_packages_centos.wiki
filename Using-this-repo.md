All packages ([list](https://github.com/nextgis/gis_packages_centos/blob/master/README.md)) can be found in this [repository](http://nextgis.ru/programs/centos/), to use: 

Copy file [nextgis.repo](http://nextgis.ru/programs/centos/nextgis.repo) to  */etc/yum.repos.d*:

    wget http://nextgis.ru/programs/centos/nextgis.repo -O /etc/yum.repos.d/nextgis.repo

Add repo with latest version of Boost libraries (needs for pgRouting at least):

    wget http://repo.enetres.net/enetres.repo -O /etc/yum.repos.d/enetres.repo

Add repo with GDAL and other geospatial software:

    yum install epel-release

Add repo with PosgreSQL and PostGIS and install them (required for pgRouting) as it is described in this [manual](https://trac.osgeo.org/postgis/wiki/UsersWikiPostGIS21CentOS6pgdg).

Now you can install packages, all required dependencies will be taken from other repos. For example to install pgRouting 2.1.0:

    yum install pgrouting_94