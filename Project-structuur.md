# Node
Server side draait de applicatie op Node. Hierbij wordt alleen gebruik gemaakt van JavaScript

# MongoDB
Het verwerken van Data gebeurt door middel van MongoDB. Hierbij koppelt Express Js MongoDB met de applicatie

# Git 
Ik gebruik voor dit project Github om de versions te beheren met wat op production staat. 

Hierbij heb ik het mezelf makkelijk gemaakt door SSH te gebruiken zodat ik niet elke keer hoef in te loggen.

# EJS Lint
* EJS-Lint analyseert alle javascript en ontdekt snel fouten die je normaal gesproken zou hebben gemist.
* Verder houd je door het gebruik van EJS Lint aan een duidelijke structuur in de code. Doordat EJS Lint je waarschuwingen geeft

# Project structuur
Op een gegeven moment vond ik de structuur van het project niet duidelijk. Ik plaatsen namelijk alle code in de server.js bestand. Dit wordt al snel rommelig. Daarom dat ik ben gaan werken met het MVC-structuur. Het idee is dat ik de communicatie van de applicatie omgooi zodat sommige delen alleen mogen communiceren met de controller. vroeger gebeurde alles door elkaar heen het model riep bijvoorbeeld gelijk de router aan. Het nadeel hiervan is dat als er iets fout gaat het moeilijk te achterhalen valt waar dit gebeurt. Bij het gebruik van een MVC-structuur is dit veel duidelijker en beter leesbaar voor andere developers. 
