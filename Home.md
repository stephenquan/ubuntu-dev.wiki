Welcome to the ubuntu-dev wiki!

```bash
# cannot find -lGL
sudo apt-get install libglu1-mesa-dev
```

```bash
# install NodeJS
sudo apt-get install nodejs
sudo apt-get install npm
```

```bash
# Install Apache
# Reference: https://www.digitalocean.com/community/tutorials/how-to-set-up-mod_rewrite-for-apache-on-ubuntu-14-04
sudo apt-get install apache2
sudo a2enmod rewrite
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod userdir
sudo service apache2 restart
```

```bash
cat >> /var/www/html/.htaccess <EOF
RewriteEngine on
RewriteRule ^jenkins(|/.*)$ http://localhost:8080/jenkins$1 [P]
EOF
```