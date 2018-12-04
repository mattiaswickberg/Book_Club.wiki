# Kravspecifikation

![Use case diagram for SSIS book club](https://github.com/1dv430/mw222xd-project/blob/master/Documentation/Diagrams/Use_Case_Diagram_SSIS_BookClub.png)

|Id|Krav|Kravtyp|Beskrivning|Tester|Beroenden|Prioritet|Status|
|--|----|-------|-----------|------|---------|---------|------|
|1|Sätt upp utvecklingsmiljö|Projektkrav|Filstruktur, grundkod för sida|Inga|Inga|Hög|Klar|
|2|Tester|Projektkrav|Sätt upp grundkonfiguration för unit tests, skriv testplan|Inga|Inga|Hög|Klar|
|3|Ha sidan live|Funktionalitetskrav|Live server, webbadress|MT1|Inga|Hög|Klar|
|4|Säker server|Funktionalitetskrav|Se till så att servern kör på HTTPS, Nginx||1, 3|Hög|Klar|
|5|Lär mig vue|Projektkrav|Ta reda på hur vue fungerar och vad som behövs för den funktionaliteten som sidan kräver|Inga|Inga|Hög|Klar|
|6|Jest|Projektkrav|Hur fungerar Jest? Vad behöver jag göra?|Inga|2|Medel|Klar|
|7|Skapa konto|Funktionalitetskrav|Skapa ett nytt konto med användarnamn och lösenord||2,3|Hög|Klar|
|8|Registrera med googlekonto|Funktionalitetskrav|Se till så att användare kan registrera sig och logga in med googlekonto||2,3,7|Medel|Klar|
|9|Skapa bokhylla|Funktionalitetskrav|Låt användare skapa nya bokhyllor att lägga böcker på||2,3,7|Medel|Klar|
|10|Hämta information från KB|Funktionalitetskrav|Koppla till KBs API|U10.1-U10.3|1|Hög|Klar|
|11|Sök bok|Funktionalitetskrav|Sök efter en bok||10|Hög|Klar|
|12|Lägga till bok|Funktionalitetskrav|Lägg till bok till bokhylla||9|Hög|Klar|
|13|Visa bok|Funktionalitetskrav|Visa detaljer kring enskild bok||11|Hög|Klar|
|14|Ta bort bok|Funktionalitetskrav|Ta bort en bok från egen bokhylla||12, 13|Hög|Klar|
|15|Kommentera bok|Funktionalitetskrav|Lägg till kommentar till bok||12, 13|Hög|Klar|
|16|Diskutera bok|Funktionalitetskrav|Delta i diskussion kring bok, genom att kommentera andras kommentarer||13|Medel|Klar|
|17|Betygsätt bok|Funktionalitetskrav|Sätt betyg på bok i bokhylla||13|Medel|Klar|
|18|Rekommendera bok|Funktionalitetskrav|Rekommendera en bok till annan användare||13|Medel|Klar|
|19|Konsolidera versioner av samma bok|Funktionalitetskrav|Ta hjälp av KBs API för att kunna sammanföra betyg, rekommendationer m.m. av bok från olika utgåvor||10, 11|Medel|Klar|
|20|Markera bok som 'vill läsa'|Funktionalitetskrav|Funktionalitet att markera en bok som vill läsa i bokhylla||11, 12|Medel|Löst på annat sätt|
|21|Användarkategorier|Funktionalitetskrav|Admin, användare||7|Medel|Klar|
|22|Omröstningar från admin/lärare|Funktionalitetskrav|Möjlighet för lärare att skapa omröstningar||21|Låg|Ej påbörjad|
|23|Annonser från admin/lärare|Funktionalitetskrav|Möjlighet för lärare att skapa ||21|Låg|Klar|
|24|Stäng av konto|Funktionalitetskrav|Möjlighet för admin att stänga av ett konto||21|Låg|Klar|
|25|Radera konto|Funktionalitetskrav|Möjlighet för admin att radera konto, samt för användare att radera eget konto||7, 21|Medel|Klar|
|26|Förslag|Funktionalitetskrav|Möjlighet för användare att lägga förslag||7|Låg|Ej påbörjad|
|27|Diagram|Projektkrav|Gör UML-diagram för grundläggande funktioner||Inga|Medel|Klar|
|28|Visa bokhylla|Funktionalitetskrav|Visa samtliga böcker i en bokhylla||9|Medel|Klar|
|29|Struktur för klientsida|Funktionalitetskrav|Sätt upp grunden för användarsidan||1, 3, 4|Hög|Klar|
|30|Redigera konto|Funktionalitetskrav|Möjlighet att redigera eget konto, samt för admin alla||7, 8|Låg|Klar|
|31|Inloggning|Funktionalitetskrav|Funktioner för inloggning och session||7, 8|Hög|Klar|
|32|Utseende|Funktionalitetskrav|Se till att allt ser ok ut|||Medel|Klar|
|33|Bokomslag|Funktionalitetskrav|Hämta bokomslag via google book search API||19|Medel|Klar|
|34|Sidnavigation|Funktionalitetskrav|Ha en top bar för sidans navigation|||Hög|Klar|
|35|Feedback|Funktionalitetskrav|Användare ska få vettig respons på sidan när de gör någonting|||Medel|Klar|