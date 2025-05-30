# Databanken

## MongoDB
MongoDB is een NoSQL-database die JSON-formaat gebruikt om gegevens op te slaan in collecties. Maar waarom is MongoDB zo populair? Laten we eerst kijken naar het verschil tussen een NoSQL-database, zoals MongoDB, en een SQL-database zoals MySQL.

### NoSQL-database vs SQL-database

#### SQL-database
Een SQL-database, ofwel relationele database, betekent dat gegevens worden opgeslagen in tabellen, rijen en kolommen. Je kunt het vergelijken met een spreadsheet, maar dan betrouwbaarder en complexer. Enkele bekende SQL-databases zijn: MySQL, PostgreSQL en Microsoft SQL Server.

#### NoSQL-database
Daarnaast bestaat er niet-relationele databases of NoSQL-databases. Deze zijn ontworpen voor meer flexibiliteit, snelheid en eenvoudiger beheer in vergelijking met SQL-databases. Binnen NoSQL-databases bestaan verschillende types. MongoDB, een van de populairste NoSQL-databases, werkt documentgebaseerd. Cassandra, een andere populaire database, werkt kolomgebaseerd.

### Verschil in queries en resultaten
Voordat we dieper ingaan op MongoDB, bekijken we eerst het verschil in queries en resultaten tussen SQL- en NoSQL-databases.

#### SQL
```sql
SELECT department_name, manager_id
FROM tbldepartment
WHERE manager_id IS NULL
```

| department_name | achternaam |
|-----------------|------------|
| Sales           | NULL       |
| HR              | NULL       |
| Marketing       | NULL       |
| IT              | NULL       |
| Finance         | NULL       |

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
Een van de snelst groeiende sectoren sinds de coronapandemie is e-commerce. E-commercebedrijven maken vaak gebruik van NoSQL-databases zoals MongoDB. Een bekend voorbeeld hiervan is bol.com.

Op bol.com kun je allerlei verschillende producten kopen, van babykleding tot PlayStation 5-consoles en tuingereedschap. Als je zulke uiteenlopende producten wilt toevoegen aan een database, gaat dat efficiënter met MongoDB. Dit komt doordat je elk product unieke velden kunt meegeven zonder vast te zitten aan een strikte datastructuur.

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

MongoDB slaat gegevens op in BSON (Binary JSON), wat eenvoudig om te zetten is naar JSON-formaat. Aangezien de meeste API's gebruikmaken van JSON, maakt dit MongoDB extra geschikt voor moderne webapplicaties.

## Installatie
Nu we weten wat een NoSQL-database en MongoDB zijn, gaan we kijken hoe we MongoDB kunnen beheren met behulp van een Docker-container.

### Docker Run
Laten we beginnen met het starten van MongoDB met Docker Run. Open een terminal in een directory naar keuze.

