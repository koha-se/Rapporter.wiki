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

# Nyckeltal för samlingar - Bibliotek Mellansjö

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

# Cirkulation - Stockholms universitetsbibliotek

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

# Samlingar - Stockholms universitetsbibliotek

> [!NOTE]
> Du kan behöva ändra frågorna utifrån egna behov. Exempelvis: LibrisID - strängen funkar om man har LibrisID i 035. Har man LibrisID i 001 behöver man ändra samt då också ta bort: `and contains(text(), "LIBRIS")`

### [Bestånd utifrån DDK](https://github.com/koha-se/Rapporter/blob/main/Samlingar%20-%20Stockholms%20universitetsbibliotek/Best%C3%A5nd%20utifr%C3%A5n%20DDK.sql)

### [Bestånd utifrån SAB](https://github.com/koha-se/Rapporter/blob/main/Samlingar%20-%20Stockholms%20universitetsbibliotek/Best%C3%A5nd%20utifr%C3%A5n%20SAB.sql)

### [Lista över bestånd](https://github.com/koha-se/Rapporter/blob/main/Samlingar%20-%20Stockholms%20universitetsbibliotek/Lista%20%C3%B6ver%20best%C3%A5nd.sql)

### [Material anskaffat mellan vissa datum](https://github.com/koha-se/Rapporter/blob/main/Samlingar%20-%20Stockholms%20universitetsbibliotek/Material%20anskaffat%20mellan%20vissa%20datum.sql)

### [Material utlånat mellan vissa datum](https://github.com/koha-se/Rapporter/blob/main/Samlingar%20-%20Stockholms%20universitetsbibliotek/Material%20utl%C3%A5nat%20mellan%20vissa%20datum.sql)