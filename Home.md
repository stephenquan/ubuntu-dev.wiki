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
    
Changing timezone:
Reference: https://askubuntu.com/questions/3375/how-to-change-time-zone-settings-from-the-command-line

```bash
$ sudo dpkg-reconfigure tzdata
```

OR

```bash
$ sudo timedatectl
      Local time: Mon 2018-05-28 14:17:42 PDT
  Universal time: Mon 2018-05-28 21:17:42 UTC
        RTC time: Mon 2018-05-28 21:18:33
        Timezone: America/Los_Angeles (PDT, -0700)
     NTP enabled: yes
NTP synchronized: no
 RTC in local TZ: no
      DST active: yes
 Last DST change: DST began at
                  Sun 2018-03-11 01:59:59 PST
                  Sun 2018-03-11 03:00:00 PDT
 Next DST change: DST ends (the clock jumps one hour backwards) at
                  Sun 2018-11-04 01:59:59 PDT
                  Sun 2018-11-04 01:00:00 PST
$ sudo timedatectl list-timezones | grep Melbourne
Australia/Melbourne
$ date
Mon May 28 14:18:11 PDT 2018
$ sudo timedatectl set-timezone Australia/Melbourne
$ date
Tue May 29 07:18:26 AEST 2018
$
```

```
sudp apt-get update
sudo apt-get install openssl1.0-dev
```


## SQUID

sudo apt-get install squid

sudo vi /etc/squid/squid.conf
- review http_port

# System Administration

[Ubuntu DNS search domain](Ubuntu-DNS-search-domain)

# Changing Hyper-V resolution

- Reference: https://blogs.msdn.microsoft.com/virtual_pc_guy/2014/09/19/changing-ubuntu-screen-resolution-in-a-hyper-v-vm/

 1. Open Terminal
 2. Type: sudo vi /etc/default/grub
 3. Find the line starting with GRUB_CMDLINE_LINUX_DEFAULT, and add video=hyperv_fb:[the resolution you want].  The resolution I want is 1920x1080.  So my line ends up looking like this: GRUB_CMDLINE_LINUX_DEFAULT="quiet splash video=hyperv_fb:1920x1080"
 4. Write the changes and quit vi.
 5. Run: sudo update-grub
 6. Reboot the virtual machine