![image](https://github.com/user-attachments/assets/d972ad63-dacf-48a9-8586-2d4b60f08b4b)

Gebruik vervolgens het volgende commando. In het Docker Cheat Sheet kun je zien wat alles in dit commando doet en betekent:
```terminal
docker run -d --name mongo-demo -e MONGO_INITDB_ROOT_USERNAME=mongoadmin -e MONGO_INITDB_ROOT_PASSWORD=mongoadmin -p 27017:27017 mongo:7.0
```

Om te controleren of je container draait, kun je het volgende commando gebruiken:
```terminal
docker ps
```

Als je dit ziet staan, werkt alles tot nu toe:

![image](https://github.com/user-attachments/assets/1e96fe6c-11b2-48ff-a633-369960ef8c9d)

### Volume
Als alles goed gaat en de container draait, kun je verbinden en de database gebruiken. Maar voordat we verder gaan, voegen we eerst "volumes" toe aan de container. Zonder volume zou alle data verloren gaan als we de container afsluiten of verwijderen, wat we absoluut niet willen.

Om een volume toe te voegen, voegen we iets kleins toe aan het vorige commando:
```terminal
docker run -d --name mongo-demo -e MONGO_INITDB_ROOT_USERNAME=mongoadmin -e MONGO_INITDB_ROOT_PASSWORD=mongoadmin -p 27017:27017 -v mongodemo:/data/db mongo:7.0
```

In Docker Desktop zou je nu deze container moeten zien staan (de ID verschilt per gebruiker):

![image](https://github.com/user-attachments/assets/880c5542-ad01-4d46-be16-9ef29216ce61)

En bij volumes in Docker Desktop zou je het aangemaakte volume moeten kunnen zien:

![image](https://github.com/user-attachments/assets/68f192dc-4a2e-489c-b06f-cc2f70e0fc4b)

### Verbinden met MongoDB
Open VSCode en ga naar het extensies-tabblad. Zoek naar de extensie "MongoDB for VS Code" en installeer deze.

![image](https://github.com/user-attachments/assets/bb9a3196-d2cb-427e-aff5-b62e29c89925)

Na installatie zou je een nieuw icoon aan de linkerkant van je scherm moeten zien met het MongoDB-logo. Klik hierop.

![image](https://github.com/user-attachments/assets/620bb45d-ce6e-40d0-88f0-f03a9b819132)

Klik dan op "Add Connection":

![image](https://github.com/user-attachments/assets/c2663d0e-b8d1-4159-92b7-800ef69a2d18)

Er zou nu een nieuw venster moeten openen om een nieuwe verbinding toe te voegen. Klik dan op "Open Form" aan de rechterkant van het venster.

![image](https://github.com/user-attachments/assets/40953648-f646-46e0-860b-e2b5fbb60e3e)

Bij de general settings hoef je normaal gesproken niets te wijzigen. Controleer of het er zo uitziet als op de onderstaande afbeelding:

![image](https://github.com/user-attachments/assets/40b23eaf-d609-420c-94c1-c0df2bdb659a)

Naast de general settings zou je ook een authentication-optie moeten zien. Kies hier voor "Username/Password" en vul je gebruikersnaam en wachtwoord in. Dit zijn dezelfde gegevens als in je ```docker run ...```-commando.

![image](https://github.com/user-attachments/assets/53e5b21e-bca1-4a8b-9544-5642c67653ee)

Als de verbinding is gelukt, zou je deze ook in het MongoDB-menu in VSCode moeten zien staan.

![image](https://github.com/user-attachments/assets/f4ffcc46-5f90-44f1-87b0-a52e8a4558c6)

Nu is het tijd om een database aan te maken. Klik met de rechtermuisknop op "localhost:27017" en kies "Add database":

![image](https://github.com/user-attachments/assets/b0971a3c-0bd5-4db4-a9e1-981c233a720e)

Er opent een nieuw ```js```-bestand om een nieuwe database te maken. Verwijder eerst alle commentaar om het overzichtelijk te houden.

![image](https://github.com/user-attachments/assets/37da38a2-4cd6-4371-a3f4-53ba1bec9257)

Wijzig de naam van de database en de collecties naar keuze. Maak vervolgens een nieuwe collectie aan met:
```js
const database = "demo";
const collectionName = "users";

// Create a new database.
use(database);

// Create a new collection.
const collection = db.getCollection(collectionName);
```

Maak een array van gebruikers (je kunt zelf kiezen wat je in je database plaatst) en voeg deze toe aan de collectie:
```js
const users = [
  { name: "User 1", email: "user1@example.com" },
  { name: "User 2", email: "user2@example.com" },
  { name: "User 3", email: "user3@example.com" },
  { name: "User 4", email: "user4@example.com" },
  { name: "User 5", email: "user5@example.com" },
];

collection.insertMany(users);
```

Om te controleren of de gebruikers correct zijn toegevoegd aan de collectie, kun je het "find"-commando gebruiken:
```js
collection.find();
```

Er zou een pop-up moeten verschijnen. Klik op "Ja" en aan de rechterkant zou je een nieuw tabblad moeten zien met het resultaat van het laatste commando dat je hebt uitgevoerd in VSCode (in ons geval ```collection.find();```).

![image](https://github.com/user-attachments/assets/a0133fba-83c9-4b9a-97ee-475b8f9d53ac)

**Tot hier loopt de tutorial om een MongoDB-database te draaien en te beheren met behulp van Docker.**