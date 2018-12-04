# Sprint backlog vecka 14

## Föregående iteration
Arbetet vecka 13 hade tre stora fokusområden - Komma igång med designen av funktionerna för sidan, sätta upp livemiljön och komma igång med tester. Utöver detta villa jag också ta en titt på att hämta information från Kungliga bibliotekets API, då det kändes som en risk att avvärja tidigt i projektet och gav mig också en funktion att börja testa på. 

Livemiljön bestömde jag mig för att sätta upp på DigitalOcean även för denna kurs - deras droplets var trevliga att jobba med, och jag känner just nu att jag vill komma en bit i detta projekt innan jag lägger det på skolans egna servrar, där jag har mindre kontroll över miljön. Det tog ett tag att sätta upp miljön och koppla den nya servern till min domän - jag använder mig av den domän jag ändå inte använder till någonting just nu(mattiaswickberg.se). 

Steg två var att designa funktioner. Jag provade i ett par olika verktyg, och bestämde mig till slut för att använda LucidChart för detta projekt, och skapade två aktivitetsdiagram för att lägga till bok och skapa konto, som känns som två av de funktionerna som jag vill börja med tidigt.

Steg tre var testspecifikation med mera, och detta var veckans stora arbete. Jag började med att lista de tester som känns vettiga att göra, även om jag vet att jag kommer behöva se över den listan allteftersom, och skriva ett par manuella tester. Därefter började jag försöka skriva enhetstester i mocha, men gick efter ett tag över till jest som känns mer lättarbetad och har en välskriven dokumentation. Jag skrev funktionen för att hämta information från KB parallellt med detta för att ha en funktion att testa på, och passa på att lära mig både jest och axios. Den senare har jag ändå tänkt använda för andra delar av projektet, så det verkade lämpligt att börja få koll på den. 

## Mål
- Basstruktur för klientsidan klar (29)
- Skapa konto klar (7)
- Skapa konto med googleinloggning klar (8)
- Logga in klar (7, 8)
- Välkomstsida för användare klar (29)

## Tidsplan
|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|-----------|-----------|
|29. Bastruktur|Sätt upp grundstrukturen för sidan|Klart|5|8|
|1. Basstruktur|Sätt upp grunderna för databasen|Klart|2|2|
|29. Välkomstsida|Skapa välkomstsida/hemsida för användare|Klart|2|5|
|7. Skapa konto|Skriv manuella tester och enhetstester|Klart|1|1|
|7. Skapa konto|Skriv funktioner|Klart|3|2|
|7. Skapa konto|Testa funktionalitet|Klart|1|1|
|8. Googleinloggning|Skriv manuella tester|Klart|1|0,1|
|8. Googleinloggning|Skriv funktion|Klart|2|5|
|7,8 Inloggning|Se till så att inloggning fungerar, med session cookies|->Iteration 2|3||
|Dokumentera|Dokumentera och planera nästa iteration|Klart|1|1|
||||||
|||Summa|20|25|
|||Tidigare iterationer|44|48|
|||Totalt i projektet|64|73|