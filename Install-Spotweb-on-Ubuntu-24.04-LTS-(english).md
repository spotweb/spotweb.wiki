# Spotweb on Ubuntu 24.04 LTS
This Spotweb installation is tested on Ubuntu Server 24.04 LTS.

## Install spotweb dependencies
    sudo add-apt-repository ppa:ondrej/php
    sudo apt update
    sudo apt-get install -y apache2 php8.3 php8.3-curl php8.3-gd php8.3-gmp php8.3-xml php8.3-mbstring php8.3-zip php8.3-intl git
 
### Configure the PHP timezone
    sudo sed -i "s/^;date.timezone =.*/date.timezone = Europe\/Amsterdam/" /etc/php/8.3/cli/php.ini
    sudo sed -i "s/^;date.timezone =.*/date.timezone = Europe\/Amsterdam/" /etc/php/8.3/apache2/php.ini

### Create database (mysql)
    sudo apt-get install -y mysql-server mysql-client php8.3-mysql
    sudo /etc/init.d/apache2 restart

### Prepare the spotweb database for usage
Please use the root password for mysql in install.php

    mysql -u root -p
    CREATE DATABASE spotweb;
    CREATE USER 'spotweb'@'localhost' IDENTIFIED BY 'spotweb';
    GRANT ALL PRIVILEGES ON spotweb.* TO 'spotweb'@'localhost' WITH GRANT OPTION;
    FLUSH PRIVILEGES;
    exit

## Install spotweb
    sudo git clone https://github.com/spotweb/spotweb.git /var/www/html/spotweb
    sudo mkdir /var/www/html/spotweb/cache
    sudo chmod 777 /var/www/html/spotweb/cache
    sudo chown -R www-data: /var/www/html/spotweb/*

## Configure spotweb
Open **http://localhost/spotweb/install.php** in your browser. The "localhost" can also be a domain or an IP, depending on your settings.

### PHP settings
* Make sure everything is "OK", except "PostgreSQL (PDO)", "SQLite (PDO)", "bcmath" and "Own settings file", they may be "NOT OK".
* Select: Next

### Database settings
* Enter the password you used to prepare the database here.   
  Database name, username, password "spotweb" should work.
* Select: Verify database

### Usenet server settings
* Usenet server: (select your usenet provider here
* username: (fill in your usenet username here)
* password: (fill in your provider password here)
* Select: Verify usenet server

### Spotweb type
* Select the best "type", according to the settings you wish to have
* Fill in the "Administrative user".
* Select: Create system

### Installation successful
Copy the whole displayed text, including the "<?php"!
Edit the file below and paste the text there.

    nano /var/www/html/spotweb/dbsettings.inc.php

You can now close the install website.

## Spotweb database

### Initial fill of the database
This can take some time, even with a fast connection
I suggest you execute this command in a "screen".

    php /var/www/html/spotweb/retrieve.php

### Backup your database (optional)
    sudo mysqldump spotweb | bzip2 -c > spotweb-`date +"%Y-%m-%d"`.mysql.bz2

### DO NOT EXECUTE (until you want to restore a backup)
    sudo su -
    bzip2 -c -d spotweb-2024-06-28.mysql.bz2 | mysql spotweb

### Refresh the database every 4 hours
    sudo crontab -e
    0 */4 * * *	/usr/bin/php /var/www/html/spotweb/retrieve.php >> /var/log/spotweb

## Spotweb !
Now go to your spotweb site. The "localhost" part can be a url or an IP number, according to your settings

    http://localhost/spotweb/

## HAPPY SPOT HUNTING!
Ok, the installation is complete now.