# GULP

Momenteel gebruik een SASS compiler om me SCSS te vertalen naar CSS. Voor me herkansing heb ik er ook tijd ingestoken om een betere manier te zoek om dit uit te voeren. Hiervoor gebruik ik nu GULP. Met Gulp compile ik niet alleen de SCSS code naar css maar verklein ik het ook direct oftewel minifyen. Minifyen zorgt er voor dat een bestand op een efficientere format opgeslagen wordt. Zodat het makkelijker te verwerken is voor de browser. 
***
![Screenshot 2022-06-21 at 21 16 31](https://user-images.githubusercontent.com/45573980/174880246-2c523648-9842-4244-835d-3b13f5be1ab0.png)
***

Dit zijn alle gulp dependecies die ik gebruik om SCSS te compilen en vervolgens te verkleinen
***

![Screenshot 2022-06-21 at 21 16 35](https://user-images.githubusercontent.com/45573980/174880263-efed1023-3636-4619-a7d9-0e453601f72d.png)
***

Met deze functie verklein ik alle SCSS bestanden eerst naar css. Vervolgens plaats ik deze bestanden in de dist folder.
***

![Screenshot 2022-06-21 at 21 16 42](https://user-images.githubusercontent.com/45573980/174880284-8a8c96fc-561a-401b-82aa-ef5c825848fa.png)
***

Met uglify minify ik de main.css bestand naar main.min.css bestand. Dit is kleiner en beter efficienter leesbaar voor de browser
***

![Screenshot 2022-06-21 at 21 16 47](https://user-images.githubusercontent.com/45573980/174880298-875f8d7f-acbf-477f-88ab-0e418622d078.png)
***

Vervolgens zet ik een watcher die er op let wanneer er wijzigingen worden toegevoegd aan de scss bestanden zodat gulp opnieuw compiled om alles te vertalen en te verkleinen.
***

 voorbeeld minifyd bestand 
***

![Screenshot 2022-06-21 at 21 35 42](https://user-images.githubusercontent.com/45573980/174883393-fb6627d6-3cda-41be-bf6a-7687bf0bc25b.png)