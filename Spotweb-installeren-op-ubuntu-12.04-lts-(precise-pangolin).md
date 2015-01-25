# Spotweb op Ubuntu 12.04 LTS (Precise Pangolin)
Deze Spotweb installatie is op een Ubuntu Server 12.04 LTS (Precise Pangolin) getest. Installatie op een desktop versie werkt hetzelfde (dit is echter niet getest). De kans is zeer groot dat deze installatie handleiding ook op Debian 6.0 (squeeze) werkt.

## Installatie methoden
Er zijn twee methodes om Spotweb op deze distributie te installeren. 

Methode 1 maakt gebruik van de "spotweb" package in de "universe" repository. Het voordeel is dat dit eenvoudiger is, het nadeel is dat deze package al behoorlijk oud is en veel-te-veel afhankelijkheden installeert. Gezien de nadelen die ik zie op het moment van schrijven raad ik je af om deze methode te gebruiken. Deze methode zal ik dan ook niet beschrijven.

Methode 2 installeert Spotweb handmatig vanaf Github. Het voordeel is dat deze versie nieuwer is en zonder overbodige packages geïnstalleerd wordt, het nadeel is dat de installatie wat moeilijker is. Deze methode zal ik hieronder beschrijven.

## Spotweb afhankelijkheden installeren
    sudo apt-get install apache2 php5 php5-curl php5-gd php5-gmp 

### PHP timezone configuratie
    sudo sed -i "s/^;date.timezone =.*/date.timezone = Europe\/Amsterdam/" /etc/php5/*/php.ini

### Database keuze (mysql)
Laat het "root"@"localhost" wachtwoord leeg (wordt 3x gevraagd => 3x <Enter>).

    sudo apt-get install mysql-server mysql-client php5-mysql
    sudo /etc/init.d/apache2 restart

### Spotweb database en gebruiker aanmaken
Vergeet niet een beter wachtwoord te verzinnen!
Gebruik dit wachtwoord ook in "Database settings" (zie onder).

    sudo mysql
    CREATE DATABASE spotweb;
    GRANT ALL PRIVILEGES ON spotweb.* TO "spotweb"@"localhost" IDENTIFIED BY "DB_Verander_Mij_!";
    \q

## Spotweb installeren
    wget https://github.com/spotweb/spotweb/tarball/master
    tar -xvzf master
    sudo mv spotweb-spotweb-* /var/www/spotweb
    rm master

## Spotweb configureren 
Ga nu met je browser naar **http://localhost/spotweb/install.php**. Het "localhost" gedeelte kan ook een "www.xyz.nl" zijn of een IP nummer.

### PHP settings
* Alles moet "OK" zijn, behalve "DB::pgsql" en "Own settings file", deze mogen ook "NOT OK" zijn.
* Selecteer: Next

### Database settings
* Vul hier het password in dat je ook gebruikt hebt bij "Spotweb database en gebruiker aanmaken".
* Selecteer: Verify database

### Usenet server settings
* Usenet server: (kies hier je news server)
* username: (voer hier je news server gebruikersnaam in)
* password: (voer hier je news server wachtwoord in)
* Selecteer: Verify usenet server

### Spotweb type
* Kies het Spotweb authenticatie "type" wat het best bij je past. 
* Vul de "Administrative user" in.
* Selecteer: Create system

### Installation succesful
Kopieer hier de database settings in onder het kopje "<?php", PAS OP: inclusief het genoemde kopje!
Edit de onderstaande file en "plak" hier de database settings in:

    vi /var/www/spotweb/dbsettings.inc.php

De "install" webpagina kan nu gesloten worden.

## Spotweb database

### Spotweb database initieel vullen
Dit kan wel een aantal uren duren... zelfs met een hele snelle verbinding...
Bij een fout gewoon herstarten, de download wordt (gelukkig) hervat... komt helaas voor.
Als je dit "remote" doet, dan raad ik je aan "screen" te gebruiken.

    php /var/www/spotweb/retrieve.php

### Backup maken van de database (optioneel)
    sudo mysqldump spotweb | bzip2 -c > spotweb-`date +"%Y-%m-%d"`.mysql.bz2

### NIET UITVOEREN (zo restore je een backup!)
    sudo su -
    bzip2 -c -d spotweb-2012-08-02.mysql.bz2 | mysql spotweb

### Spotweb database om de 4 uur aanvullen
    sudo crontab -e
    0	*/4	*	*	*	/usr/bin/php /var/www/spotweb/retrieve.php >> /var/log/spotweb

## Spotweb !
Ga nu naar de spotweb pagina. Het "localhost" gedeelte kan ook een "www.xyz.nl" zijn of een IP nummer.

    http://localhost/spotweb/

## HAPPY SPOT HUNTING!
Ok, je installatie is voltooid.