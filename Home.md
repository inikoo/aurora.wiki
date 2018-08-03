Welcome to the aurora wiki!

things to do for new instance
* Get aurora sources:
1.  Set up git in production
  * `mkdir inikoo.git && cd inikoo.git`
 * `git init --bare`
1. If document root is `/var/www/example.com`. Create the hook inside the repo `jed hooks/post-receive` and write: 

>   `#!/bin/sh` <br>
>   `GIT_WORK_TREE=/var/www/example.com git checkout -f`


2. In the developer machine:
  * `git remote add web ssh://inikoo@server.example.com/home/inikoo/website.git`
  * `git push web +master:refs/heads/master`   
3. Then to update the public we site do:
 * `git push web`

1. in conf/ deal with:  dns.php & key.php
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


# Ratchet 

## in devel (MAC)

* brew install zmq
* sudo pecl install zmq-beta

## in production (Ubuntu)

* adduser websocket <--?? maybe not
* a2enmod proxy_wstunnel ;a2enmod proxy ;a2enmod proxy proxy_http
* apt-get install libzmq3-dev
* sudo pecl install zmq-beta (No need ->>>add extension=zmq.so   to /etc/php/7.2/cli/php.ini)
* [Install composer](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-composer-on-ubuntu-18-04)  



