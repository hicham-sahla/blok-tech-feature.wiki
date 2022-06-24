# Progressive web feature
In de create user formulier heb ik een advanced color picker verwerkt waarmee je in een mooi schema een kleur kunt uitkiezen. Wanneer JavaScript wegvalt werkt dit niet meer volledig. Ik heb hierom de code omgeschreven zodat er een simpele color picker input tevoorschijn komt wanneer JavaScript niet beschikbaar is. 

Zo heb laad ik met behulp van JavaScript de color picker in nadat de DOM is ingeladen. Wanneer JavaScript dus niet beschikbaar is wordt de color picker niet ingeladen en komt de simpele text input veld tevoorschijn door de <noscript> tag. Ik had vroeger eerst dit proberen op te lossen door middel van styling, maar dit werkte te omslachtig en maakte gebruik van inline styling.

Het idee van een progressive enhancement is dat een functie altijd zijn doel blijft bereiken ook al heeft hij niet alles tot zijn beschikking om bijvoorbeeld zo gebruikers vriendelijk mogelijk te zijn.

De advanced color picker beschikt over een transparantie slider en swatches die je kunt selecteren en maken. Ook is de userinterface meer user friendly dan de standaard color picker. Deze color picker implementeer ik doormiddel van de colorizer library. Hieronder hoe ik dit doe.

![Screenshot 2022-06-21 at 20 58 08](https://user-images.githubusercontent.com/45573980/174878426-eafd39a5-a067-499a-9516-05c2fa191133.png)
***
Hierboven intiliaseer ik de colorizer met enkele paramaters. Dit zijn bijvoorbeeld functies zoals de color swatches.
***

![Screenshot 2022-06-21 at 20 58 21](https://user-images.githubusercontent.com/45573980/174878474-09685149-afa9-4ac2-aa3e-309053956237.png)
***

Vervolgens creeër ik het input veld doormiddel van javascript. Dit input veld is een normale text veld. Dit doe ik doormiddel van Javascript zodat het veld alleen zichtbaar is als Javascript werkt anders werkt de colorizer sowieso niet. 
***

![Screenshot 2022-06-21 at 20 58 41](https://user-images.githubusercontent.com/45573980/174878672-7390ebd3-9669-4dec-bce7-350d21f59dc1.png)
***

Wanneer het input veld geladen is voeg ik een class toe aan het input veld. Dit doe ik pas wanneer de dom geladen is anders weet ik niet of de library al opgehaald is van de CDN. Wanneer ik dit niet doe weet colorizer niet meer welke classes er zijn.
***

![Screenshot 2022-06-21 at 20 58 55](https://user-images.githubusercontent.com/45573980/174878860-d20ad4af-3518-4811-80cf-29abcded51db.png)
Wanneer JavaScript niet beschikbaar is, toon ik een normaal color picker veld doormiddel van de noscript tag.
***


Advanced Color picker
***

![Screenshot 2022-06-21 at 21 12 57](
***
https://user-images.githubusercontent.com/45573980/174879668-13a4d7e7-409b-4a7d-9500-2fd47f7a3097.png)
***

Basic Color picker
***

![Screenshot 2022-06-21 at 21 13 16](https://user-images.githubusercontent.com/45573980/174879678-55f31cf2-2075-40ce-a0ed-935befcff8ab.png)
Ik heb onderzocht wat de browser support is voor de standaard color picker. Dit is rond de 95 procent. Ik kan er daarom van uit gaan dat de gebruiker altijd in staat zal zijn om een kleur uit te kiezen ook al is de advanced color picker niet beschikbaar.
***

![Screenshot 2022-06-22 at 14 44 13](https://user-images.githubusercontent.com/45573980/175032075-5f63c60a-2940-415b-9549-a64fd2660c62.png)


## Vergelijking andere Color pickers


-- | --
De syntax is goed leesbaar | Heeft een volledig eigen syntax | De documentatie is moeilijk begrijpbaar
-- | --
Je kan templates hergebruiken in andere programma's | De documentatie is moeilijk begrijpbaar | De documentatie is moeilijk begrijpbaar
-- | --
Snelle template engine | De documentatie is moeilijk begrijpbaar | De documentatie is moeilijk begrijpbaar
-- | --
De documentatie is moeilijk begrijpbaar | De documentatie is moeilijk begrijpbaar | De documentatie is moeilijk begrijpbaar

