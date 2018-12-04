# Sprint backlog vecka 15

## Föregående iteration
Denna iteration började med att sätta upp klientsidan av applikationen, för att se till så att grundstrukturen för Vue är redo (och att jag förstår grunderna), att jag kan få sidan att visas när jag kör både lokalt och på liveservern. Jag stötte på två problem i detta - ett i att få webpackkonfigurationen att fungera med scss vilket tog några timmar att lista ut, och hur får jag sidan i produktion att visas? Denna del löstes när jag insåg att det helt enkelt handlade om att ställa in nginx-server på mappen som har den statiska versionen av sidan efter att ha kört npm run build. 

An annan aspekt som tog mycket längre tid än vad det kanske borde var att lista ut hur jag hanterar variabler, data, och skickar information från vue till servern, men det gick till slut. 

Iterationens sista stora utmaning var att få autentiseringen med Google att fungera, vilket tog mig ett antal försök att bena ut. Jag följde först guiden i Node & Express-boken, men fick det inte att fungera och kände att det var en del steg i den som jag inte heller förstod och därför fick jag svårt att lista ut var felet låg. Jag läste runt en dle och följde i slutändan dokumentationen på passport.js med vissa modifikationer för att kontot skulle skapas om en användare inte redan existerade. Min version är säker mindre elegant än den i Node & Express, men den fungerar och jag förstår alla komponenter i den, vilket känns viktigare just nu. 

## Mål
7, 8: Inloggning klar, med sessioner. 
9: Skapa bokhylla
11: Sök bok
## Tidsplan
|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|-----------|-----------|
|7,8: Inloggning|Tester|Klart|0,5|0,5|
|7,8 Inloggning|Se till så att inloggning fungerar, med session cookies|Klart|4|6|
|9: Skapa bokhylla|Tester|Klart|0,5|0,5|
|9: Skapa bokhylla|Gör defaulthylla för användare, lägg till funktion för att skapa ny|Klart|4|4|
|11: Sök bok|Sökfält för att söka bok och sida för att visa resultat|Klart|4|2|
|12: Lägg till bok|Tester|=> Iteration 3|1||
|12: Lägg till bok i bokhylla|Funktion för att lägga till bok från söksida till egen bokhylla|=> Iteration 3|4||
|28: Visa bokhylla|Visa bokhyllor på accountsida|Klart|2|2|
|32: Fixa utseende|Lägg till bild för användare, fixa css|Påbörjat|3|3|
|Dokumentera|Dokumentera och planera nästa iteration|Klart|1|1|
||||||
|||Summa|25|19|
|||Tidigare iterationer|64|73|
|||Totalt i projektet|89|92|