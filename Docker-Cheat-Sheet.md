# Docker Cheat Sheet

docker run -d -p 80:80 docker/getting-started
- docker run: Commando om een container te starten vanuit een image
- -d: Dit staat voor "detached mode". Hierdoor wordt de container gestart zonder dat u terminal wordt bezet, u kunt dus nog andere commandos uitvoeren terwijl uw container aan het draaien is
- -p 80:80: Dit is de "poortmapping". Hierdoor draait de container op het port 80
- docker/getting-started: dit is de naam van de image die gebruikt wordt