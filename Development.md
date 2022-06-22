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

# EJS Lint
* EJS-Lint analyseert alle javascript en ontdekt snel fouten die je normaal gesproken zou hebben gemist.
* Verder houd je door het gebruik van EJS Lint aan een duidelijke structuur in de code. Doordat EJS Lint je waarschuwingen geeft

# Project structuur
Op een gegeven moment vond ik de structuur van het project niet duidelijk. Ik plaatsen namelijk alle code in de server.js bestand. Dit wordt al snel rommelig. Daarom dat ik ben gaan werken met het MVC-structuur. Het idee is dat ik de communicatie van de applicatie omgooi zodat sommige delen alleen mogen communiceren met de controller. vroeger gebeurde alles door elkaar heen het model riep bijvoorbeeld gelijk de router aan. Het nadeel hiervan is dat als er iets fout gaat het moeilijk te achterhalen valt waar dit gebeurt. Bij het gebruik van een MVC-structuur is dit veel duidelijker en beter leesbaar voor andere developers. 

# API

Ik heb er voor gekozen om een weather API op te halen zodat gebruikers kunnen zien op welke dagen het zonnig is om hun honden uit te laten met andere huisdier eigenaren. De locatie van de API wordt gebaseerd op de data die komt uit de GEO locatie API.

Ik heb veel onderzoek gedaan naar gratis weather API's hierbij zag ik veel voorbeelden die gebruik maakten van Darksky. Darksy stopt na dit jaar en geeft daarom geen API keys meer uit. Vervolgens is de keuze gevallen op openweather dit is ook een gratis weather api die wat lastiger is om uit te lezen door de hoeveelheid data die je terug krijgt. 

Ik heb vervolgens de code die werd gebruikt voor Darksky omgeschreven om de juiste data op te halen uit openweather API de data uit het json bestand heeft namelijk andere benamingen en parameters. 

Openweather neemt normaal gesproken gebruik van een city parameter, ik heb dit omgeschreven zodat er gebruik wordt gemaakt van long en lang. Deze twee variabelen haal ik op door middel van de geo locatie API.

Het idee was voornamelijk om de volledige weersverwachting van de week te tonen zodat je er rekening bij kon houden op welke dagen je bijvoorbeeld je hond wilt uitlaten met andere huisdier eigenaren. Om dit mogelijk te maken heb ik meerdere guides opgezocht en de documentatie van openweather door gespitst. Jammer genoeg bleek dit te lastig waardoor ik de keuze moest maken om alleen maar de huidige dag te tonen. In plaats van de hele week. 

Om het tonen van de weer gebruiksvriendelijker te maken heb ik de longtitude en latitude weggelaten. Hetzelfde geldt voor enkele andere parameters die niet interessant zijn voor de gebruiker. Wanneer de gebruiker geen JavaScript heeft aan staan plaats ik een URL in plaats van de tekst locating deze URL linkt je naar een andere website waar je het weer kunt zien van vandaag. Zo kan de gebruiker nog steeds zien wat het weer wordt.

