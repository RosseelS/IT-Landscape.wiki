# :whale2: Docker

## :clipboard: Inhoud
- :bookmark_tabs: [Inleiding tot Docker](#bookmark_tabs-inleiding-tot-docker)
- :question: [Waarom Docker gebruiken?](#question-waarom-docker-gebruiken)
- :floppy_disk: [Installatie-instructies](#floppy_disk-installatie-instructies)
- :school: [Docker 101 & basiscommando's](#school-basiscommandos--docker-101)
- :page_facing_up: [Dockerfile uitleg](#page_facing_up-dockerfile-uitleg)

---

## :bookmark_tabs: Inleiding tot Docker

### Wat is Docker
Docker is een open-source platform dat werd ontworpen voor het bouwen, delen en uitvoeren van applicaties makkelijker te maken op verschillende operating systems. Docker doet dit door de applicaties in containers te plaatsen. 

Maar hoe werkt zo een container en hoe komt deze tot leven?
Een Docker-container begint zijn leven met een Docker file. Een Docker file is een soort tekstbestand dat instructies bevat voor het opbouwen van een Docker-Image. Zo een image bevat alles wat nodig is om een specifieke applicatie uit te voeren. Dan wordt de container gemaakt. Dit is in het kort een geïsoleerde omgeving waarin de applicatie draait. 

### :question: Waarom Docker gebruiken?
Docker wordt voor verschillende redenen gebruikt, maar de grootste en belangrijkste reden is **containerization**. Containerization is een methode waarmee applicaties kunnen worden ingepakt in containers. Elke container wordt uitgevoerd vanuit het operating system van de host, waardoor applicaties consistent kunne worden uitgevoerd, ongeacht het operating system waarin ze worden ingezet. 

Maar wat zijn nu de voordelen van containerization? Het heeft 5 grootte voordelen. Het eerste voordeel word **lightweight** genoemd. Lightweight containers bevatten alleen de noodzakelijke dependencies en bestanden dat echt nodig zijn om de applicatie te laten runnen, waardoor ze kleiner en efficiënter zijn dan virtuele machines.
Het tweede voordeel wordt **Portable** genoemd. Dit wil zeggen dat de containers makkelijk verplaatst kunnen worden tussen verschillende omgevingen zonder dat er wijzigingen nodig zijn.
Containers zijn ook **Schaalbaar**. De containers kunnen snel worden opgestart en beëindigt worden, waardoor ze handig zijn voor het opschalen van applicaties.
Het voorlaatste voordeel is **Isolatie**. Doordat elke container zicht in een geïsoleerde omgeving bevindt is de applicatie betrouwbaarder en meer consistent.
Als vijfde en laatste voordeel is er **Efficiëntie**. Containers zijn efficiënter en lichter doordat ze allemaal een onderliggende kernel delen. 

---

## :floppy_disk: Installatie-instructies
Docker is niet moeilijk om te downloaden. Begin met naar de officiële website te gaan om :floppy_disk: [Docker te downloaden](https://www.docker.com/). Dan kom je normaal gezien op deze pagina uit.

![Schermafbeelding 2025-04-03 013508](https://github.com/user-attachments/assets/bcfa470d-5731-435c-81f1-932a632d19cd)

Als je op de installatie pagina van Docker bent ga je de knop ```Download Docker Desktop``` zien staan. Als je hierover hovert met je muis ga je 5 opties zien om Docker te downloaden. De eerste 2 zijn voor Docker op Mac te downloaden, de volgende 2 zijn voor Windows en de laatste is voor Linux. Als je Linux gebruikt kies je natuurlijk voor Linux. Maar als je Mac of Windows gebruikt moet je kijken welke processor je gebruikt en dan voor de downloadoptie kiezen met jouw processor. Ik heb een AMD dus ik ga de demo verderdoen met deze keuze, maar het verschilt niet veel met de rest.

![Schermafbeelding 2025-04-03 013823](https://github.com/user-attachments/assets/5fae4939-4ad8-4924-b798-dd0a220fd039)

Daarna zou, als alles goed gaat, de installatie automatisch beginnen.

![Schermafbeelding 2025-04-03 014046](https://github.com/user-attachments/assets/9527499b-259f-4751-8885-8edaf9eecfb2)

Wanneer je hier dan op klikt gaat Docker beginnen met installeren. Dit kan even duren dus geen zorgen dit is normaal. Wanneer Docker dan geïnstalleerd is gaat het, bij mij toch op Windows, vragen om Windows opnieuw op te starten.

![Schermafbeelding 2025-04-03 014333](https://github.com/user-attachments/assets/f490c8b6-d4a3-4d61-ae59-0bff32b331a9)

Wanneer je dit gedaan hebt zou Docker geïnstalleerd moeten zijn.

![Schermafbeelding 2025-04-03 015410](https://github.com/user-attachments/assets/99c17c17-db37-482b-b3d9-54a46cf606e2)

Dan wanneer je Docker Desktop opent, en alles is goed verlopen, zou het er zo moeten uitzien.

![image](https://github.com/user-attachments/assets/b43df0ea-4968-4cad-a0bf-ccb3cef78e5c)

---

## :school: Basiscommando's & Docker 101

Wanneer Docker succesvol is geïnstalleerd is het aangeraden om Docker 101 te volgen. Dit is handig zodat je Docker leert gebruiken en de basiscommando's leert kennen. Ga naar de :whale: [Docker 101 tutorial website](https://www.docker.com/101-tutorial/) om aan de tutorial te beginnen. Ik ga met jullie deze tutorial overlopen tot en met het thema **Sharing our App**.

Wanneer je de pagina opent vraagt de website of je wilt beginnen om Docker te downloaden. Dit mag je natuurlijk overslaan omdat we dit juist gedaan hebben. Scrol naar onder om met de tutorial te beginnen. Er staat dan of je de tutorial wil doen via ```Docker Desktop``` of met ```Play with Docker```. Wij hebben net Docker Desktop geïnstalleerd dus gaan hier mee verdergaan. 

![image](https://github.com/user-attachments/assets/14332ffc-6345-4dff-8fe7-1855e08b208d)

Voordat we echt met de tutorial kunnen beginnen moeten we nog een paar stappen volgend zoals op de website staat weergegeven. 
1. :white_check_mark: Begin met Docker Desktop te openen
2. :white_check_mark: Open je terminal in Docker Desktop en type het commando (je kan de terminal rechts onderaan vinden)

```terminal
docker run -dp 80:80 docker/getting-started
```

Ga naar de :bookmark_tabs: [Docker Cheat Sheet](https://github.com/RosseelS/IT-Landscape/wiki/Docker-Cheat-Sheet) om te kijken wat dit commando, en andere commando's, betekenen.

![image](https://github.com/user-attachments/assets/d00fd455-63ec-4c83-bc7a-9b85748deedb)

3. :white_check_mark: Open je browser en ga naar je [localhost](http://localhost). Als je geen errors hebt gekregen zou je dit moeten zien:

![image](https://github.com/user-attachments/assets/329a168f-40d5-4c92-ba59-a044a6a1bea7)

Zoals je hebt gezien is er nu in de Docker Desktop een container aangemaakt. De ```Name``` van deze container is altijd random en bestaat altijd uit twee delen. Dan krijgt de container ook nog een random ```Container ID```. Deze kan gebruikt worden voor verschillende redenen. Bijvoorbeeld om informatie op te vragen, of de container te beheren, ... Dan staat er ook nog de image dit gebruikt is om de container aan te maken. In ons geval is dit ```docker/getting-started```. Dit is ook hetzelfde als we in het commando dat we hebben gebruikt om deze container aan te maken. Dan als laatste nuttige info staat er nog het port waar de container op runt. Deze wordt ook aangegeven in het commando.

![image](https://github.com/user-attachments/assets/37d5e493-31b4-44a9-a7db-dc6b17f6934d)

We hebben nu alles opgestart om er echt aan te beginnen. Ga naar het tweede deel van de tutorial **Our Application**. Hier gaan we leren hoe we een container moeten maken en hoe je een dockerfile aanmaakt. We gaan ook leren hoe we een container en een app kunnen opstarten.

Om de applicatie te krijgen moet je een :open_file_folder: [ZIP-bestand](http://localhost/assets/app.zip) downloaden. Pak daarna het ZIP-bestand uit en open het in Visual Studio Code. Het zou er in Visual Studio Code ongeveer zo moeten uitzien:

![image](https://github.com/user-attachments/assets/5dba42aa-b130-4c77-8592-c58fc4566a56)

We gaan beginnen met een Dockerfile aan te maken. Deze gaat gebruikt worden om container images te maken. Belangrijk is dat de Dockerfile in hetzelfde folder (normaal gezien root) als de ```package.json``` file en dat het geen extensie heeft.

![image](https://github.com/user-attachments/assets/2149508e-6905-4f89-aac1-b0ac6fc4fb1b)

In het Dockerfile bestand zet de volgende code:

```Dockerfile
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
```

Open daarna, in Visual Studio Code zelf niet in Docker Desktop, een terminal. Zorg ervoor dat de terminal zich in de root bevindt. Gebruik wanneer je je in de juiste directory bevindt het volgende Docker commando (alle commando's en wat ze doen staan in de cheat sheet):

```terminal
docker build -t getting-started .
```

Om de docker image te openen moet je het volgende commando gebruiken:

```terminal
docker run -dp 3000:3000 getting-started
```

Als je geen errors ziet in de terminal en je naar de volgende :link: [link](http://localhost:3000/) bevind zou je de TODO app moeten zien.

![image](https://github.com/user-attachments/assets/0580b63b-cdfc-4663-b3b3-4ce558590826)

Om te controleren of echt alles werkt kan je proberen om een paar activiteiten aan de TODO lijst toe te voegen.

![image](https://github.com/user-attachments/assets/6ff2be72-1cd0-4524-81a2-b611db63dca3)

Door het vorige commando uitgevoerd te hebben ga je in je Docker Desktop ook een tweede container zien. Dit komt door de -d tag uit het commando. Bekijk het :bookmark_tabs: [Docker Cheat Sheet](https://github.com/RosseelS/IT-Landscape/wiki/Docker-Cheat-Sheet) om te kijken waarom dit gebeurt. 

Wanneer alles correct werkt kan je naar het volgende deel van de tutorial gaan genaamd **Updating our App**. Hier wordt gevraagd om iets aan de code aan te passen. Wanneer er nog geen TODO items zijn staat er de boodschap ```No items yet! Add one above!```, en men wilt da dit wordt veranderd naar ```You have no todo items yet! Add one above!```. Dit ga je in de code zelf moeten aanpassen.

Ga naar ```src/static/js/app.js``` en verander dit stuk code naar:

```html
<p className="text-center">You have no todo items yet! Add one above</p>
```

Omdat we iets hebben aangepast in de code gaan we nu ook de Docker Image moeten updaten. Dit kan je opnieuw doen met het commando dat we daarjuist ook al gebruikt hebben om een Docker Image aan te maken:

```terminal
docker build -t getting-started .
```

Herstart de applicatie opnieuw om de veranderingen te zien in de browers door het volgende commando uit te voeren:

```terminal
docker run -dp 3000:3000 getting-started
```

Deze keer moet je normaal gezien een error tegenkomen in de terminal, deze krijgen we te zien omdat we onze vorige container nog niet hebben afgesloten.

![image](https://github.com/user-attachments/assets/663b989a-1ded-4ee7-a363-b226ebe902bc)

Door dit probleem op te lossen moeten we onze vorige Docker Container verwijderen. Dit gaan we in een paar stappen moeten doen.
De eerste stap is om de container te stoppen door middel van het volgend commando:

```terminal
docker stop [container-id]
```

Om het container-id te verkrijgen moet je eerst volgend commando uitvoeren:

```terminal
docker ps
```

Zoals je ziet zouden er twee containers moeten staan, gebruik degene met PORTS 0.0.0.0:3000->3000/tcp.

![image](https://github.com/user-attachments/assets/373002da-0519-4fab-8f4e-13744be6490f)

Voer nu 

```terminal
docker stop 95674dfd7872
``` 

uit met het bijhorende container-id.

> :warning: **Let op:** Het ID van een container is uniek — gebruik dus niet letterlijk `95674dfd7872` maar je eigen ID.

Wanneer je nu terug

```terminal
docker ps
```

uitvoert zal je normaal gezien nog maar 1 draaiende container zien staan, als dit zo is loopt alles goed. Nu kan de de gesloten container verwijderen met het commando:

```terminal
docker rm 95674dfd7872
```

gebruik terug de ID uit vorige commando's.

> :warning: **Let op:** Het ID van een container is uniek — gebruik dus niet letterlijk `95674dfd7872` maar je eigen ID.

In het vervolg kan je het commando

```terminal
docker rm -f [container-id]
```

gebruiken, dit stopt en verwijderd een container in eenzelfde commando. Je kan natuurlijk ook Docker Desktop gebruiken om een container te stoppen en/of verwijderen

![image](https://github.com/user-attachments/assets/f0f2674d-a00d-4d1d-a7d7-dfef1554793b)

Nu kunnen we

```terminal
docker run -dp 3000:3000 getting-started
```

nog eens proberen. Refresh ook je browser om te kijken of je aanpassingen zijn gebeurt. 

![image](https://github.com/user-attachments/assets/d4effc13-345a-410d-bdfb-d1a0d8e904d9)

Proficiat, onze app is klaar voor nu, laten we hem delen met anderen zodat zei onze code ook kunnen gebruiken voor eigen gebruik.
Maar voordat we onze Image kunnen delen met de rest van de wereld moeten we nog een repository op :whale: [Docker Hub](https://hub.docker.com/) aanmaken. Je kan normaal gezien gewoon aanmelden met de gegevens die je hebt gebruikt voor Docker Desktop.

Wanneer je bent ingelogd zou je dit scherm moeten zien.

![image](https://github.com/user-attachments/assets/f319c38f-d9d3-40fc-9e18-504151141952)

Om een repo aan te maken moet je op de ```Create a Repository``` knop drukken.

![image](https://github.com/user-attachments/assets/0af564b8-3843-4e99-9cd9-7d3e065de6ec)

Geeft de repo de naam ```getting-started``` en als je wil kan je een kleine beschrijving invullen, maar dat is niet verplicht. Zorg er ook voor dat je repo op ```Public``` staat, anders ga alleen jijzelf deze repo kunnen zien.

![image](https://github.com/user-attachments/assets/aea2e892-4a0d-406e-8820-ed3f6f7efbf2)

Aan de rechterkant van je scherm in Docker Repository staat volgend commando

```terminal
docker push docker/getting-started
```

Je kan dit al eens uitproberen maar dit gaat nog niet werken. Je gaat eerst moeten inloggen in VSCode op je Docker Repo. Je kan dit ook doen via Docker Desktop, maar in deze tutorial gaan we het via commando's doen. 

```terminal
docker login -u YOUR-USER-NAME
```

Voer daarna het commando

```terminal
docker tag getting-started YOUR-USER-NAME/getting-started
```

uit om je Docker Image een tag te geven

Daarna kan je het push commando nog eens uitvoeren.

```terminal
docker push YOUR-USER-NAME/getting-started
```

Wanneer je dan teruggaat naar je Docker Repository zou je de Image moeten zien.

![image](https://github.com/user-attachments/assets/db79d835-161f-42af-a16c-434cec9d65ec)

Je kan ook zelf checken of andere mensen je code kunnen gebruiken. Ga naar :whale: [Play with Docker](https://labs.play-with-docker.com/). Log vervolgens in met je Docker Hub account. Wanneer je dit hebt gedaan klik dan op ```+ ADD NEW INSTANCE```. 

![image](https://github.com/user-attachments/assets/3a856d8e-10f7-43aa-99d8-a6180bc88185)

Voer in de console het volgende commando uit:

```terminal
docker run -dp 3000:3000 YOUR-USER-NAME/getting-started
```

Wanneer de Image is gepulled en opgestart ga je klik je op de blauwe knop waar ```3000``` staat. Hier zou je dan normaal gezien de TODO app kunnen gebruiken.

![image](https://github.com/user-attachments/assets/f1d7fe0d-d1ce-4267-b5fc-15fecec7fcc4)

![image](https://github.com/user-attachments/assets/3195ed69-1790-4fac-a56e-4237173e7c61)

Tot hier loopt mijn deel van de Docker 101, je kan zeker nog in je eentje verdergaan.

---

## :page_facing_up: Dockerfile
Nu nog een beetje meer informatie over een Dockerfile. Een Dockerfile is wat we al eerste in onze code hebben toegevoegd.

In het kort is een Dockerfile een tekstbestand waarin instructies staan voor het bouwen van een Docker Image. Het bevat alle stappen die nodig zijn om een omgeving te configureren, applicatie te bouwen en de image die nodig is om de applicatie uit te voeren in een container.

Hier kijken we eens naar de Dockerfile dat we hebben gebruikt in de Docker 101 voor de TODO app.

```Dockerfile
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
```

- FROM node:18-alpine: de image die gemaakt wordt gebruikt de officiële Node.js versie 18, gebaseerd op Alpine Linux. Alpine Linux is een beveiliging gerichte Linux applicatie die bekend staat om zijn kleine formaat.
- WORKDIR /app: dit wil zeggen dat alle commando's zich binnen deze container moeten bevinden en moeten worden uitgevoerd in deze map
-- 

---