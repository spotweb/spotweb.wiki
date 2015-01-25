[source, support and credits](http://forums.redflagdeals.com/newznab-personal-usenet-indexer-help-thread-1274939/4/#post16048516)

For one, Performance is terrible over SD all around with the Pi.  
I highly suggest getting a USB drive externally powered & formatting to EXT4.  
This boosted performance 10x at least. You get what you get, no real choice  
on the indexing aside from how many days back with spotweb and you can turn off categories.  

- Install latest raspbian to SD.  
- Boot up and ssh in, user should be pi, password should be raspberry.  
run ``sudo raspi-config`` and setup system.  
If booting with GUI with HDMI and kb/mouse it should load on first boot.  
This is to your pref. if you go headless all the ram can be put to system  
rather than some to GPU. Having a raspberry I kinda figure this is self-explanatory.

- Install [LAMPA script](http://www.raspberrypi.org/phpBB3/viewtopic.php?t=15819&p=205978) and install options 2,3,4  
I opted for mysql passwords but you can just use blank fields if you plan to lock this to your LAN.  

Once you get that all good run ``sudo apt-get install php-mdb2-driver-pgsql``  
After that run ``sudo sed -i "s/^;date.timezone =.*/date.timezone = Europe\/Amsterdam/" /etc/php5/*/php.ini``  
Ensuring Europe and Amsterdam are exchanged for your local time.  
Next restart apache2 for changes using ``sudo /etc/init.d/apache2 restart``  
Once apache is back up, setup mySQL database ``mysql -u root -p``

Enter your password if you selected one during mySQL install.  
If not, leave blank and press enter. Read these next lines carefully before pressing enter.  
```php
CREATE DATABASE spotweb;
GRANT ALL PRIVILEGES ON spotweb.* TO "spotweb"@"localhost" IDENTIFIED BY "Your_NEW_db_Password";
\q
```

If you didn't pick up on it, your mysql database password is now Your_NEW_db_Password.  
You created a mysql database with user spotweb as admin and the password you hopefully changed,  
leaving those " " around it. These will be required later.

**Download & extract latest spotweb from github to var/www/spotweb**

```
wget https://github.com/spotweb/spotweb/tarball/master  
tar -xvzf master  
sudo mv spotweb-spotweb-* /var/www/spotweb  
rm master
```

Go to ``http://<rpi-IP or network name>/spotweb/install.php`` in a browser and make sure it all OK... every field.  
Use google if you have any errors to see how to fix. You shouldn't have any though.  
Click-click-click filling in the blanks as you go.  

Once its up and working, follow [here](http://zeroset.wordpress.com/2012/10/03/move-an-existing-raspbian-installation-from-memory-sd-card-to-usb-flash-drive-stick/) to use the USB drive.  
***
**crontab**  
[source, support and credits](http://forums.redflagdeals.com/newznab-personal-usenet-indexer-help-thread-1274939/5/#post16053855)

Create a crontab entries to run the update scripts on a regular basis.
``crontab -e``
add this to bottom

```php
*/30 * * * * php /var/www/spotweb/retrieve.php
*/30 * * * * php /var/www/spotweb/update-db.php
```

Ensure cron is running ``ps ax |grep cron`` should list a process ID for /usr/sbin/cron if you are using raspbian.  
If so takes effect immediately. If not, start cron. This'll update on the hour and on the 30 min past the hour mark.  
Using real time, not time from executing cron or starting up. Figure out cron if you want to schedule it otherwise.  
Frequent updates makes less load on the pi for smaller batches to process.  