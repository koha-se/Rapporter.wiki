# Författarfonden

### [Rapport #1 - Författarfonden, antal utlån](https://github.com/koha-se/Rapporter/blob/main/F%C3%B6rfattarfonden/F%C3%B6rfattarfonden%2C%20antal%20utl%C3%A5n.sql)

### [Rapport #2 - Författarfonden, antal referensexemplar](https://github.com/koha-se/Rapporter/blob/main/F%C3%B6rfattarfonden/F%C3%B6rfattarfonden%2C%20antal%20referensexemplar.sql)

Författarfonden har skapat script för vidarebearbetning av resultatet från de här rapporterna - så det är smidigt för fonden om alla Koha-bibliotek kör dessa rapporter.

Ett par saker att kontrollera innan ni kör rapporterna under "Koha to Marc mapping": 
- biblioitems.editionstatement ska vara knutet till Marcfält 250$a
- biblio.copyrightdate ska vara knutet till Marcfälten 260$c och 264$c

Författarfonden vill ha resultatet som csv-fil med semikolon som avgränsare.

<img width="292" height="179" alt="image" src="https://github.com/user-attachments/assets/bc447843-7e66-489a-916d-0d9143f71a1d" />

