# Sprint backlog vecka 16

## Föregående iteration
Iteration 2 handlade till större delen om att fortsätta få inloggning att fungera, och lista ut hur jag skulle hantera sessioner. Googleinloggningen var den som ställde till en del problem, och tog ett tag att lösa. Det är mycket som blir lite annorlunda när jag jobbar med vue som ramverk, och jag insåg att det inte var så praktiskt att hantera sessions på samma sätt som i tidigare kurser. Det blev också lite knepigt då min första lösning fungerade för googleinloggning, men blev meckig med lokal inloggning, så jag bytte i stället till vue-session, vilket krävde att jag tänkte om lite kring googleinloggningen. 

De sista timmarna denna session nblev mindre och lite lättare saker, som att skapa den första bokhyllan för användare vid kontots skapande, och visa denna bokhylla (ännu bara med titel - har inga böcker inlagda ännu), att kunna skapåa nya bokhyllor som användare, samt att kunna söka efter böcker och lista resultatet från kungliga bibliotekets API. 

Sökresultaten blir tyvärr lite rörigt, och jag skulle behlva konsolidera versioner av samma bok till ett resultat - men det får bli en uppgift för senare. 

## Mål
- 12: Lägga till böcker
- 13: Visa bok
- 28: Visa enskild bokhylla
- 34: Bilder för böcker från Google book search API
- 19: Konsolidera versioner av böcker (mvh KBs sök versioner?)

## Tidsplan
|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|-----------|-----------|
|12: Lägga till bok|Skriv tester|Klart|1|2|
|12: Lägga till bok|Koda|Klar|4|3|
|12: Lägga till bok|Testa|Klar|1|1|
|13: Visa bok|Koda|Klar|3|2|
|28: Visa enskild bokhylla|Koda|-> Iteration 4|2||
|34: Bilder för böcker|Hämta från google book search|Klar|4|4|
|19: Konsolidera versioner|Lägg in funktion för att sammanfoga versioner till en post|Klar|2|2|
|34: Sidnavigation|Top bar för sidnavigation|Klart|1|1|
|Snygga till|Snygga till hemsidan|Påbörjad|2|4|
|3: Live|Fixa så att sidan fungerar live|Påbörjat|1|1|
|Dokumentera|Dokumentera och planera nästa iteration|Klar|1|1|
||||||
|||Summa|20|21|
|||Tidigare iterationer|89|92|
|||Totalt i projektet|109|113|