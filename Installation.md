# Install prerequisites
## PostgreSQL with PostGIS
### Windows
Install PostgreSQL version 9.6 or higher. PostgreSQL distributions can be downloaded from [here](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads).
Install PostGIS for PostgreSQL 9.6, version 2.3 or higher. PostGIS distributions can be downloaded from [here](http://download.osgeo.org/postgis/windows/pg96/).
### Linux (CentOS)
#### Update the RPM package
```
sudo rpm -ivh https://yum.postgresql.org/9.6/redhat/rhel-7.3-x86_64/pgdg-centos96-9.6-3.noarch.rpm
```
#### Update packages
```
sudo yum update
```
#### Install Postgres
```
sudo yum install postgresql96 postgresql96-server postgresql96-libs postgresql96-contrib postgresql96-devel
```
#### Initialize the DB
```
sudo /usr/pgsql-9.6/bin/postgresql96-setup initdb
```
Check content of pg_hda.conf [/var/lib/pgsql/9.6/data/pg_hba.conf] for:
```
host    all             all             all                 md5
```
if not exist, add it.


#### Start the Postgres service
```
sudo systemctl enable postgresql-9.6.service
sudo systemctl start postgresql-9.6.service 
```
#### Install PostGis
```
sudo yum install postgis2_96
```

## Install Docker
### Windows
See [Docker site](https://docs.docker.com/docker-for-windows/install/) for installation instructions.
### Linux
```
sudo yum install docker
```
# Build from sources:
1. Make the $TAO_ROOT directory for the solution (i.e. /opt/tao).
2. Open a console/terminal into the $TAO_ROOT folder.
3. Clone the repositories:
```
git clone https://github.com/tao-org/tao-core.git
git clone https://github.com/tao-org/tao-plugins.git
git clone https://github.com/tao-org/tao-services.git
git clone https://github.com/tao-org/tao-web-ui.git
```
  3.1. prepare DB:
```
   go to: 
      "tao-core/tao-persistence/src/main/resources/tao-before-compile/"
   and run:
      ./prepare_tao_role.sh -u tao_DB_install_role -p tao_DB_install_role_password -f -d
```

4. Build the projects:
```
cd tao-core
mvn install -DskipTests=true
cd ../tao-plugins
mvn install -DskipTests=true
cd ../tao-services
mvn install -DskipTests=true
```
7. Go into $TAO_ROOT/tao-core/tao-core-kit/target/tao-core-{tao.version}/tao-core/config
8. Modify 'tao.properties' file to match your:
	- database connection:
		`spring.datasource.url = jdbc:postgresql://<postgres_host>:5432/taodata?stringtype=unspecified`
		(if PostgreSQL is installed on the same machine, leave localhost)
	- root location of the TAO workspaces:
		`product.location = /mnt/tao/workspaces`
	- location to unpack docker images:
		`tao.docker.images = /mnt/tao/docker`

9. Go to $TAO_ROOT/tao-core/tao-core-kit/target/tao-core-{tao.version}/tao-core/bin and execute the appropriate launch script:
```
./start.sh
```
or, on Windows:
```
start.bat
```
10. Open a web browser and navigate to:
```
http://localhost:8080/ui/login.html
```
The default admin credentials are:
	user = admin
	pass = admin