# Error handling
in de authenticatie proces heb ik een uitgebreide error handling toegepast. Het uitendelijke doel hiervan is om de gebruiker zo veel mogelijk te helpen bij het oplossen van hun fouten. Zo pas ik error prevention toe doormiddel van het formulier zelf in html. Wanneer dit niet beschikbaar is heb ik altijd nog Mongoose om dit server side te checken zodat er geen foute data terecht kan komen in de database. Als zelfs Mongoose dit niet weet te checken, require ik in de functies zelf dat deze velden vereist zijn. Hieronder enkele voorbeelden:

Zo check ik of een email adres al in gebruik is, en geef ik duidelijk aan bij het inloggen of een email wel of niet bestaat. Zo kan de gebruiker direct zien wat hij of zei fout doet. Ook check ik bij meerdere velden of er genoeg characters zijn en of er een geldige datum of kleurcode is geselecteerd. Bekijk de code hieronder van enkele voorbeelden van het formulier en de code die ik heb geschreven om dit te implementeren. 

![Screenshot 2022-06-22 at 22 34 54](https://user-images.githubusercontent.com/45573980/175152818-3872f7d7-75bf-4803-855b-334d4d629018.png)
***
![Screenshot 2022-06-22 at 22 35 20](https://user-images.githubusercontent.com/45573980/175152841-cf0d7649-4e8c-4fb8-8965-a7f97a702193.png)
***

![Screenshot 2022-06-22 at 22 35 44](https://user-images.githubusercontent.com/45573980/175152856-0b2d21a7-b844-488c-9729-b11a0ff58b80.png)
***

![Screenshot 2022-06-22 at 22 36 12](https://user-images.githubusercontent.com/45573980/175152879-dffd457e-711e-4454-9f58-68eaf652326c.png)
***

![Screenshot 2022-06-22 at 22 39 20](https://user-images.githubusercontent.com/45573980/175153580-326b90b1-8649-4725-a79a-a7ac5e2d96f2.png)
***

![Screenshot 2022-06-22 at 22 39 31](https://user-images.githubusercontent.com/45573980/175153621-5892caaf-08c4-4574-8f7b-2b804535c2a9.png)

