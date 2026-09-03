# Allmänt
Statistik i Koha finns under menyvalet "Mer / Rapporter" och redan från början finns ett antal färdiga rapporter som kan köras genom att klicka på länkarna. Den som vill kan också skapa egen sökningar med hjälp av ett grafiskt gränssnitt även om det kräver viss förståelse av hur informationen är strukturerad i databasen. För den som kan databasspråket SQL finns det mycket goda möjligheter att ta ut egen statistik via SQL-frågor.

Egna SQL-rapporter kan du göra publika och de visas då som JSON-data vilket gör dem mycket användbara för att t.ex. förse en egen widget i Opac med rådata. I normalfallet tittar du på rapporten direkt i Koha och kan därifrån också ladda ned datat till Excel m.fl. för vidare bearbetning.

På den [internationella Wiki-sidan](https://wiki.koha-community.org/wiki/SQL_Reports_Library) finns en mängd rapporter för att ta fram information om cirkulation, låntagare, reservationer, avgifter med mera. Där finns också generella tips för rapport-modulen, exempelvis hur man söker fram marc-data och hur man kan skapa länkar. 

# Författarfonden

### [Rapport #1 - Författarfonden, antal utlån](https://github.com/koha-se/Rapporter/blob/main/F%C3%B6rfattarfonden/F%C3%B6rfattarfonden%2C%20antal%20utl%C3%A5n.sql)

### [Rapport #2 - Författarfonden, antal referensexemplar](https://github.com/koha-se/Rapporter/blob/main/F%C3%B6rfattarfonden/F%C3%B6rfattarfonden%2C%20antal%20referensexemplar.sql)

Författarfonden har skapat script för vidarebearbetning av resultatet från de här rapporterna - så det är smidigt för fonden om alla Koha-bibliotek kör dessa rapporter.

Ett par saker att kontrollera innan ni kör rapporterna under "Koha to Marc mapping": 
- biblioitems.editionstatement ska vara knutet till Marcfält 250$a
- biblio.copyrightdate ska vara knutet till Marcfälten 260$c och 264$c

Författarfonden vill ha resultatet som csv-fil med semikolon som avgränsare.

<img width="292" height="179" alt="image" src="https://github.com/user-attachments/assets/bc447843-7e66-489a-916d-0d9143f71a1d" />

