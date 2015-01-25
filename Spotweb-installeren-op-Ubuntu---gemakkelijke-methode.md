** Deze installatie maakt gebruikt aan een automatisch script, makkelijker kan niet!**

Voor de setup via je terminal kun je het volgende script gebruiken:  
http://dl.dropbox.com/u/18712538/LaSi/LaSi.sh

Start de terminal op (of log in via SSH) en typ of plak het volgende:  
`wget http://dl.dropbox.com/u/18712538/LaSi/LaSi.sh`  
`sudo chmod +x LaSi.sh`  
`./LaSi.sh`  

Kies optie 5 en beantwoord alle vragen die gesteld worden.

Het script installeert het volgende:  
* Git core  
* Apacheserver  
* SQLite of MySQL (naar keuze)    
* Alle dependency's voor Spotweb   
* Installeert altijd de laatste git-versie    

Het script configureert het volgende alvast:  
* Timezone Europe/Amsterdam in php.ini's.  
* Setup nieuwsserver en optioneel headerserver.  
* Indien mySQL en indien nodig maakt het een nieuwe database aan.  
* Indien nodig wordt er een cleane ownsettings.php gemaakt.  
* Je eigen ownwettings.php kan ook geimporteerd worden indien je al een goeie hebt.  
* Indien al bestaande installatie van spotweb dan kun je naar keuze backuppen of verwijderen. 

Als de installatie klaar is kan er direct gestart worden met een retrieve (script voert dit uit als je dat wilt en indien cleane ownsettings.php is aangemaakt dan is fullspots op false gezet). 

Als er problemen zijn graag niet op Spotweb-repo posten, maar contact opnemen via tweakers.net (DM naar Mar2zz), post op mijn [Github](https://github.com/Mar2zz/LaSi/issues) of email naar "LaSi.Mar2zz AT gmail DOT com".
