# Sprint backlog vecka 19

## Föregående iteration
I den femte iterationen så ämnade jag göra de sista viktiga funktionerna för användare, innan jag går över till att försöka ordna med adminfunktioner och finslipning. 

Först ut var att fixa sökfunktionen så att den letar i databasen ifall en bok reddan existerar, och kan således visa den data som finns, såsom betyg av användare, och bild som hämtats. Jag kodade också om sidan för att visa böcker så att den kan hantera båda visa böcker från söksidan och från bokhyllor, med en del konditionella div:ar. Jag gjorde också en sida för att visa en enskild bokhylla. 

Av GDPR-skäl känns också funktionen att avsluta konto av hög prioritet, och därför fick denna vara härnäst, därefter tog jag tag i möjligheten att flytta böcker mellan bokhyllor, och svara på kommentarer - inget utav dessa vållade särskilt mycket problem, så jag tog mig också tid att börja implementera bättre feedback till användare genom att visa meddelanden baserat på svaren från servern. 

De sista två viktiga funktionerna som jag ville ha på plats för normalanvändaren vara tt svara på användares kommentarer och att kunna skicka rekommendationer till andra användare. Även dessa var relativt oproblematiska nu när jag börjat känna att jag har koll på systemet och hur vue fungerar. 

I slutet av iteration 5 är således det mesta utan funktionerna för en normalanvändare på plats, vilket gör att jag under kommande iterationer kommer kunna fokusera på dels att implementera adminfunktioner, samt fixa till den rad med små problem och osmidigheter som finns på sidan. 

## Mål

## Tidsplan
|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|-----------|-----------|
|21: Användarkategorier|Skapa kategorier|Klar|1|1|
|21: Begränsa utifrån behörighet|Se till så att adminsidor och -funktioner endast nås av admin|Klart|3|1|
|12: Lägg till bok|Refactor function|Klar|2|2|
|24: Stäng av konto (admin)||Klar|3|2|
|25: Radera konto (admin)||Klart|2|1|
|30: Redigera konto (admin)||Klart|3|2|
|23: Annonser från admin|Funktion för admin att lägga upp info på main|Klart|4|3|
|Snygga till|Snygga till hemsidan|Påbörjad|2|1|
|3: Live|Fixa så att sidan fungerar live|Påbörjat|1|7|
|Dokumentera|Dokumentera och planera nästa iteration|Klart|1|1|
||||||
|||Summa|22|21|
|||Tidigare iterationer|149|147|
|||Totalt i projektet|171|168|