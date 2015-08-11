If you see (much) spam it could be that your spotweb install points to **old** blacklist / whitelist URL's. Here is how you can check and update these URL's;

Get your database settings from: dbsettings.inc.php

    mysql -p -u <user> <dbname>
    select value from settings where name="blacklist_url";
    select value from settings where name="whitelist_url";

If this points to the old http://jij.haatmij.nl/spotnet/* URL's then you need to update your settings; 

    update settings set value="http://jijhaatmij.hopto.me/blacklist.txt" where name="blacklist_url";
    update settings set value="http://jijhaatmij.hopto.me/whitelist.txt" where name="whitelist_url";
    exit

Now run retrieve.php to update your blacklist and whitelist entries.

A pull-request has been made to fix this in the master branch.
