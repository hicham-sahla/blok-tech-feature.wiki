# JWT vs Session 

De authenticatie in onze applicatie is JWT token based. Ik heb deze keuze gemaakt na veel onderzoek te doen over de verschillende authenticatie methodes die je kunt toepassen in je applicatie. Van te voren had ik totaal geen kennis over de verschillende mogelijkheden en wat andere web developers gebruiken. Om hier een duidelijk beeld van te krijgen heb ik meerdere tutorial videos bekeken met uitleg over de techniek achter cookies en authenticatie doormiddel hiervan. 

Wat ik begreep van de onderstaande video's is dat Session based authentication checkt of een gebruiker ingelogd is doormiddel van een record id in de database. Bij JWT wordt er gebruik gemaakt van tokens die lokaal worden opgeslagen dit wordt vervolgens geverifieerd door middel van een Secret key. Om beter te begrijpen wat de verschillen zijn heb ik allebei de methodes geimplementeerd op onze applicatie. 
Bron: https://www.youtube.com/watch?v=UBUNrFtufWo&t=33s
Bron: https://www.youtube.com/watch?v=U6OcC0yq1CE&t=49s

Eerst heb ik de Session cookies geschreven doormiddel van paspport.js de code die ik hiervoor heb geschreven staat op de volgende branch https://github.com/hicham-sahla/team-tech-2/tree/feature-session-auth

Nadat ik dit omslachtig vond werken doordat ik meerdere packages nodig had, probeerde ik JWT auth te implementeren met behulp van de volgende goed in elkaar gezette tutorial.
Bron: https://www.youtube.com/watch?v=SnoAwLP1a-0&list=PL4cUxeGkcC9iqqESP8335DA5cRFp8loyp

Het implementeren van JWT vond ik zelf makkelijker. Dit komt doordat je het meeste lokaal opslaat en de database buiten het opslaan van de email en wachtwoord niet nodig hebt. JWT heb ik uiteindelijk volledig uitgewerkt in de uiteindelijke applicatie. De keuze heb ik gebaseerd op wat het meest makkelijk leek voor mijzelf op dat moment. De tutorials en guides die ik kon vinden legde het proces beter uit dan die van Session authenticatie. 

Wat ik uiteindelijk heb begrepen is dat Session based auth sneller voor een bottleneck kan zorgen bij een groot aantal gebruikers dit komt doordat de sessions worden opgeslagen in de database. Dit ontstaat minder snel bij JWT. JWT is daarentegen wel gevoeliger tegen CSRF (cross site request forgery ). Dit komt doordat als je de secret weet je token lokaal kunt bemachtigen en decode om zo voor te doen als de gebruiker. Gelukkig zijn hier al meerdere preventies die je kunt implementeren om deze risico te verkleinen. 

# BCRYPT/ Security

Alle wachtwoorden in de database zijn gehashed met bcrypt. De proces is best wel straight forward. ik encrypt een wachtwoord voordat die wordt opgeslagen in Mongodb. Wat ik vervolgens doe is de wachtwoord bij elke request zoals login decrypte door middel van bcrypt.

Verder zorg ik er voor dat sommige request alleen benaderd kunnen worden doormiddel van een HTTPS connectie dit verkleind het risico van Brute force attacks. Geintresseerd in hoe dit geimplementeerd is. Zie de middelware folder met de authenticatie logica.




