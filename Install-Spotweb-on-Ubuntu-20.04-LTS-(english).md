# Spotweb on Ubuntu 20.04 LTS
This Spotweb installation is tested on Ubuntu Server 20.04 LTS. Installation on a desktop system works similarly (but is not tested). The chance that this installation will work on Debian 6.0 squeeze is quite big.

## Installation methods
There are two methods to install Spotweb on Ubuntu

Method 1 uses the "spotweb" package in the "universe" repository. The advantage is: It is easier, the disadvantage is: The package is slightly older than the manual installation. 

Method 2 is the manual installation from Github. The advantage is that this version is newer than the installation via the package repository, the disadvantage is: the process is slightly longer and more difficult. This method is described here.

## Install spotweb dependencies
    sudo apt-get install apache2 php7.4 php7.4-curl php7.4-gd php7.4-gmp php7.4-xml php7.4-mbstring php7.4-zip
 
### Configure the PHP timezone
    sudo sed -i "s/^;date.timezone =.*/date.timezone = Europe\/Amsterdam/" /etc/php/7.4/cli/php.ini
    sudo sed -i "s/^;date.timezone =.*/date.timezone = Europe\/Amsterdam/" /etc/php/7.4/apache2/php.ini

### Create database (mysql)
    sudo apt-get install mysql-server mysql-client php7.4-mysql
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
    wget https://github.com/spotweb/spotweb/tarball/master
    tar -xvzf master
    sudo mv spotweb-spotweb-* /var/www/html/spotweb
    rm master

## Configure spotweb
Open **http://localhost/spotweb/install.php** in your browser. The "localhost" can also be a domain or an IP, depending on your settings.

### PHP settings
* Make sure everything is "OK", except "DB::pgsql" and "Own settings file", they may be "NOT OK".
* Select: Next

### Database settings
* Enter the password you used to prepare the database here.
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

### Installation succesful
Copy the whole displayed text, including the "<?php"!
Edit the file below and paste the text there.

    vi /var/www/html/spotweb/dbsettings.inc.php

You can now close the install webseite

## Spotweb database

### Initial fill of the database
This can take some time, even with a fast connection
I suggest you execute this command in a "screen".

    php /var/www/html/spotweb/retrieve.php

### Backup your database (optional)
    sudo mysqldump spotweb | bzip2 -c > spotweb-`date +"%Y-%m-%d"`.mysql.bz2

### DO NOT EXECUTE (until you want to restore a backup)
    sudo su -
    bzip2 -c -d spotweb-2012-08-02.mysql.bz2 | mysql spotweb

### Refresh the database every 4 hours
    sudo crontab -e
    0	*/4	*	*	*	/usr/bin/php /var/www/html/spotweb/retrieve.php >> /var/log/spotweb

## Spotweb !
Now go to your spotweb site. The "localhost" part can be a url or an IP number, according to your settings

    http://localhost/spotweb/

## HAPPY SPOT HUNTING!
Ok, the installation is complete now.