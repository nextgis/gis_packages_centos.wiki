All packages can be found in this [repository](http://nextgis.ru/programs/centos/), to use: copy to file [nextgis.repo](http://nextgis.ru/programs/centos/nextgis.repo) to  */etc/yum.repos.d*:

    wget http://nextgis.ru/programs/centos/nextgis.repo -O /etc/yum.repos.d/nextgis.repo

Now you can install packages, all required dependencies will be taken from other repos.

For example to install pgRouting:

    yum install pgrouting_94