# Testspecifikation

Sidan bör testas löpande under utvecklingen dels i form av enhetstestning, dels i form an manuella tester allteftersom funktionalitet implementeras. Verktyg som kommer att användas för enhetstestning är mocha och jest. 

## Enhetstester

|TestId|Krav|Testar|Status|
|------|----|------|------|
|U7.1|Skapa konto|Felaktig mail|Testat, fungerar|
|U7.2|Skapa konto|För kort lösenord|Testat, fungerar|
|U7.3|Skapa konto|Tomt fält|Testat, fungerar|
|U9.1|Skapa bokhylla|Testat, fungerar|
|U10.2|Hämta information från KB|Med tom sträng|Testat, fungerar|
|U10.3|Hämta information från KB|Utan sökterm|Testat, fungerar|
|U12.1|Lägga till bok|Utan bokId|Testat, fungerar|
|U12.2|Lägga till bok|Med fel format på id|Testat, fungerar|
|U12.3|Lägga till bok|Utan hylla|Testat, fungerar|
|U13.1|Visa bok|Utan Id|Testat, fungerar|
|U13.2|Visa bok|Med felaktigt Id|Testat, fungerar|
|U14.1|Ta bort bok|Utan Id|Testat, fungerar|
|U14.2|Ta bort bok|Med felaktigt bokId|Testat, fungerar|
|U14.3|Ta bort bok|Med felaktig hylla|Testat, fungerar|U15.1|Kommentera bok|Utan dataId|Testat, fungerar|
|U15.1|Kommentera bok|Utan data|Testat, fungerar|
|U15.2|Kommentera bok|Utan bok ID|Testat, fungerar|
|U15.3|Kommentera bok|Utan kommentar|Testat, fungerar|
|U25.1|Radera konto|Utan data|Testat, fungerar|
|U25.2|Radera konto|Utan kontoId|Testat, fungerar|
|U25.3|Radera konto|Med felaktigt kontoId|Testat, fungerar|
|U28.1|Hämta böcker från bokhylla|Utan data|Testat, fungerar|
|U28.2|Hämta böcker från bokhylla|Utan ID|Testat, fungerar|
|U28.3|Hämta bokhyllor|Utan data|Testat, fungerar|

## Manuella tester
|TestId|Krav|Testar|Status|
|------|----|------|------|
|M7.1|Skapa konto|Felaktig mail|Testat, fungerar|
|M7.2|Skapa konto|Felaktigt lösenord|Testat, fungerar|
|M7.3|Skapa konto|Korrekt lösenord och mail|Testat, fungerar|
|M8.1|Registrera med Googlekonto|Testa med befintligt konto|Testat, fungerar|
|M9.1|Skapa bokhylla|Testa att skapa en ny hylla|Testat, fungerar|
|M11.1|Sök bok|Testa med felaktig titel|Testat, fungerar|
|M11.2|Sök bok|Testa med befintlig titel|Testat, fungerar|
|M11.3|Sök bok|Testa med befintlig författare|Testat, fungerar|
|M12.1|Lägga till bok|På defaulthylla|Testat, fungerar|
|M12.2|Lägga till bok|Med specifik hylla|Testat, fungerar|
|M13.1|Visa bok|Från defaulthylla|Testat, fungerar|
|M13.2|Visa bok|Från egenskapad hylla|Testat, fungerar|
|M14.1|Ta bort bok|Från bokhylla|Testat, fungerar|
|M15.1|Kommentera bok|Kommentera bok på egen hylla|Testat, fungerar|
|M15.2|Kommentera bok|Kommentera bok som inte finns tillagd på hylla|Testat, fungerar delvis|
|M16.1|Diskutera bok|Lägg till kommentar på annans kommentar|Testat, fungerar|
|M17.1|Betygsätt bok|Lägg till betyg på bok|Testat, fungerar|
|M18.1|Rekommendera bok|Rekommendera en bok till en annan användare|Testat, fungerar|
|M23.1|Annonser från admin/lärare|Skapa ny annons|Testat, fungerar|
|M23.2|Annonser från admin/lärare|Arkivera annons|Testat, fungerar|
|M24.1|Stäng av konto|Stäng av annans konto som admin|Testat, fungerar|
|M25.1|Radera konto|Radera en annan användares konto som admin|Testat, fungerar|
|M28.1|Visa bokhylla|Visa egen bokhylla|Testat, fungerar|
|M31.1|Login|Lokal login|Testat, fungerar|
|M31.2|Login|Googlelogin|Testat, fungerar|