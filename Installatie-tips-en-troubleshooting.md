## Tijdzone warning

Als van ''testinstall.php' een waarschuwing krijgt over een timezone die je in moet stellen, of je krijgt de volgende waarschuwing steeds:

```text
Warning: strftime() [function.strftime]: It is not safe to rely on the system's timezone settings. You are *required* to use the date.timezone setting or the date_default_timezone_set() function. 
```

Doe dan het volgende. Zoek eerst op welke PHP.INI jouw PHP gebruikt -- dit is afhankelijk van jouw eigen installatie, bewerk verder bestand en zoek ergens "date.timezone" op in dit bestand.

Waarschijnlijk staat er een puntkomma voor wat betekent dat het uitgecommentarieerd is. Haal de puntkomma weg, en zorg dat het er staat als volgt:

```ini
   date.timezone="Europe/Amsterdam"
```
Sla nu de PHP.ini op en de waarschuwing moet weg zijn.

## Using a seperate SSL proxy

Normally spotweb detects if it's running under SSL (server) except when a reverse proxy, like NGINX, is used for implementing redirection from https to http.

Best solution for this is to include an extra header in the proxy configuration : X_SSL 
Example: 

'''text
proxy_set_header X-SSL 'on';
```

Spotweb will detect that header and will prefix all url references with HTTPS.
As alternative you can create an ownsettings.php in the spotweb root and set ssloverride to true :

```text
<?php
   $settings['ssloverride'] = true;
?>
```

But then you cannot access spotweb without SSL anymore.