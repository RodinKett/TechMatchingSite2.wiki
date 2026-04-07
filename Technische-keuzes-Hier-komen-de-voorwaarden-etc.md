# Technische keuzes 

# Navigatie
We hebben veel nagedacht over de juiste navigatie voor de site. We hebben uiteindelijk gekozen voor een permanente footer als navigatie. 
1: Links de knop om andere gebruikers te bekijken om te matchen. 
2: De 2e knop van links is er om naar het Leaderboard te gaan.
3: De 3e knop gaat naar de chats die al bestaan.
4: De 4e knop gaat naar je eigen profiel. 

1: Op deze pagina zie je het gehele profiel (behalve gevoelige informatie) je kan kiezen om te machten, of om de volgende match te zien. Ook kan je sorteren op basis van verschillende aspecten, bijvoorbeeld het soort Voertuig. Als je een match aanvraagt zal dit te zien zijn in de sectie "Verzoeken" bij de chat-functie pagina

2: Het leaderboard zal een lange lijst zijn van gebruikers, er zullen meerdere leaderboards zijn voor verschillende klasse, denk hierbij aan moeilijkheidsgraad, zoals beginner, bevorderd en expert.

3: De chat knop laat eerst een lijst zien van bestaande chats waar je in zit. Met rechts in de hoek de knop om naar verzoeken te gaan, beide die jij hebt gestuurd en gekregen. In de chat van gebruikers zelf kan je naar hun profiel gaan, met ze chatten over van alles, en een speciale chat sturen om een race te starten, waarbij beide gebruikers kunnen klikken op wie er gewonnen heeft. Wanneer beide gebruikers het met elkaar eens zijn zal deze chat niet meer kunnen veranderen. en komt er een punt voor de racer die gewonnen heeft. 

4: De knop naar je eigen profiel laat eenzelfde soort pagina zien als wanneer je andere gebruikers bekijkt, maar nu kan je op de knop klikken om je eigen profiel te veranderen. 

Vakkundig en onderzoekend ontwerpen

# Security
Voor dit project hebben we veel aandacht besteed aan de security van de applicatie en hiervoor verschillende methodes gebruikt:
Sessies voor authenticatie – om te controleren of een gebruiker is ingelogd en zo alleen toegang te geven tot specifieke routes.
Multer – voor het uploaden en opslaan van bestanden (in ons geval afbeeldingen) en om te controleren dat alleen afbeeldingen worden geüpload.
Scheiding van routes en serverlogica – door routing te gebruiken hebben we de serverlogica gescheiden van de routes, wat zorgt voor een duidelijkere en veiligere structuur.
Daarnaast hebben we ervoor gekozen geen slug te gebruiken. In plaats daarvan halen we de gebruiker uit de session, waardoor een slug voor identificatie van gebruikers niet nodig is.


# Validatie en inputbescherming
In de applicatie wordt input van gebruikers gecontroleerd voordat deze wordt verwerkt of opgeslagen. Dit helpt om fouten en misbruik te voorkomen.
Inputvalidatie - gebruikersinvoer, zoals bij het inloggen of invullen van formulieren, wordt gecontroleerd zodat alleen geldige gegevens worden geaccepteerd. dit wordt gedaan door front-end en back-end validatie
Foutmeldingen bij onjuiste invoer - gebruikers krijgen een melding wanneer ingevoerde gegevens niet correct zijn.
Bescherming tegen verkeerde of ongewenste input - door invoer te controleren wordt voorkomen dat verkeerde data of schadelijke input in het systeem terechtkomt.
Formuliercontrole - velden worden gecontroleerd voordat gegevens naar de server worden gestuurd of opgeslagen.

# Technische analyse 
* EJS - voor het maken van de webpagina’s
* Node.js - voor de backend
* Express - om de server en routes te regelen
* CSS - voor styling van de webpagina’s
* Middleware en routing-logica - voor het uploaden van afbeeldingen met Multer, het toevoegen van sessiecontrole, en het opsplitsen van server.js voor een duidelijke structuur.
* Statische bestanden - beheerd in de /static map
Daarnaast worden npm gebruikt voor dependency management(librarys) en installatie van packages.