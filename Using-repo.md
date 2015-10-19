All packages can be found in this [repository](http://nextgis.ru/programs/centos/), to use: copy to file [nextgis.repo](http://nextgis.ru/programs/centos/nextgis.repo) to  */etc/yum.repos.d*:

    wget http://nextgis.ru/programs/centos/nextgis.repo -O /etc/yum.repos.d/nextgis.repo

Add repo with latest version of Boost libraries (needs for pgRouting at least):

    wget http://repo.enetres.net/enetres.repo -O /etc/yum.repos.d/enetres.repo

Add repo with GDAL and other geospatial software:

    yum install epel-release

Add repo with PosgreSQL and PostGIS and install them (needs for pgRouting) as it is described in this [manual](https://trac.osgeo.org/postgis/wiki/UsersWikiPostGIS21CentOS6pgdg).

Now you can install packages, all required dependencies will be taken from other repos. For example to install pgRouting:

    yum install pgrouting_94