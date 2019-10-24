https://flywaydb.org

* `wget -qO- https://repo1.maven.org/maven2/org/flywaydb/flyway-commandline/6.0.7/flyway-commandline-6.0.7-linux-x64.tar.gz | tar xvz && sudo ln -s `pwd`/flyway-6.0.7/flyway /usr/local/bin`

* `mv flyway-6.0.7 db_deployment`
* `cd db_deployment`
* Set up the configuration files in conf
* `rm conf/flyway.conf`
* `rm -rf sql`
* link the db versioning (AUDIR/appfiles/db_changelog) to sql directory 