![Screenshot 2022-06-21 at 20 21 48](https://user-images.githubusercontent.com/45573980/174871167-b0fcb285-4fcc-4dc5-a601-9883278f67da.png)
### Hierboven geef ik aan wat de URL is en met welke API Key ik toestemming heb om dit uit te laden.
![Screenshot 2022-06-21 at 20 22 12](https://user-images.githubusercontent.com/45573980/174871262-ca96aec0-f71d-4908-99d1-a1fa60c6c350.png)
### Vervolgens gebruik de standaard geolocatie API van de browser om te achterhalen welke lat en long de gebruiker zit. Dit ga ik vervolgens gebruiken om de stad te bepalen waar de gebruiker zich bevind.

![Screenshot 2022-06-21 at 20 21 55](https://user-images.githubusercontent.com/45573980/174871424-cc5cf016-7f24-444a-bdba-d8c609e508eb.png)
### Uiteindelijk roep ik een fetch functie aan op de URL die ik boven had aangegeven hierbij voeg ik de geolocatie toe die de gebruiker had aangegeven door toestemming te geven. Wat ik vervolgens terug krijg is een JSON list met alle parameters en waardes over het weer van die dag.


# Progressive web feature

In de create user formulier heb ik een advanced color picker verwerkt waarmee je in een mooi schema een kleur kunt uitkiezen. Wanneer JavaScript wegvalt werkt dit niet meer volledig. Ik heb hierom de code omgeschreven zodat er een simpele color picker input tevoorschijn komt wanneer JavaScript niet beschikbaar is. 

Zo heb laad ik met behulp van JavaScript de color picker in nadat de DOM is ingeladen. Wanneer JavaScript dus niet beschikbaar is wordt de color picker niet ingeladen en komt de simpele text input veld tevoorschijn door de <noscript> tag. Ik had vroeger eerst dit proberen op te lossen door middel van styling, maar dit werkte te omslachtig en maakte gebruik van inline styling.

Het idee van een progressive enhancement is dat een functie altijd zijn doel blijft bereiken ook al heeft hij niet alles tot zijn beschikking om bijvoorbeeld zo gebruikers vriendelijk mogelijk te zijn.

De advanced color picker beschikt over een transparantie slider en swatches die je kunt selecteren en maken. Ook is de userinterface meer user friendly dan de standaard color picker. Deze color picker implementeer ik doormiddel van de colorizer library. Hieronder hoe ik dit doe.

![Screenshot 2022-06-21 at 20 58 08](https://user-images.githubusercontent.com/45573980/174878426-eafd39a5-a067-499a-9516-05c2fa191133.png)
### Hierboven intiliaseer ik de colorizer met enkele paramaters. Dit zijn bijvoorbeeld functies zoals de color swatches.


![Screenshot 2022-06-21 at 20 58 21](https://user-images.githubusercontent.com/45573980/174878474-09685149-afa9-4ac2-aa3e-309053956237.png)
### Vervolgens creeër ik het input veld doormiddel van javascript. Dit input veld is een normale text veld. Dit doe ik doormiddel van Javascript zodat het veld alleen zichtbaar is als Javascript werkt anders werkt de colorizer sowieso niet. 

![Screenshot 2022-06-21 at 20 58 41](https://user-images.githubusercontent.com/45573980/174878672-7390ebd3-9669-4dec-bce7-350d21f59dc1.png)

### Wanneer het input veld geladen is voeg ik een class toe aan het input veld. Dit doe ik pas wanneer de dom geladen is anders weet ik niet of de library al opgehaald is van de CDN. Wanneer ik dit niet doe weet colorizer niet meer welke classes er zijn.

![Screenshot 2022-06-21 at 20 58 55](https://user-images.githubusercontent.com/45573980/174878860-d20ad4af-3518-4811-80cf-29abcded51db.png)
### Wanneer JavaScript niet beschikbaar is, toon ik een normaal color picker veld doormiddel van de noscript tag.


### Advanced Color picker

![Screenshot 2022-06-21 at 21 12 57](https://user-images.githubusercontent.com/45573980/174879668-13a4d7e7-409b-4a7d-9500-2fd47f7a3097.png)

### Basic Color picker
![Screenshot 2022-06-21 at 21 13 16](https://user-images.githubusercontent.com/45573980/174879678-55f31cf2-2075-40ce-a0ed-935befcff8ab.png)
Ik heb onderzocht wat de browser support is voor de standaard color picker. Dit is rond de 95 procent. Ik kan er daarom van uit gaan dat de gebruiker altijd in staat zal zijn om een kleur uit te kiezen ook al is de advanced color picker niet beschikbaar.

![Screenshot 2022-06-22 at 14 44 13](https://user-images.githubusercontent.com/45573980/175032075-5f63c60a-2940-415b-9549-a64fd2660c62.png)

# GULP

Momenteel gebruik een SASS compiler om me SCSS te vertalen naar CSS. Voor me herkansing heb ik er ook tijd ingestoken om een betere manier te zoek om dit uit te voeren. Hiervoor gebruik ik nu GULP. Met Gulp compile ik niet alleen de SCSS code naar css maar verklein ik het ook direct oftewel minifyen. Minifyen zorgt er voor dat een bestand op een efficientere format opgeslagen wordt. Zodat het makkelijker te verwerken is voor de browser. 

![Screenshot 2022-06-21 at 21 16 31](https://user-images.githubusercontent.com/45573980/174880246-2c523648-9842-4244-835d-3b13f5be1ab0.png)
### Dit zijn alle gulp dependecies die ik gebruik om SCSS te compilen en vervolgens te verkleinen
![Screenshot 2022-06-21 at 21 16 35](https://user-images.githubusercontent.com/45573980/174880263-efed1023-3636-4619-a7d9-0e453601f72d.png)
### Met deze functie verklein ik alle SCSS bestanden eerst naar css. Vervolgens plaats ik deze bestanden in de dist folder.
![Screenshot 2022-06-21 at 21 16 42](https://user-images.githubusercontent.com/45573980/174880284-8a8c96fc-561a-401b-82aa-ef5c825848fa.png)
### Met uglify minify ik de main.css bestand naar main.min.css bestand. Dit is kleiner en beter efficienter leesbaar voor de browser
![Screenshot 2022-06-21 at 21 16 47](https://user-images.githubusercontent.com/45573980/174880298-875f8d7f-acbf-477f-88ab-0e418622d078.png)
### Vervolgens zet ik een watcher die er op let wanneer er wijzigingen worden toegevoegd aan de scss bestanden zodat gulp opnieuw compiled om alles te vertalen en te verkleinen.

#### voorbeeld minifyd bestand 

![Screenshot 2022-06-21 at 21 35 42](https://user-images.githubusercontent.com/45573980/174883393-fb6627d6-3cda-41be-bf6a-7687bf0bc25b.png)

# Bootstrap 5
Uit pure nieuwsgierigheid ben ik gaan spelen met Tailwind en Bootstrap 5. Ik wou kijken hoe ik deze 2 scss frameworks kon implementeren in mijn project op zo'n uniform mogelijke manier waardoor er geen bottleneck ontstaat doordat bij elke reload alle bestanden opgehaald moeten worden van een CDN. Verder was ik bezig met instellen van een SCSS compiler en wilde ik kijken hoe ik dit kon inzetten om Bootstrap/Tailwinds variabelen om te schrijven. Buiten dit om en het gebruik van enkele classes is Bootstrap niet nodig voor een klein schalig project als dit. Ik dacht er over na om het er uit te halen, maar heb het uiteindelijk lokaal statisch weten te implementeren dus zag hier niet direct het nut van in.
