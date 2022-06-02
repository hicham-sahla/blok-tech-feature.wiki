# Tech Stack

## EJS
Ik heb er voor gekozen om EJS te gebruiken na het bekijken van meerdere template engines zoals Pug en Handlebars heb ik toch EJS gekozen.
De reden hiervoor is dat EJS een beetje lijkt op Laravel blade waarbij je normaal html blijft schrijven tussen de functies in.

## Node
Server side draait de applicatie op Node. Hierbij wordt alleen gebruik gemaakt van JavaScript

## MongoDB
Het verwerken van Data gebeurt door middel van MongoDB. Hierbij koppelt Express Js MongoDB met de applicatie

# Git 
Ik gebruik voor dit project Github om de versions te beheren met wat op production staat. 

Hierbij heb ik het mezelf makkelijk gemaakt door SSH te gebruiken zodat ik niet elke keer hoef in te loggen.

# Project structuur
Op een gegeven moment vond ik de structuur van het project niet duidelijk. Ik plaatsen namelijk alle code in de server.js bestand. Dit wordt al snel rommelig. Daarom dat ik ben gaan werken met het MVC-structuur. Het idee is dat ik de communicatie van de applicatie omgooi zodat sommige delen alleen mogen communiceren met de controller. voorheen gebeurde alles door elkaar heen de model riep bijvoorbeeld gelijk de router aan. Het nadeel hiervan is dat als er iets fout gaat het moeilijk te achterhalen valt waar dit gebeurt. Bij het gebruik van een MVC structuur is dit veel duidelijker en beter leesbaar voor andere developers. 

# API

Ik heb er voor gekozen om een weather API op te halen zodat gebruikers kunnen zien op welke dagen het zonnig is om hun honden uit te laten met andere huisdier eigenare.

Verder ga ik een data API uitladen met alle steden. 
