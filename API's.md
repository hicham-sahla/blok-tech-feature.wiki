# Geo locatie web api
In mijn aplicatie gebruik ik de Geo locatie API om de locatie van de gebruiker te achterhalen. Nadat ik deze info heb gebruik ik deze long en lat om de stad te bepalen voor de Openweather API.

# Openweather data api
Ik heb er voor gekozen om een weather API op te halen zodat gebruikers kunnen zien op welke dagen het zonnig is om hun honden uit te laten met andere huisdier eigenaren. De locatie van de API wordt gebaseerd op de data die komt uit de GEO locatie API.

Ik heb veel onderzoek gedaan naar gratis weather API's hierbij zag ik veel voorbeelden die gebruik maakten van Darksky. Darksy stopt na dit jaar en geeft daarom geen API keys meer uit. Vervolgens is de keuze gevallen op openweather dit is ook een gratis weather api die wat lastiger is om uit te lezen door de hoeveelheid data die je terug krijgt. 

Ik heb vervolgens de code die werd gebruikt voor Darksky omgeschreven om de juiste data op te halen uit openweather API de data uit het json bestand heeft namelijk andere benamingen en parameters. 

Openweather neemt normaal gesproken gebruik van een city parameter, ik heb dit omgeschreven zodat er gebruik wordt gemaakt van long en lang. Deze twee variabelen haal ik op door middel van de geo locatie API.

Het idee was voornamelijk om de volledige weersverwachting van de week te tonen zodat je er rekening bij kon houden op welke dagen je bijvoorbeeld je hond wilt uitlaten met andere huisdier eigenaren. Om dit mogelijk te maken heb ik meerdere guides opgezocht en de documentatie van openweather door gespitst. Jammer genoeg bleek dit te lastig waardoor ik de keuze moest maken om alleen maar de huidige dag te tonen. In plaats van de hele week. 

Om het tonen van de weer gebruiksvriendelijker te maken heb ik de longtitude en latitude weggelaten. Hetzelfde geldt voor enkele andere parameters die niet interessant zijn voor de gebruiker. Wanneer de gebruiker geen JavaScript heeft aan staan plaats ik een URL in plaats van de tekst locating deze URL linkt je naar een andere website waar je het weer kunt zien van vandaag. Zo kan de gebruiker nog steeds zien wat het weer wordt.

![Screenshot 2022-06-21 at 20 21 48](https://user-images.githubusercontent.com/45573980/174871167-b0fcb285-4fcc-4dc5-a601-9883278f67da.png)
***

Hierboven geef ik aan wat de URL is en met welke API Key ik toestemming heb om dit uit te laden.

![Screenshot 2022-06-21 at 20 22 12](https://user-images.githubusercontent.com/45573980/174871262-ca96aec0-f71d-4908-99d1-a1fa60c6c350.png)
***

Vervolgens gebruik de standaard geolocatie API van de browser om te achterhalen welke lat en long de gebruiker zit. Dit ga ik vervolgens gebruiken om de stad te bepalen waar de gebruiker zich bevind.

![Screenshot 2022-06-21 at 20 21 55](https://user-images.githubusercontent.com/45573980/174871424-cc5cf016-7f24-444a-bdba-d8c609e508eb.png)
***

Uiteindelijk roep ik een fetch functie aan op de URL die ik boven had aangegeven hierbij voeg ik de geolocatie toe die de gebruiker had aangegeven door toestemming te geven. Wat ik vervolgens terug krijg is een JSON list met alle parameters en waardes over het weer van die dag.
# Citys data api
Voorheen had ik enkele steden handmatig ingevuld in een select field. Ik heb sinds kort een API geimplemnteerd om alle steden van nederland op te halen en deze selecteerbaar te maken in het registratie formulier. Nu kan de gebruiker voortaan zijn gemeente/stad vinden.

De code die ik heb gebruikt is afkomstig van student assistende Deanna Boscchert. Ik heb de bron vermeld in de code. Ik heb de code een proberen om te schrijven naar mijn eigen structuur. 
![Screenshot 2022-06-22 at 22 38 33](https://user-images.githubusercontent.com/45573980/175144183-a9409a2e-0b5d-4c25-9135-ba7b5730c8d2.png)
***

Hierboven geef ik de url en API key aan. Vervolgens bepaal ik welke headers er gebruikt moet worden met welke fetch methode.
![Screenshot 2022-06-22 at 22 38 42](https://user-images.githubusercontent.com/45573980/175144411-291c9819-1298-4094-a79c-743ea4f664ed.png)
***

Vervolgens fetch ik alle data van de API
![Screenshot 2022-06-22 at 22 38 45](https://user-images.githubusercontent.com/45573980/175144465-829bfd12-8cab-4f54-a8a1-9f4868f2f86c.png)
***

Na het fetchen van de data koppel ik de data die ik nodig heb in een object
![Screenshot 2022-06-22 at 22 38 49](https://user-images.githubusercontent.com/45573980/175144506-2d4e0cca-d8bc-404f-b25f-d4be47b584d4.png)
***

Het enige wat dan nog moet gebeuren is het renderen in het select field op de frontend. Nu kan de gebruiker zijn stad selecteren!
![Screenshot 2022-06-22 at 22 38 17](https://user-images.githubusercontent.com/45573980/175144569-fe0bb543-04d4-4b82-949a-3d14162e9eea.png)

***

Bovenstaand een voorbeeld van hoe het er uit ziet.

## Andere City API's
Andere city API's waar ik naar heb gekeken zijn Moovit API en GeoDB Cities API. Moovit API kon ik niet gebruiken doordat ze alleen Nederlandse Provincie's aanbieden maar geen steden. Verder vond ik hun documentatie onduidelijk het werd te veel een DIY functie er waren niet zo veel guides beschikbaar online.

GeoDB Cities is een van de meest gebruike City API's Het was ook mijn idee om hier gebruik van te maken er zijn namelijk genoeg tutorials beschikbaar en de documentatie zat goed in elkaar met meerdere voorbeelden. De reden dat ik dit niet heb gebruikt is omdat het aanvragen van een API key tot wel een week kan duren. Ik heb hier geen tijd voor.

Vervolgens is me keuze gevallen op countrystatecity API door het advies van een student assistente. Voorbeeld code was beschikbaar dus ik kon dit ook wel snel implementeren.

Bron: https://www.programmableweb.com/news/11-popular-cities-apis/brief/2021/03/14



