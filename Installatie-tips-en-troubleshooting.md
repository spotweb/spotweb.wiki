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