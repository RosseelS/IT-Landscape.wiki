# 📑 Docker Cheat Sheet

```terminal
docker run -d -p 80:80 docker/getting-started
```

- **```docker run```**: Commando om een container te starten vanuit een image
- **```-d```**: Dit staat voor "detached mode". Hierdoor wordt de container gestart zonder dat je terminal wordt bezet, je kunt dus nog andere commando’s uitvoeren terwijl je container aan het draaien is
- **```-p 80:80```**: Dit is de "poortmapping". Hierdoor draait de container op poort 80
- **```docker/getting-started```**: dit is de naam van de image die gebruikt wordt

---

```terminal
docker build -t getting-started .
```

- **```docker build```**: bouwt een image vanuit een Dockerfile
- **```-t```**: stelt een tag in voor de image
- **```getting-started```**: naam of tag die je toewijst aan de image
- **```.```**: dit betekent dat de huidige directory als buildcontext wordt gebruikt; Docker zoekt hier naar de Dockerfile

---

```terminal
docker run -dp 3000:3000 getting-started
```

- **```docker run```**: dit start de container op
- **```-d```**: Dit staat voor "detached mode". Hierdoor wordt de container gestart zonder dat je terminal wordt bezet, je kunt dus nog andere commando’s uitvoeren terwijl je container aan het draaien is
- **```-p 3000:3000```**: Dit is de "poortmapping". Hierdoor draait de container op poort 3000
- **```getting-started```**: de naam of de tag van de Docker Image

---

``` terminal
docker stop [container-id]
```

- **```docker stop```**: stopt met het draaien van een container
- **```[container-id]```**: ID of naam van de container die je wilt stoppen

---

```terminal
docker ps
```

- **```docker ps```**: geeft een lijst van alle draaiende containers met hun naam, ID, ...

---

```terminal
docker rm -f [container-id]
```

- **```docker rm```**: verwijdert een bestaande container
- **```-f```**: "forceert" het stoppen van de container als deze nog aan het draaien is
- **```[container-id]```**: ID of naam van de container die je wilt verwijderen

---

```terminal
docker login -u YOUR-USER-NAME
```

- **```docker login```**: hiermee kun je inloggen op Docker Hub via de command line
- **```-u YOUR-USER-NAME```**: de gebruikersnaam waarmee je wilt inloggen (hierna wordt nog om je wachtwoord gevraagd)

---

```terminal
docker tag getting-started YOUR-USER-NAME/getting-started
```

- **```docker tag```**: geef een image een naam/alias
- **```getting-started```**: de naam of de tag van de Docker Image
- **```YOUR-USER-NAME/getting-started```**: nieuwe naam voor de image in dat formaat

---

```terminal
docker push YOUR-USER-NAME/getting-started
```

- **```docker push```**: uploadt een Docker image naar Docker Hub
- **```YOUR-USER-NAME/getting-started```**: naam van de image

---

```terminal
docker run -d --name mongo-demo -e MONGO_INITDB_ROOT_USERNAME=mongoadmin -e MONGO_INITDB_ROOT_PASSWORD=mongoadmin -p 27017:27017 -v mongodemo:/data/db mongo:7.0
```

- **```docker run```**: dit start de container op
- **```-d```**: Dit staat voor "detached mode". Hierdoor wordt de container gestart zonder dat je terminal wordt bezet, je kunt dus nog andere commando’s uitvoeren terwijl je container aan het draaien is
- **```--name mongo-demo```**: geef de container de naam "mongo-demo"
- **```MONGO_INITDB_ROOT_USERNAME=mongoadmin```**: stel de variabele voor de rootgebruikersnaam in op mongoadmin
- **```MONGO_INITDB_ROOT_PASSWORD=mongoadmin```**: stel het wachtwoord voor de root in op mongoadmin
- **```-p 27017:27017```**: Dit is de poortmapping. Hierdoor draait de container op poort 27017
- **```-v mongodemo:/data/db```**: maakt een volume genaamd mongodemo dat wordt opgeslagen in /data/db
- **```mongo:7.0```**: Geeft aan welke Docker Image er moet worden gepulled

---
