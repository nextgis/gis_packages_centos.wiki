Building packages
======================

1. Create user which will handle building:

        useradd rpmbuild
        su - rpmbuild
        cd

2. Create folder structure for building:

        rpmdev-setuptree

3. Put sources into SOURCE folder (for example):

        wget http://download.osgeo.org/mapserver/mapserver-6.4.1.tar.gz 

4. Put spec-file in SPECS folder. This file can found on the internet or created/adapted (the most difficult part):

        nano mapserver.spec

5. Change directory to SPECS:

        rpmbuild -ba --target=x86_64 mapserver.spec

6. If CMake cannot find PostgreSQL, check utility `pg_config`. The following command can help you:

        ln -s /usr/pgsql-9.4/bin/pg_config /usr/local/sbin/pg_config

7. Check that package installs correctly - go to RPMS/x86_64 and install it:

        rpm -ivh mapserver-6.4.1-0.el6.x86_64.rpm

8. Ready packages can be put together in the repository, [more](http://wiki.centos.org/HowTos/CreateLocalRepos)

Notes
-----
        
* spec-files are located inside *.src.rpm
* Boost v1.55 from [enetres](http://repo.enetres.net/) was used for building. This library is used by Mapnik and CGAL (to build pgRouting).
* PostgreSQL 9.3 from [this](http://yum.postgresql.org/9.3/redhat/rhel-6-x86_64/pgdg-centos93-9.3-1.noarch.rpm) repo, [more](http://wiki.postgresql.org/wiki/YUM_Installation).
* PostGIS 2.1, from [here](http://trac.osgeo.org/postgis/wiki/UsersWikiPostGIS21CentOS6pgdg)
* All packages can be found in this [repository](http://nextgis.ru/programs/centos/), to use: copy to file [nextgis.repo](http://nextgis.ru/programs/centos/nextgis.repo) to  */etc/yum.repos.d*. Now you can install packages, all required dependencies will be taken from other repos.

For example to install mapnik-python:

    yum install mapnik-python