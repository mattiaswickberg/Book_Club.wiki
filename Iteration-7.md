# Sprint backlog vecka 20
## Föregående iteration
Jag bestämde mig för att börja denna iteration med att försöka fixa livesidan så att den fungerar ordentligt även med googleinloggning, och inte bara lokal inloggning. detta visade sig vara krångligare än vad jag trodde, och har tagit rätt många timmar att försöka fixa till. I slutändan var den enklaste lösningen att ha en mellansida för autentisering som tar emot userid via querystring, hämtar user från servern och sätter session innan den omdirigerar till main. 

Den huvudsakliga delen av arbetet denna vecka var dock att implemetera adminfunktioner. Det visade sig vara relativt enkelt att begränsa sidorna så att dessa kontrollerar användarkategori innan sidan skapas genom vues beforecreate-funktion. Därefter var det bara att fylla på med innehåll i de båda sidorna Users och Announcements - den förra för att se och redigera användare. Detta tog lite tid att få till, då jag ville använda mig av modals som jag inte satt mig in i ordentligt tidigare. Announcementsidan var en del pill men inga större svårigheter, och dessa går nu att skapa och arkivera. Admin kan se samtliga, medan vanliga användare bara ser de som inte är arkiverade 

Jag gjorde även några ordentliga användartester denna vecka med elever på skolan, då dessa är mina tänkta användare. De hittade genast en den buggar, och hade en rad punkter som de vill se förbättringar på. En del av dem är lite för komplicerade för detta projekt, men ett antal förbättringar ska jag ha tid att fixa. 

## Mål

## Tidsplan
|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|-----------|-----------|
|35: Feedback|På visa bok, m.fl|Klart|2|2|
|18: Rekommendera bok|Ta bort rekommendation|Klart|1|1|
|18: Rekommendera bok|Rekommendera med mail|Klar|1|1|
|18: Rekommendera bok|Visa lista med användare|Klar|4|4|
|9: Bokhylla|Byt namn|Klar|2|1|
|9: Bokhylla|Ta bort|Klar|2|1|
|Bugfixar|Se github issues|Klart|5|5|
|Snygga till|Snygga till hemsidan|Klart|2|3|
|3: Live|Fixa så att sidan fungerar live|Klart|1|1|
|Dokumentera|Dokumentera och planera nästa iteration|Ej påbörjat|1|1|
||||||
|||Summa|20|20|
|||Tidigare iterationer|171|168|
|||Totalt i projektet|191|188|