# CI/CD

## Wat is CI/CD

CI/CD staat voor Continuous Integration & Continuous Delivery (of Deployment). Dit betekent dat er binnen een software project, wanneer een aanpassingen zijn gebeurt aan de code, dat de code regelmatig samenvoegen. Wanneer dit gebeurt gebeuren er achter de schermen allemaal automatische testen, vaak wanneer deze testen dan geslaagd zijn worden de veranderingen in de code gepubliceerd. 

## Voordelen van CI/CD

Door dat deze veranderingen in de code automatisch getest worden zorgt dit voor een snelle ontwikkeling. Men moet niet langer wachten op een team van testers voor dat zien dat hun code niet werkt. 

Door dat alles geautomatiseerd is is de kans op menselijke fouten ook kleiner waardoor de uitkomst van de testen betrouwbaarder zijn. 

Door al deze vorige voordelen kunnen er ook meerdere releases op de markt gebracht worden

## Opzetten CI/CD pipeline in GitHub Actions

In deze tutorial ga ik overlopen hoe je met GitHub een CI/CD pipeline kan opzetten. Wanneer er een aanpassing wordt gemaakt en het naar de main branch op GitHub wordt gepusht gaan er allemaal testen beginnen runnen. Wanneer alle testen slagen word er automatisch een Docker Image gemaakt en wordt deze gepusht naar je Docker Hub repository.

Voor dat je kan verdergaan met deze tutorial heb je dus wel een Docker account nodig. Je gaat ook een project nodig hebben. Welke code je in dit project gebruikt is niet van belang. Je kan ook de code uit mijn repository gebruiken.

### YML

Als je zelf een project hebt gestart zorg er dan voor dat je in de root een directory aanmaakt genaamd ```.github``` met daarin nog een directory genaamd ```workflows```. In de ```workflows```directory maak een bestand aan genaamd ```main.yml``` de naam van het bestand is minder belangrijk, zo lang het maar een ```.yml``` extensie bevat.

Als je de code uit mijn repo hebt gecloned zou dit er allemaal al moeten instaan.

Plak deze code in het ```yml``` bestand:
```yml
name: Publish Docker image

on:
  push:
    branches: ['main']

jobs:
  push_to_registry:
    name: Push Docker image to Docker Hub
    runs-on: ubuntu-latest
    steps:
      - name: Check out the repo
        uses: actions/checkout@v3
      
      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Extract metadata (tags, labels) for Docker
        id: meta
        uses: docker/metadata-action@98669ae865ea3cffbcbaa878cf57c20bbf1c6c38
        with:
          images: sennerosseel/testjodejsapp 
      
      - name: Build and push Docker image
        uses: docker/build-push-action@ad44023a93711e3deb337508980b4b5e9bcdc5dc
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

In het kort betekent deze code "wanneer er een push gebeurt naar de ```main``` branch, voer dan al deze job met al zijn steps uit."

1. Step: Check out the repo
```yml
- name: Check out the repo
        uses: actions/checkout@v3
``

Deze step haal de code uit de GitHub repository zodat het gebruikt kan worden

2. Step: Log in to Docker Hub`
```yml
- name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
```

Hier gaat er ingelogd worden op Docker Hub. De ```USERNAME``` en ```PASSWORD``` moeten wel eerst nog aangemaakt worden. Ga in je eigen GitHub repository naar je settings.

![image](https://github.com/user-attachments/assets/7b5bb035-25a5-429e-af9a-1c4ff08614e3)

Scroll naar beneden tot dat je ```Secrets & Variables``` ziet staan. Kies hier voor ```Actions```.

![image](https://github.com/user-attachments/assets/b6ec8df2-2149-4033-bb19-457ad58876b9)

Klik dan op de groene ```New repository secret```

![image](https://github.com/user-attachments/assets/49a9085c-3ddc-4ade-93ed-e0f076c8d4ab)

Geef de eerste secret de naam ```DOCKER_USERNAME``` en als secret zet je hier je eigen username van Docker en klik dan op ```Add secret```

![image](https://github.com/user-attachments/assets/75f72cfe-4f83-4a2b-b572-4de9ca9860cc)

Doe hetzelfde voor je ```DOCKER_USERNAME```. Voor da je hier je Docker wachtwoord invult, ga eerst naar [deze site](https://app.docker.com/settings/personal-access-tokens) voor een nieuw token te maken. 

We gaan in plaats van je wachtwoord te gebruiken een persoonlijk token aanmaken. Dit is veel veiliger dan je wachtwoord gebruiken.

![image](https://github.com/user-attachments/assets/aff4d827-1622-488a-b469-94c493ff99e8)

Wanneer je op ```Generate new token``` klikt zou je deze pagina moeten zien om een nieuw token toe te voegen.

![image](https://github.com/user-attachments/assets/ec990687-02de-47a1-b50d-dbf7b5e7b3c0)

Kies dan voor deze waarden.

![image](https://github.com/user-attachments/assets/cc9c4b3e-f5ca-4b6e-9840-8127f6377473)

Kopieer direct je nieuwe access token, je kan deze niet opnieuw zien. Wanneer je deze bent vergeten ga je een nieuwe token moeten maken.

![image](https://github.com/user-attachments/assets/8e3c7b8b-180e-4f3f-88ce-59817e5f3828)

Ga dan terug naar je GitHub Secrets en voer deze token in bij je ```DOCKER_PASSWORD```.

3. Step: Extract metadata (tags, labels) for Docker
```yml
- name: Extract metadata (tags, labels) for Docker
        id: meta
        uses: docker/metadata-action@98669ae865ea3cffbcbaa878cf57c20bbf1c6c38
        with:
          images: sennerosseel/testjodejsapp 
```

Deze stap maakt de Docker Image aan met een tag. Verander bij ```images``` de ```sennerosseel``` naar je eigen Docker username.

4. Step: 
```yml
- name: Build and push Docker image
        uses: docker/build-push-action@ad44023a93711e3deb337508980b4b5e9bcdc5dc
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

Hier wordt je Docker Image gepusht naar je Docker Hub repository. Als deze nog niet bestaat wordt deze automatisch aangemaakt.

### Code

Nu kan je een aanpassing maken in je code. Als je met mijn project volgt kan je in de ```index.js``` een nieuw GET request toevoegen.
```js
app.get("test", function (req, res) {
  res.send('{"response": "Great!, The test works!" }');
});
```

Wanneer je dit dan commit en push naar je GitHub repository zou je in de actions tab in GitHub een nieuwe workflow moeten zien verschijnen.

![image](https://github.com/user-attachments/assets/f9ef0a9d-9f54-4454-9fdc-3ebbe9d6e46e)

Wanneer het vinkje groen ziet kan je eens naar je Docker Hub gaan en kijken of de image hier ook is toegevoegd.

![image](https://github.com/user-attachments/assets/2ba03cd4-4483-4dcb-ba67-f0d823072574)

**Nu dat je weet hoe wat een CI/CD pipeline is en hoe je er een kan toevoegen door middel van GitHub Actions**
