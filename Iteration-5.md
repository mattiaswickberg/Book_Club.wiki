# Sprint backlog vecka 18

## Föregående iteration
Det blev lite mindre arbete denna vecka, i och med en konferensresa som var en studie i Murphys lag, och en hel del annat att stå i. Fokus blev ändå att fixa de grundläggande funktionerna som skulle på plats.

Jag började med automatiska tester denna gång, för att förebygga problem i implementeringen av funktionerna för att hämta bok och bokhylla. Därefter skrev jag funktioner för dessa, samt för att lägga till kommentar, betygsätta boken och flr att ta bort bok ur bokhylla. 

Jag fick ockå göra en del manuella tester för att lokalisera vissa småfel som smugit sig in - bland annat att man kunde lägga till en bok flera gånger i en bokhylla. 

Jag tittade närmre på möjligheterna att få bilder för sökresultat, och kom fram till att det inte är rimlig för mig att implementera detta utan att behöva betala för en högre gräns - tusen anrop om dagen är maxgräns för google books, och det räcker inte för att hantera sökfunktionen. 

## Mål
- Fixa boksök så att den tittar efter existerande bok
- Viewbook-sidan från sök
- 24: Avsluta konto
- 18: Rekommendera bok
- 16: Svara på kommentar
- Flytta bok till annan bokhylla
- Visa bokhylla

## Tidsplan
|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|-----------|-----------|
|Sök|Titta efter existerande bok|Klar|2|2|
|Visa bok|Visa från söksida|Klar|2|2|
|24: Avsluta konto|Avsluta eget konto|Klart|2|2|
|30: Redigera konto|Ändra användarnamn och mail|Klart|2|2|
|18: Rekommendera bok|Rekommendera bok till annan användare|Klar|3|2,5|
|16: Diskutera bok|Svara på kommentar|Klar|2|2|
|Flytta bok|Från en bokhylla till annan|Klart|1|2|
|28: Visa bokhylla|Sida för att visa en enskild bokhylla|Klart|2|2|
|Snygga till|Snygga till hemsidan|Påbörjad|2|1|
|3: Live|Fixa och testa så att sidan fungerar live|Påbörjat|1|1|
|Dokumentera|Dokumentera och planera nästa iteration|Klart|1|1|
||||||
|||Summa|20|19,5|
|||Tidigare iterationer|129|127,5|
|||Totalt i projektet|149|147|