Welcome to the aurora wiki!


## in devel (MAC)

* brew install zmq
* sudo pecl install zmq-beta <-- dont work

http://zeromq.org/bindings:php but use https://github.com/alexat/php-zmq instead

# to add an instance
2. In the developer machine:
  * `git remote add web ssh://inikoo@server.example.com/home/inikoo/website.git`
  * `git push web +master:refs/heads/master`   
3. Then to update the public we site do:
 * `git push web`


## in production (Ubuntu)

* adduser websocket <--?? maybe not
* a2enmod proxy_wstunnel ;a2enmod proxy ;a2enmod proxy proxy_http
* apt-get install libzmq3-dev
* sudo pecl install zmq-beta (No need ->>>add extension=zmq.so   to /etc/php/7.2/cli/php.ini)
* [Install composer](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-composer-on-ubuntu-18-04)  
* go instance dir and:
`composer update`
* [Install redis](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-redis-on-ubuntu-18-04)
* [Install memcached](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-memcached-on-ubuntu-16-04)
* sudo apt-get install php7.2-intl gearman-job-server php7.2-gearman  supervisor php-gettext php-soap

sudo apt install pngcrush libjpeg-progs jpegoptim gifsicle

##  Create a fork
* add user fork
sudo adduser fork www-data  <-- add fork to www-data group

* sudo sudovi and and the following line:
fork   ALL=NOPASSWD:/usr/sbin/service supervisor *

* grunt deploy_fork_external_libs; grunt deploy_fork_composer; grunt deploy_qfork
* in fork user directory:
** mkdir keyring;cd keyring; 
 ln -s /home/inikoo/sk.au/keyring/dns.php dns.AWEU.php
 ln -s /home/inikoo/sk.au/keyring/key.php key.AWEU.php




##  Create a new instance
* Get aurora sources:

mkdir sk.au
sudo chgrp -R www-data sk.au
sudo chmod g+s sk.au
sudo chmod u+s sk.au


1.  Set up git in production
  * `mkdir inikoo.git && cd inikoo.git`
 * `git init --bare`

1. If document root is `/home/inikoo/sk.au`. Create the hook inside the repo `jed hooks/post-receive` and write: 
>   `#!/bin/sh` <br>
>   `GIT_WORK_TREE=/home/inikoo/sk.au.com git checkout -f

sudo chgrp -R www-data sk.
sudo chmod g+s inikoo
sudo chmod u+s inikoo

`




1. in keyring/ deal with:  dns.php & key.php

sudo chown -R inikoo sk.au

sudo chgrp -R www-data sk.au

sudo chmod g+s sk.au

sudo chmod u+s sk.au


composer update
cd EcomB2B
composer update

==== Is the following instructions still needed???

1. add grp apache for all files
1. create and g+w for:
    * server_files/smarty/templates_c
    * server_files/smarty/cache
    * server_files/tmp
    * server_files/pdf_tmp
    * external_libs/mpdf/tmp




for EcomB2B

cd EcomB2B

mkdir server_files

cd server_files/

mkdir smarty

cd smarty

mkdir cache; mkdir config; mkdir templates_c;

cd ../

mkdir tmp

sudo chgrp -R www-data *

sudo chmod g+w smarty/templates_c

sudo chmod g+w smarty/cache

sudo chmod g+w  tmp

// tmp in pdf
cd external_libs/mpdf
mkdir tmp
sudo chmod g+w tmp

### image DB
sudo chgrp www-data img
sudo chmod g+w img
cd app_files; php create_img_directories.php
cd ..
sudo chgrp www-data -R db
sudo chgrp www-data -R cache




## Elasticsearch

* https://www.howtoforge.com/tutorial/ubuntu-elastic-stack/

instead of gnix use apache for the reverse proxy

* https://www.techrepublic.com/article/how-to-setup-a-reverse-proxy-on-ubuntu-server-18-04/
* https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-18-04

to secure kibaba
`htpasswd -c /etc/apache2/.htpasswd inikoo`

the Apache2 virtual host conf file like like

```
<VirtualHost *:80>
        ServerName kib.inikoo.com
        ServerAdmin raul@inikoo.com
        ProxyPreserveHost On
        ProxyPass / http://127.0.0.1:5601/
        ProxyPassReverse / http://127.0.0.1:5601/

        <Location />
        AuthType Basic
        AuthName "Restricted Content"
        AuthUserFile /etc/apache2/.htpasswd
        Require valid-user
        </Location>


        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>
```

The private key should be in the PKCS8 format and with the correct permissions check below
https://www.itzgeek.com/how-tos/linux/debian/how-to-setup-elk-stack-on-debian-9-debian-8.html










