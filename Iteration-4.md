# Sprint backlog vecka 17

## Föregående iteration
Jag började iteration 3 med att titta på möjligheter att använda libris api för att identifiera vilka verk som jag kan klumpa ihop - men stötte på problem i och med att informationen på libris hemsida verkar vara felaktig. Efter en del försök och ett samtal med IT-teknikern på jobbet slutade det med att jag fick göra en manuell bearbetning i stället - den har vissa brister, och jag behöver nog slipa på den så småningom, men den fungerar. 

Nästa del var att kunna lägga till böcker från söksidan till egen bokhylla, vilket gick relativt smidigt. Även i detta finns dock en del förbättringsmöjligheter att se över om jag hinner, så att boken hinner läggas till i databasen innan nästa sida laddas. 

Den tredje stora delen som jag ville få till denna vecka var att kunna hämta bilder för böcker. Detta verkade enklast via Google book search API, och detta fungerar i nuläget på egen bokhylla, men när jag försökte implementera det för sökresultatet så fick jag problemet att det blev för många APIanrop och jag blev spärrad. Jag ska se om jag kan lösa det längre fram, annars får jag fixa det med nästa visa bok-implementering som jag ska fixa från söksidan. 

Jag kände också att jag behövde lägga en del tid denna vecka på att fixa småbuggar och sidans presentation, inte för att den är särskilt vacker än, men det var en del alltför störande moment.

## Mål
- 33: Få bokomslag att visas på sökresultatsidan
- 13: Visa bok, från söksida
- 28: Visa enskild bokhylla
- 14: Ta bort bok
- 17: Betygsätt bok
- 15: Kommentera bok

## Tidsplan
|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|-----------|-----------|
|33: Bokomslag|Få att visas på söksida|Ej rimligt utan utgifter|3|2|
|13: Visa bok|Från söksida|Påbörjad|2|2|
|28: Visa bokhylla|Sida för att visa en enskild bokhylla|-> Iteration 5|3||
|14: Ta bort bok|Implementera funktion för att ta bort bok|Klar|3|3|
|17: Betygsätt bok|Implementera funktion|Klar|3|2,5|
|15: Kommentera bok|Implementera|Klar|4|2|
|Snygga till|Snygga till hemsidan|Påbörjad|2|2|
|3: Live|Fixa så att sidan fungerar live|Påbörjat|1|0|
||||||
|Dokumentera|Dokumentera och planera nästa iteration|Klar|1|1|
|||Summa|20|14,5|
|||Tidigare iterationer|109|113|
|||Totalt i projektet|129|127,5|