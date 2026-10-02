# Allmänt
Statistik i Koha finns under menyvalet "Mer / Rapporter" och redan från början finns ett antal färdiga rapporter som kan köras genom att klicka på länkarna. Den som vill kan också skapa egen sökningar med hjälp av ett grafiskt gränssnitt även om det kräver viss förståelse av hur informationen är strukturerad i databasen. För den som kan databasspråket SQL finns det mycket goda möjligheter att ta ut egen statistik via SQL-frågor.

Egna SQL-rapporter kan du göra publika och de visas då som JSON-data vilket gör dem mycket användbara för att t.ex. förse en egen widget i Opac med rådata. I normalfallet tittar du på rapporten direkt i Koha och kan därifrån också ladda ned datat till Excel m.fl. för vidare bearbetning.

På den [internationella Wiki-sidan](https://wiki.koha-community.org/wiki/SQL_Reports_Library) finns en mängd rapporter för att ta fram information om cirkulation, låntagare, reservationer, avgifter med mera. Där finns också generella tips för rapport-modulen, exempelvis hur man söker fram marc-data och hur man kan skapa länkar. 

# Författarfonden

Författarfonden har skapat script för vidarebearbetning av resultatet från de här rapporterna - så det är smidigt för fonden om alla Koha-bibliotek kör dessa rapporter. Författarfonden vill ha resultatet som csv-fil med semikolon som avgränsare.

<img width="292" height="179" alt="image" src="https://github.com/user-attachments/assets/bc447843-7e66-489a-916d-0d9143f71a1d" />

> [!IMPORTANT]
> Ett par saker att kontrollera under [Koha to Marc mapping](https://koha-community.org/manual/latest/en/html/administration.html#koha-to-marc-mapping) innan ni kör rapporterna: 
> - biblioitems.editionstatement ska vara knutet till Marcfält 250$a
> - biblio.copyrightdate ska vara knutet till Marcfälten 260$c och 264$c

### [Rapport #1 - Författarfonden, antal utlån](https://github.com/koha-se/Rapporter/blob/main/F%C3%B6rfattarfonden/F%C3%B6rfattarfonden%2C%20antal%20utl%C3%A5n.sql)

### [Rapport #2 - Författarfonden, antal referensexemplar](https://github.com/koha-se/Rapporter/blob/main/F%C3%B6rfattarfonden/F%C3%B6rfattarfonden%2C%20antal%20referensexemplar.sql)

# Nyckeltal för samlingar (Bibliotek Mellansjö)

### [Nyttjandegrad](https://github.com/koha-se/Rapporter/blob/main/Nyckeltal%20f%C3%B6r%20samlingar%20-%20Bibliotek%20Mellansj%C3%B6/Nyttjandegrad.sql)
Nyttjandegrad=Lån per exemplar under det senaste året.

### [Diverse medelvärden](https://github.com/koha-se/Rapporter/blob/main/Nyckeltal%20f%C3%B6r%20samlingar%20-%20Bibliotek%20Mellansj%C3%B6/Diverse%20medelv%C3%A4rden.sql)
Säger förhoppningsvis något om hur aktuellt, använt och slitet beståndet är.

### [Förändringar av beståndet](https://github.com/koha-se/Rapporter/blob/main/Nyckeltal%20f%C3%B6r%20samlingar%20-%20Bibliotek%20Mellansj%C3%B6/F%C3%B6r%C3%A4ndringar%20av%20best%C3%A5ndet.sql)
Antal nyförvärv och gallringar under det senaste året.

### [Hyllvärmare och utlånade exemplar](https://github.com/koha-se/Rapporter/blob/main/Nyckeltal%20f%C3%B6r%20samlingar%20-%20Bibliotek%20Mellansj%C3%B6/Hyllv%C3%A4rmare%20och%20utl%C3%A5nade%20exemplar.sql)
Bibliotek Mellansjös medieplan säger att böcker ska gallras eller magasineras om de inte har varit utlånade på tre år - siffran i den kolumnen visar alltså hur mycket som blir kvar om man följer det som planen säger.

# Låntagarrörlighet

### [Låntagarrörlighet](https://github.com/koha-se/Rapporter/blob/main/L%C3%A5ntagarr%C3%B6rlighet/L%C3%A5ntagarr%C3%B6rlighet.sql)
Hur många låntagare använder andra bibliotek än sitt hembibliotek, och hur många lån gör de?

### [Låntagarrörlighet med postnummer](https://github.com/koha-se/Rapporter/blob/main/L%C3%A5ntagarr%C3%B6rlighet/L%C3%A5ntagarr%C3%B6rlighet%20med%20postnummer.sql)
Samma som ovan, men sorterat på låntagarens postnummer så man kan se vilka områden man täcker in.

# Cirkulation (Stockholms universitetsbibliotek)

### [Antal lån via utlåningsmaskin](https://github.com/koha-se/Rapporter/blob/main/Cirkulation%20-%20Stockholms%20universitetsbibliotek/Antal%20l%C3%A5n%20via%20utl%C3%A5ningsmaskin.sql)
> [!IMPORTANT]
> Kräver att man har aktiverat [loggning för cirkulation](https://koha-community.org/manual/latest/en/html/logspreferences.html#issuelog). 

### [Material under transport](https://github.com/koha-se/Rapporter/blob/main/Cirkulation%20-%20Stockholms%20universitetsbibliotek/Material%20under%20transport.sql)

### [Utlån, Omlån och Återlämning](https://github.com/koha-se/Rapporter/blob/main/Cirkulation%20-%20Stockholms%20universitetsbibliotek/Utl%C3%A5n%2C%20Oml%C3%A5n%20och%20%C3%85terl%C3%A4mning.sql)

### [Material utlånat mellan vissa datum](https://github.com/koha-se/Rapporter/blob/main/Cirkulation%20-%20Stockholms%20universitetsbibliotek/Material%20utl%C3%A5nat%20mellan%20vissa%20datum.sql)

### [Återlämnad per timme, dag, månad, år](https://github.com/koha-se/Rapporter/blob/main/Cirkulation%20-%20Stockholms%20universitetsbibliotek/%C3%85terl%C3%A4mnad%20per%20timme%2C%20dag%2C%20m%C3%A5nad%2C%20%C3%A5r.sql)

### [Antal utlån per år av böcker på svenska](https://github.com/koha-se/Rapporter/blob/main/Cirkulation%20-%20Stockholms%20universitetsbibliotek/Antal%20utl%C3%A5n%20per%20%C3%A5r%20av%20b%C3%B6cker%20p%C3%A5%20svenska.sql)
Väldigt tung och långsam fråga!

### [Antal utlån per år av böcker på nationella minoritetsspråk](https://github.com/koha-se/Rapporter/blob/main/Cirkulation%20-%20Stockholms%20universitetsbibliotek/Antal%20utl%C3%A5n%20per%20%C3%A5r%20av%20b%C3%B6cker%20p%C3%A5%20nationella%20minoritetsspr%C3%A5k.sql)
Väldigt tung och långsam fråga!

# Samlingar (Stockholms universitetsbibliotek)

> [!NOTE]
> Man kan behöva ändra frågorna utifrån egna behov. Exempelvis: LibrisID - strängen funkar om man har LibrisID i 035. Har man LibrisID i 001 behöver man ändra samt då också ta bort: `and contains(text(), "LIBRIS")`

### [Bestånd utifrån DDK](https://github.com/koha-se/Rapporter/blob/main/Samlingar%20-%20Stockholms%20universitetsbibliotek/Best%C3%A5nd%20utifr%C3%A5n%20DDK.sql)

### [Bestånd utifrån SAB](https://github.com/koha-se/Rapporter/blob/main/Samlingar%20-%20Stockholms%20universitetsbibliotek/Best%C3%A5nd%20utifr%C3%A5n%20SAB.sql)

### [Lista över bestånd](https://github.com/koha-se/Rapporter/blob/main/Samlingar%20-%20Stockholms%20universitetsbibliotek/Lista%20%C3%B6ver%20best%C3%A5nd.sql)

### [Material anskaffat mellan vissa datum](https://github.com/koha-se/Rapporter/blob/main/Samlingar%20-%20Stockholms%20universitetsbibliotek/Material%20anskaffat%20mellan%20vissa%20datum.sql)

### [Material utlånat mellan vissa datum](https://github.com/koha-se/Rapporter/blob/main/Samlingar%20-%20Stockholms%20universitetsbibliotek/Material%20utl%C3%A5nat%20mellan%20vissa%20datum.sql)

# Skapa länkar i rapporter

### Katalogposter

#### [Länk till katalogpost](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/Katalogpost.sql)

#### [Redigera katalogpost](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/Katalogpost%20redigera.sql)

#### [Redigera katalogpost, öppna flik 9](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/Katalogpost%20redigera%2C%20flik%209.sql)
> [!NOTE]
> Byt flik genom att ändra `#tab9XX_panel` till `#tab0XX_panel`, `#tab1XX_panel` etc.

#### [Redigera katalogpost, spara med bibliografisk ramverk](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/Katalogpost%20redigera%2C%20bibliografiskt%20ramverk.sql)
> [!NOTE]
> Välj vilket ramverk som ska användas genom att redigera `&frameworkcode=VR`. I detta fall är `VR` ramverkets kod. 

### Exemplar

#### [Redigera exemplar](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/Exemplarpost%2C%20redigera.sql)

#### [Exemplar, status med mera](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/Exemplarpost%2C%20status%20med%20mera.sql)

#### [Flytta exemplar till annan katalogpost](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/Exemplarpost%2C%20flytta%20exemplar%20till%20annan%20katalogpost.sql)
> [!NOTE]
> Katalogpostens biblionummer måste läggas in i koden: `biblionumber=309518`.


### Låntagarkonton

#### [Länk till låntagarkonto](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/L%C3%A5ntagarpost.sql)

#### [Låntagare, fliken "Låna ut"](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/L%C3%A5ntagarpost%2C%20utl%C3%A5ning.sql)

#### [Låntagare, fliken "Meddelanden"](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/L%C3%A5ntagarpost%2C%20skickade%20meddelanden.sql)

#### [Låntagare, fliken "Avgifter"](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/L%C3%A5ntagarpost%2C%20avgifter.sql)

#### [Låntagare, fliken "Lånehistorik"](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/L%C3%A5ntagarpost%2C%20l%C3%A5nehistorik.sql)

#### [Låntagare, begränsningar](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/L%C3%A5ntagarpost%2C%20begr%C3%A4nsningar.sql)

#### [Låntagare, betala förseningsavgift](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/L%C3%A5ntagarpost%2C%20betala%20avgift.sql)

#### [Låntagare, skriv av avgift](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/L%C3%A5ntagarpost%2C%20skriv%20av%20avgift.sql)

#### [Radera låntagare](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/L%C3%A5ntagarpost%2C%20radera%20konto.sql)

### Reservationer

#### [Pausa/återuppta reservation](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/Reservation%2C%20pausa%20och%20%C3%A5teruppta.sql)

### Katalogsökning

#### [Sökning efter andra titlar av samma författare](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/S%C3%B6kning%2C%20andra%20titlar%20av%20f%C3%B6rfattare.sql)

### Externa tjänster

#### [Söka telefonnummer i Eniro](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/Eniro%2C%20sl%C3%A5%20upp%20telefonnummer.sql)

#### [Sökning i Libris webbsök](https://github.com/koha-se/Rapporter/blob/main/Skapa%20l%C3%A4nkar%20i%20rapporter/Libris%20webbs%C3%B6k.sql)
> [!NOTE]
> Fungerar endast om man har LibrisID i fält 035

# Rapporter som behöver anpassas innan man kan använda dem

> [!WARNING]
> Rapporterna i detta avsnitt innehåller hårdkodade värden som kan vara unika för det bibliotek som skrivit rapporten. Om man klistrar in dem i sin Koha-installation utan att redigera dem kommer man förmodligen få märkliga resultat. 
> 
> Man kan använda dessa rapporter som inspiration eller redigera dem så att de fungerar i ens egen Koha-installation.

### [Framtagningslista](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Musik%20och%20teaterbiblioteket/Framtagningslista.sql) (Musik och teaterbiblioteket)

### [Aktiva låntagare](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Musik%20och%20teaterbiblioteket/Aktiva%20l%C3%A5ntagare.sql) (Musik och teaterbiblioteket)

### [Registrerade låntagare](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Musik%20och%20teaterbiblioteket/Registrerade%20l%C3%A5ntagare.sql) (Musik och teaterbiblioteket)

### [Nya låntagare](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Musik%20och%20teaterbiblioteket/Nya%20l%C3%A5ntagare.sql) (Musik och teaterbiblioteket)

### [Lån fördelat på län](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Musik%20och%20teaterbiblioteket/L%C3%A5n%20f%C3%B6rdelat%20p%C3%A5%20l%C3%A4n.sql) (Musik och teaterbiblioteket)

### [Gallringslista](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/Gallringslista.sql) (Bibliotek Mellansjö)

### KB-statistik (Bibliotek Mellansjö)
> [!NOTE]
> Bibliotek Mellansjö har 42 bibliotek som ska redovisa kommunvis av de åtta kommunerna. För att slippa köra alla rapporter 42 gånger och sedan summera resultaten har vi skapat auktoriserade värden för kommuner.
> 
> Först behöver man skapa grupper av bibliotek. Det gör man under [Administration > Biblioteksgrupper](https://koha-community.org/manual/latest/en/html/administration.html#library-groups).
> 
> När det finns färdiga grupper kan man köra denna rapport: `SELECT parent_id, title, description, branchcode FROM library_groups ORDER BY parent_id`. Notera hur siffrorna i första kolumnen hör ihop med biblioteksgrupperna: 24 för biblioteken i Gullspångs kommun 28 för biblioteket i Hjo kommun 45 för biblioteken i Karlsborgs kommun och så vidare.
> 
> Gå sedan in på [Administration > Auktoriserade värden > Ny kategori](https://koha-community.org/manual/latest/en/html/administration.html#adding-new-authorized-values) och döp den nya kategorin till ”librarygroupsparentid”. Klicka sedan på ”Nytt auktoriserat värde för librarygroupsparentid”. Lägg in siffrorna du fick ovan för de olika kommunerna som auktoriserat värde och kommunnamnet som beskrivning.
> 
> Nedan finns rapporter som använder detta auktoriserade värde för att gruppera statistiken kommunvis, samt rapporter som inte gör någon grupperering av resultatet. 

* [Fråga 10, Fysiskt bestånd](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik/Fr%C3%A5ga%2010%2C%20Fysiskt%20best%C3%A5nd.sql)
* [Fråga 10, Fysiskt bestånd - kommunvis](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik%2C%20kommunvis/Fr%C3%A5ga%2010%2C%20Fysiskt%20best%C3%A5nd.sql)
* [Fråga 10, Fysiskt bestånd - krångligare version](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik/Fr%C3%A5ga%2010%2C%20Fysiskt%20best%C3%A5nd%20-%20kr%C3%A5ngligare%20version.sql)

* [Fråga 10, Fysiskt nyförvärv](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik/Fr%C3%A5ga%2010%2C%20Fysiskt%20nyf%C3%B6rv%C3%A4rv.sql)
* [Fråga 10, Fysiskt nyförvärv - kommunvis](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik%2C%20kommunvis/Fr%C3%A5ga%2010%2C%20Fysiskt%20nyf%C3%B6rv%C3%A4rv.sql)

* [Fråga 10, Tidskrifter](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik/Fr%C3%A5ga%2010%2C%20Tidskrifter.sql)
* [Fråga 10, Tidskrifter - kommunvis](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik%2C%20kommunvis/Fr%C3%A5ga%2010%2C%20Tidskrifter.sql)

* [Fråga 11, Olika bestånd - skönlitteratur genom hyllsignum](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik/Fr%C3%A5ga%2011%2C%20Olika%20best%C3%A5nd%20-%20sk%C3%B6nlitteratur%20genom%20hyllsignum.sql)
* [Fråga 11, Olika bestånd - skönlitteratur genom placering](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik/Fr%C3%A5ga%2011%2C%20Olika%20best%C3%A5nd%20-%20sk%C3%B6nlitteratur%20genom%20placering.sql)
* [Fråga 11, Olika bestånd - kommunvis](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik%2C%20kommunvis/Fr%C3%A5ga%2011%2C%20Olika%20best%C3%A5nd.sql)

* [Fråga 11, Olika nyförvärv](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik/Fr%C3%A5ga%2011%2C%20Olika%20nyf%C3%B6rv%C3%A4rv.sql)
* [Fråga 11, Olika nyförvärv - kommunvis](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik%2C%20kommunvis/Fr%C3%A5ga%2011%2C%20Olika%20nyf%C3%B6rv%C3%A4rv.sql)

* [Fråga 11, Olika utlån](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik/Fr%C3%A5ga%2011%2C%20Olika%20utl%C3%A5n.sql)
* [Fråga 11, Olika utlån - kommunvis](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik%2C%20kommunvis/Fr%C3%A5ga%2011%2C%20Olika%20utl%C3%A5n.sql)

* [Fråga 12, Frågor om språk](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik/Fr%C3%A5ga%2012%2C%20Fr%C3%A5gor%20om%20spr%C3%A5k.sql)
* [Fråga 12, Frågor om språk - kommunvis](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik%2C%20kommunvis/Fr%C3%A5ga%2012%2C%20Fr%C3%A5gor%20om%20spr%C3%A5k.sql)

* [Fråga 14, Lånestatistik](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik/Fr%C3%A5ga%2014%2C%20L%C3%A5nestatistik.sql)
* [Fråga 14, Lånestatistik - kommunvis](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik%2C%20kommunvis/Fr%C3%A5ga%2014%2C%20L%C3%A5nestatistik.sql)

* [Fråga 16, Fjärrlån](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik/Fr%C3%A5ga%2016%2C%20Fj%C3%A4rrl%C3%A5n.sql)
* [Fråga 16, Fjärrlån - kommunvis](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik%2C%20kommunvis/Fr%C3%A5ga%2016%2C%20Fj%C3%A4rrl%C3%A5n.sql)

* [Fråga 19, Aktiva låntagare](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik/Fr%C3%A5ga%2019%2C%20Aktiva%20l%C3%A5ntagare.sql)
* [Fråga 19, Aktiva låntagare - kommunvis](https://github.com/koha-se/Rapporter/blob/main/Rapporter%20som%20kr%C3%A4ver%20anpassning/Bibliotek%20Mellansj%C3%B6/KB-statistik%2C%20kommunvis/Fr%C3%A5ga%2019%2C%20Aktiva%20l%C3%A5ntagare.sql)