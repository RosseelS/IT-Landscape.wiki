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