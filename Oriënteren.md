# Oriënteren 

## Brainstormen
Tijdens het brainstormen hebben we veel ideeën besproken en gecombineerd. We gingen van een dieren-matching app naar een matching app voor streetracers en bankrovers, en uiteindelijk kwamen we uit op een matching app voor streetracers.
We zijn gegaan voor straatracers die elkaar kunnen matchen om tegen elkaar te racen. Dit hebben we gekozen omdat we onze creativiteit goed kunnen laten zien, het niet een onderwerp is wat anderen zullen doen, en we het zelf leuk vinden om dit onderwerp te behandelen. 
Bij onze keuzes hebben we ook gekeken naar welke functionaliteiten we konden toevoegen, welke data we allemaal kunnen opslaan en welke pagina’s daarvoor nodig zullen zijn.

![meerdere papieren waar brainstorm sessies opstaan voor een mogelijke wireflow, gebruiker ideeen en collections](https://github.com/RodinKett/TechMatchingSite/blob/main/Wiki_Afbeeldingen/WikiAfbeelding_ColectieBrainstormAfbeeldingen.jpg)
![een a3 met verschillende ideeen van gebruikers waar de site over kunnen gaan](https://github.com/RodinKett/TechMatchingSite/blob/main/Wiki_Afbeeldingen/crazy-things-to-match.jpeg)


Hoe groot we de website willen maken vinden we nog lastig. We willen een chatfunctie maken, zodat gebruikers geen privé informatie zoals email en telefoon nummer hoeven te delen met elkaar. Waarbij ze na elkaar gematched te hebben elkaar kunnen vinden op de site en kunnen aangeven wie van elkaar gewonnen heeft. Hier is het belangrijk dat beide gebruikers het eens moeten zijn met de uitslag, daarom moeten beide gebruikers het goedkeuren wie er gewonnen heeft. 


## Gebruikerseisen
Inloggen:
•	De gebruiker moet een account kunnen aanmaken met persoonlijke gegevens
•	De gebruiker moet kunnen inloggen in hun eigen bestaande account
•	De gebruiker moet gewaarschuwd worden welke gegevens fout bij het inloggen
•	De gebruiker moet in controle zijn welke data hij of zij kan verwijderen en bewerken

Profiel:
•	De gebruiker moet zijn eigen profiel kunnen bekijken
•	De gebruiker moet zijn eigen profiel kunnen bewerken
•	De gebruiker moet een andere gebruikers informatie kunnen bekijken die de andere gebruiker heeft opgegeven

Matchen en interactie
•	De gebruiker moet een andere gebruiker kunnen zien en bepalen of die met de persoon wilt racen
•	De gebruiker moet mensen kunnen accepteren of weigeren
•	De gebruiker moet een verzoek kunnen accepteren of weigeren
•	De gebruiker moet zijn oudere matches kunnen terug vinden

Filteren
•	De gebruiker moet kunnen filteren op data die hij heeft opgegeven tijdens het inloggen
•	De gebruiker moet de filters kunnen toepassen en de juiste match gebaseerd op de filters kunnen vinden
•	De gebruiker moet met 1 knop de filters kunnen weghalen
•	De gebruiker moet zodra hij op de match pagina is een gepaste match vinden

Leaderbord
•	De gebruiker moet zijn voortgang kunnen bekijken
•	De gebruiker moet de wins en losses kunnen bekijken van zichzelf en anderen
•	De gebruiker moet zichzelf kunnen vergelijken met andere gebruikers
•	De gebruiker moet weten in welk klassement hij zich in bevindt
•	De gebruiker moet kunnen zien wat er nodig voor is om naar de volgende rang te gaan

Chat en communicatie
•	De gebruiker moet kunnen chatten met andere gebruikers
•	De gebruiker moet oude gesprekken kunnen bekijken
•	De gebruiker moet wedstrijdresultaten kunnen vastleggen in de chat
•	De gebruiker moet kunnen zien of de resultaten zijn vastgelegd

Overig:
•	De gebruiker moet zich veilig voelen om de app te kunnen gebruiken
•	De gebruiker moet in 1 oogopslag kunnen zien hoe de pagina’s navigatie te werk gaat
•	De gebruiker moet kunnen zien welke acties belangrijk zijn


## Technische analyse 
* EJS - voor het maken van de webpagina’s
* Node.js - voor de backend
* Express - om de server en routes te regelen
* CSS - voor styling van de webpagina’s
* Middleware en routing-logica - voor het uploaden van afbeeldingen met Multer, het toevoegen van sessiecontrole, en het opsplitsen van server.js voor een duidelijke structuur.
* Statische bestanden - beheerd in de /static map
Daarnaast worden npm gebruikt voor dependency management(librarys) en installatie van packages.

Door de gelimiteerde tijd hebben we keuzes moeten maken in welke aspecten van de site zullen worden uitgewerkt. Dit is de takenlijst voor elk teamlid. 

Rodin doet: 
1: De Chatfunctie tussen de gebruikers
2: De verzoeken die de gebruikers naar elkaar sturen

Jada doet: 
1: Leaderbord
2: Loadingpage
3: Error states (500, 404)

Tess doet: 
1: Login in
2: Registratie
3: Profiel veranderen

Emilie doet: 
1: Matches
2: Filteren

## API keuze 

Wij hebben verschillende api’s vergeleken op basis van implementatie en welke gegevens wij hiervan konden ophalen en hebben het besluit genomen om  https://www.carqueryapi.com/ te gebruiken. 
De voordelen hiervan waren dat hij alle informatie had die wij nodig hadden en je kon specifieke data ophalen op basis van jaartal en ook was een van de belangrijkste redenen dat je er geen account voor hoeft te maken. 

Nou blijkt op het laatste moment dat de originele API die we hebben gekozen het niet meer doet, daardoor hebben we een nieuwe API op moeten zoeken.

en hebben met kort vergelijken gekozen voor https://api-ninjas.com
Helaas bevat deze api niet een grote hoeveelheid data om uit te kiezen maar heeft wel de specifieke data die wij nodig hebben voor ons project.