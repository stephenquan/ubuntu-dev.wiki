Welcome to the ubuntu-dev wiki!

```bash
# cannot find -lGL
sudo apt-get install libglu1-mesa-dev
```

```bash
# install NodeJS
sudo apt-get install nodejs-legacy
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
sudo vim /etc/apache2/mods-enabled/userdir.conf # See below
sudo service apache2 restart
```

```bash
cat >> /var/www/html/.htaccess <EOF
RewriteEngine on
RewriteRule ^jenkins(|/.*)$ http://localhost:8080/jenkins$1 [P]
EOF
```

```
sudo vi /etc/apache2/mods-enabled/userdir.conf

<IfModule mod_userdir.c>
        UserDir public_html
        UserDir disabled root

        <Directory /home/*/public_html>
                AllowOverride All
                Options MultiViews Indexes SymLinksIfOwnerMatch
                <Limit GET POST OPTIONS>
                        # Apache <= 2.2:
                        # Order allow,deny
                        # Allow from all

                        # Apache >= 2.4:
                        Require all granted
                </Limit>
                <LimitExcept GET POST OPTIONS>
                        # Apache <= 2.2:
                        # Order deny,allow
                        # Deny from all

                        # Apache >= 2.4:
                        Require all denied
                </LimitExcept>
        </Directory>

        <Directory /var/lib/jenkins/public_html>
                AllowOverride All
                Options MultiViews Indexes SymLinksIfOwnerMatch
                <Limit GET POST OPTIONS>
                        # Apache <= 2.2:
                        # Order allow,deny
                        # Allow from all

                        # Apache >= 2.4:
                        Require all granted
                </Limit>
                <LimitExcept GET POST OPTIONS>
                        # Apache <= 2.2:
                        # Order deny,allow
                        # Deny from all

                        # Apache >= 2.4:
                        Require all denied
                </LimitExcept>
        </Directory>

</IfModule>

```

# Changing login screen

sudo cp Background_Login.jpg /usr/share/backgrounds
sudo vi /etc/alternatives/gdm3.css

Change from:

#lockDialogGroup {
  background: #2c001e url(resource:///org/gnome/shell/theme/noise-texture.png);
  background-repeat: repeat; }

to:

#lockDialogGroup {
  background: #2c001e url(file:///usr/share/backgrounds/Aardvark_Wallpaper_Grey_4096x2304.png);
  background-repeat: no-repeat;
  background-size: cover;
  background-position: center; }
    