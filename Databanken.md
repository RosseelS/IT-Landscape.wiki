# Databanken

## MongoDB
MongoDB is een NoSQL database die JSON-formaat gebruikt om gegevens op te slaan in collecties. Maar waarom is MongoDB zo populair? Laten we eerst kijken naar het verschil tussen een NoSQL database, zoals MongoDB, en een SQL database zoals mySQL.

### NoSQL database vs SQL database

#### SQL database
Een SQL database, of ook wel relationele database genoemd, betekent dat gegevens worden opgeslagen in tabellen, rijen en kolommen. Je kan het een beetje met een spreadsheet vergelijken, maar dan veel betrouwbaarder en ingewikkelder. Een paar bekende SQL-databases zijn: MySQL, PostgreSQL en Microsoft SQL Server.

#### NoSQL database
Dan heb je ook nog een niet-relationele database of een NoSQL database. Deze zijn ontworpen voor meer flexibiliteit te hebben, sneller te werken en makkelijker te beheren zijn in tegenstelling tot SQL databases. Binnen NoSQL databases heb je nog verschillen onder elkaar. MongoDB, een van de populairste NoSQL databases, werkt document-gebaseerd. Cassandra, nog een andere populaire, werkt kolom gebaseerd. 

### Verschil in queries en resultaten
Voor dat we eens dieper ingaan op MongoDB, laten we eerst nog eens kijken naar het verschil in queries en resultaten tussen een SQL en NoSQL databases.

#### SQL
```sql
SELECT department_name, manager_id
FROM tbldepartment
WHERE manager_id IS NULL
```

| department_name | achternaam |
|------------------|------------|
| Sales            | NULL       |
| HR               | NULL       |
| Marketing        | NULL       |
| IT               | NULL       |
| Finance          | NULL       |

#### NoSQL (MongoDB)
```js
db.tbldepartment.find(
  { manager_id: null },
  { department_name: 1, manager_id: 1, _id: 0 }
)
```

```json
[
  { "department_name": "Sales", "manager_id": null },
  { "department_name": "HR", "manager_id": null },
  { "department_name": "Marketing", "manager_id": null },
  { "department_name": "IT", "manager_id": null },
  { "department_name": "Finance", "manager_id": null }
]
```
		
### Praktische toepassingen MongoDB
Eén van de snelst groeiende sectoren sinds de coronaperiode is de e-commerce. E-commercebedrijven maken vaak gebruik van NoSQL-databases zoals MongoDB. Een bekend voorbeeld hiervan is bol.com.

Op bol.com kun je allerlei verschillende producten kopen, van babykleding tot PlayStation 5-consoles en tuingereedschap. Als je zulke uiteenlopende producten wilt toevoegen aan een database, gaat dat veel efficiënter met MongoDB. Dit komt doordat je elk product unieke velden kunt meegeven zonder vast te zitten aan een strikte datastructuur.

```json
{
  "productType": "babykleding",
  "naam": "Babypyjama met dierenprint",
  "maat": "62",
  "materiaal": "Katoen",
  "prijs": 14.99,
  "merk": "ZachteStart",
  "kleur": "Lichtblauw"
},
{
  "productType": "gameconsole",
  "naam": "PlayStation 5",
  "prijs": 549.99,
  "merk": "Sony",
  "opslagcapaciteit": "1TB",
  "inclusiefController": true,
  "ondersteundeResoluties": ["1080p", "4K"]
},
{
  "productType": "tuingereedschap",
  "naam": "Elektrische Heggenschaar",
  "prijs": 79.95,
  "merk": "GreenCut",
  "vermogen": "600W",
  "bladlengte": "55cm",
  "gewicht": "2.5kg"
}
```

In een relationele (SQL) database zou je voor elk product verplicht dezelfde kolommen moeten invullen, wat leidt tot veel NULL-waarden voor eigenschappen die niet op elk product van toepassing zijn.

MongoDB slaat gegevens op in BSON (Binary JSON), wat zeer snel om te zetten is naar JSON-formaat. Aangezien de meeste API’s gebruikmaken van JSON, maakt dit MongoDB extra geschikt voor moderne webapplicaties.

## Installatie
Nu dat we weten wat dat een NoSQL database en mongoDB zijn, gaan we eens kijken hoe we mongoDB kan beheren door middel van een Docker Container.

### Docker Run
Laten we beginnen met kijken hoe we een mongdoDB kunnen starten met Docker Run. Begin met een terminal te openen in een directory naar keuze. 
![image](https://github.com/user-attachments/assets/d972ad63-dacf-48a9-8586-2d4b60f08b4b)

Gebruik dan volgend commando, in het Docker Cheat Sheet kan je zien wat alles in dit commando doet en betekent:
```terminal
docker run -d --name mongo-demo -e MONGO_INITDB_ROOT_USERNAME=mongoadmin -e MONGO_INITDB_ROOT_PASSWORD=mongoadmin -p 27017:27017 mongo:7.0
```
Om te kijken of je container aan het runnen is kan je volgend commando gebruiken:
```terminal
docker ps
```

Als je dit ziet staan is alles tot nu toe aan het werken
![image](https://github.com/user-attachments/assets/1e96fe6c-11b2-48ff-a633-369960ef8c9d)

### Volume
Als alles goed gaat en de container aan het runnen is kun je connecteren en de database gebruiken, maar voordat we verder gaan gaan we eerst nog "volumes" toevoegen aan de container. Als we geen volume zouden toevoegen en de container zouden afsluiten of verwijderen, zou alle data verloren geraken, wat we absoluut niet willen.

Om een volume toe te voegen moeten we maar iets klein toevoegen aan het vorige commando
```terminal
docker run -d --name mongo-demo -e MONGO_INITDB_ROOT_USERNAME=mongoadmin -e MONGO_INITDB_ROOT_PASSWORD=mongoadmin -p 27017:27017 -v mongodemo:/data/db mongo:7.0
```
