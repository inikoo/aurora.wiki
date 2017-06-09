How to create new webpage

In cloudflare:

1. Change DNS to 213.136.75.193 
1. Create rule http://\*awgifts.sk\* Always use HTTPS

In server (213.136.75.193)

cd /etc/apache2/sites-available/



    <VirtualHost *:80>
    ServerAdmin webmaster@localhost
    ServerName hipangels.com
    ServerAlias www.hipangels.com
    DocumentRoot /home/inikoo/ha

    <IfModule php5_module>
        php_value newrelic.appname "Ecom"
    </IfModule>


    <Directory />
    Require all granted
    Options FollowSymLinks
    AllowOverride All
    </Directory>

    <Directory /home/inikoo/ha/>
    Options Indexes FollowSymLinks MultiViews
    AllowOverride All
    Order allow,deny
    allow from all
    </Directory>

    ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/
    <Directory "/usr/lib/cgi-bin">
    AllowOverride None
    Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
    Order allow,deny
    Allow from all
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error.log

    # Possible values include: debug, info, notice, warn, error, crit,
    # alert, emerg.
    LogLevel warn

    CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>