# Docker

## Inleiding tot Docker

### Wat is Docker
Docker is een open-source platform dat werd ontworpen voor het bouwen, delen en uitvoeren van applicaties makkelijker te maken op verschillende operating systems. Docker doet dit door de applicaties in containers te plaatsen. 

Maar hoe werkt zo een container en hoe komt deze tot leven?
Een Docker-container begint zijn leven met een Docker file. Een Docker file is een soort tekstbestand dat instructies bevat voor het opbouwen van een Docker-Image. Zo een image bevat alles wat nodig is om een specifieke applicatie uit te voeren. Dan wordt de container gemaakt. Dit is in het kort een geïsoleerde omgeving waarin de applicatie draait. 

### Waarom Docker gebruiken?
Docker wordt voor verschillende redenen gebruikt, maar de grootste en belangrijkste reden is "containerization". Containerization is een methode waarmee applicaties kunnen worden ingepakt in containers. Elke container wordt uitgevoerd vanuit het operating system van de host, waardoor applicaties consistent kunne worden uitgevoerd, ongeacht het operating system waarin ze worden ingezet. 

Maar wat zijn nu de voordelen van containerization? Het heeft 5 grootte voordelen. Het eerste voordeel word "lightweight" genoemd. Lightweight containers bevatten alleen de noodzakelijke dependencies en bestanden dat echt nodig zijn om de applicatie te laten runnen, waardoor ze kleiner en efficiënter zijn dan virtuele machines.
Het tweede voordeel wordt "Portable" genoemd. Dit wil zeggen dat de containers makkelijk verplaatst kunnen worden tussen verschillende omgevingen zonder dat er wijzigingen nodig zijn.
Containers zijn ook "Schaalbaar". De containers kunnen snel worden opgestart en beëindigt worden, waardoor ze handig zijn voor het opschalen van applicaties.
Het voorlaatste voordeel is "Isolatie". Doordat elke container zicht in een geïsoleerde omgeving bevindt is de applicatie betrouwbaarder en meer consistent.
Als vijfde en laatste voordeel is er "Efficiëntie". Containers zijn efficiënter en lichter doordat ze allemaal een onderliggende kernel delen. 

## Installatie-instructies
Docker is niet moeilijk om te downloaden. Begin met naar de officiële website te gaan om [Docker te downloaden](https://www.docker.com/). Dan kom je normaal gezien op deze pagina uit.

![Schermafbeelding 2025-04-03 013508](https://github.com/user-attachments/assets/bcfa470d-5731-435c-81f1-932a632d19cd)

Als je op de installatie pagina van Docker bent ga je de knop "Download Docker Desktop" zien staan. Als je hierover hovert met je muis ga je 5 opties zien om Docker te downloaden. De eerste 2 zijn voor Docker op Mac te downloaden, de volgende 2 zijn voor Windows en de laatste is voor Linux. Als je Linux gebruikt kies je natuurlijk voor Linux. Maar als je Mac of Windows gebruikt moet je kijken welke processor je gebruikt en dan voor de downloadoptie kiezen met jouw processor. Ik heb een AMD dus ik ga de demo verderdoen met deze keuze, maar het verschilt niet veel met de rest.

![Schermafbeelding 2025-04-03 013823](https://github.com/user-attachments/assets/5fae4939-4ad8-4924-b798-dd0a220fd039)

Daarna zou, als alles goed gaat, de installatie automatisch beginnen.

![Schermafbeelding 2025-04-03 014046](https://github.com/user-attachments/assets/9527499b-259f-4751-8885-8edaf9eecfb2)

Wanneer je hier dan op klikt gaat Docker beginnen met installeren. Dit kan even duren dus geen zorgen dit is normaal. Wanneer Docker dan geïnstalleerd is gaat het, bij mij toch op Windows, vragen om Windows opnieuw op te starten.

![Schermafbeelding 2025-04-03 014333](https://github.com/user-attachments/assets/f490c8b6-d4a3-4d61-ae59-0bff32b331a9)

Wanneer je dit gedaan hebt zou Docker geïnstalleerd moeten zijn.

![Schermafbeelding 2025-04-03 015410](https://github.com/user-attachments/assets/99c17c17-db37-482b-b3d9-54a46cf606e2)

Dan wanneer je Docker Desktop opent, en alles is goed verlopen, zou het er zo moeten uitzien.

![image](https://github.com/user-attachments/assets/b43df0ea-4968-4cad-a0bf-ccb3cef78e5c)

## Basiscommando's & Docker 101

Wanneer Docker succesvol is geïnstalleerd is het aangeraden om Docker 101 te volgen. Dit is handig zodat je Docker leert gebruiken en de basiscommandos leert kennen. Ga naar de [Docker 101 tutorial website] om aan de tutorial te beginnen(https://www.docker.com/101-tutorial/).

Wanneer je de pagina opent vraagt de website of je wilt beginnen om Docker te downloaden. Dit mag je natuurlijk overslaan omdat we dit juist gedaan hebben. Scrol naar onder om met de tutorial te beginnen. Er staat dan of je de tutorial wil doen via "Docker Desktop" of met "Play with Docker". Wij hebben net Docker Desktop geïnstalleerd dus gaan hier mee verdergaan. 

![image](https://github.com/user-attachments/assets/14332ffc-6345-4dff-8fe7-1855e08b208d)

Voordat we echt met de tutorial kunnen beginnen moeten we nog een paar stappen volgend zoals op de website staat weergegeven. 
1. Begin met Docker Desktop te openen
2. Open je terminal in Docker Desktop en type het commando (je kan de terminal rechts onderaan vinden)
```terminal
docker run -dp 80:80 docker/getting-started
```

![image](https://github.com/user-attachments/assets/d00fd455-63ec-4c83-bc7a-9b85748deedb)

3. Open je browser en ga naar je [localhost](http://localhost). Als je geen errors hebt gekregen zou je dit moeten zien:

![image](https://github.com/user-attachments/assets/329a168f-40d5-4c92-ba59-a044a6a1bea7)


## Dockerfile

## Docker compose