# Docker Cheat Sheet

docker run -d -p 80:80 docker/getting-started
- docker run: Commando om een container te starten vanuit een image
- -d: Dit staat voor "detached mode". Hierdoor wordt de container gestart zonder dat u terminal wordt bezet, u kunt dus nog andere commandos uitvoeren terwijl uw container aan het draaien is
- -p 80:80: Dit is de "poortmapping". Hierdoor draait de container op het port 80
- docker/getting-started: dit is de naam van de image die gebruikt wordt

docker build -t getting-started .
- docker build: build an image from a Dockerfile
- -t: sets a tag for the image
- getting-started: name or tag that you assign to the image
- .: this means to use the current directory as build context, Docker will look for Dockerfile in this directory

docker run -dp 3000:3000 getting-started
- docker run: dit start de container op
- -d: Dit staat voor "detached mode". Hierdoor wordt de container gestart zonder dat u terminal wordt bezet, u kunt dus nog andere commandos uitvoeren terwijl uw container aan het draaien is
- -p 80:80: Dit is de "poortmapping". Hierdoor draait de container op het port 8080
- getting-started: de naam of de tag van de Docker Image

docker stop [container-id]
- docker stop: stopt met het draaien van een commando
- [container-id]: ID of naam van de container die je wilt laten stoppen met draaien

docker ps
- docker ps: geeft een lijst van alle draaiende containers met hun naam, ID, ...

docker rm -f [container-id]
- docker rm: verwijdert een bestaande container
- -f: "forced" het stoppen van de container als deze nog aan het draaien is
- [container-id]: ID of naam van de container die je wilt laten stoppen met draaien

docker login -u YOUR-USER-NAME
- docker login: hiermee kan je inloggen op Docker Hub via een command line
- -u YOUR-USER-NAME: de gebruikersnaam waarmee je wil inloggen (hierna zal er nog om je passwoord gevraagd worden)

docker tag getting-started YOUR-USER-NAME/getting-started
- docker tag: geef een image een naam/alias
- getting-started: de naam of de tag van de Docker Image
- YOUR-USER-NAME/getting-started: nieuwe naam voor de image in dat formaat

docker push YOUR-USER-NAME/getting-started
- docker push: upload docker image naar Docker Hub
- YOUR-USER-NAME/getting-started: naam van de image

docker run -d --name mongo-demo -e MONGO_INITDB_ROOT_USERNAME=mongoadmin -e MONGO_INITDB_ROOT_PASSWORD=mongoadmin -p 27017:27017 -v mongodemo:/data/db mongo:7.0
- docker run: dit start de container op
- -d: Dit staat voor "detached mode". Hierdoor wordt de container gestart zonder dat u terminal wordt bezet, u kunt dus nog andere commandos uitvoeren terwijl uw container aan het draaien is
- --name mongo-demo: geef de container de naam "mongo-demo"
- MONGO_INITDB_ROOT_USERNAME=mongoadmin: stel de variable voor de root gebruikersnaam in met mongoadmin
- MONGO_INITDB_ROOT_PASSWORD=mongoadmin: stel het wachtwoord voor de root in met mongoadmin
- -p 27017:27017: Dit is de "poortmapping". Hierdoor draait de container op het port 27017
-v mongodemo:/data/db: maakt een volume genaamd mongodemo dat word opgeslagen in /data/db
- mongo:7.0: Geeft aan welke Docker Image er moet gepulled worden
