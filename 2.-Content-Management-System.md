# CMS

## Wat is een CMS
Een CMS, of ook wel Content Management System genoemd, is een software dat het makkelijk maakt om websites aan te maken via een gebruiksvriendelijke interface. Door verschillende plug-ins te gebruiken kan je een website maken die al aan je wensen voldoet. 

### Plug-ins
Maar wat zijn nu juist die plug-ins. De plug-ins zorgen ervoor dat je functionaliteiten in je website kan implementeren zonder dat je hier voor code moet schrijven.

### Voordelen CMS
Door dat het zo gebruiksvriendelijk is hoef je geen programmeur te zijn om de website te maken. Door de plug-ins en kant-en-klare thema's gaat alles ook veel sneller, niet alles moet van scratch gebouwd worden. 

### Waarom toch geen CMS?
Maar waarom gebruikt niet iedereen een CMS en zijn er toch nog programmeurs, zoals ons, nodig om websites te maken? Een CMS is zeer afhankelijk van de plug-ins dat het gebruikt. Wanneer een van deze plug-ins wordt verwijderd of verouderd geraken en niet worden onderhouden kan dit voor problemen zorgen. Ook door het gebruik van te veel plug-ins kan de website vertragen. 

Men gaat dus eerder voor een CMS website kiezen als men een goedkope en snelle website wil lanceren. Of als men niet de kennis heeft en hier niet voor wil betalen.

## Drupal

Eén van de populairste CMS platformen is Drupal. Drupal is ook zeer gemakkelijk om op te zetten met Docker. Omdat het zo populair is zijn er ook 100-en plug-ins die men al kan gebruiken. Drupal gebruikt de programmeertaal PHP achterliggend om de websites te makeN. Ook is het ontwikkeld door een Belg.

Drupal wordt veel gebruikt voor omdat het goed omgaat met complexe websites met veel verkeer en inhoud. Het wordt vooral veel gebruikt in de Enterprise omgeving. Dat komt vooral door de geavanceerde aanpassingsmogelijkheden en de flexibiliteit bij het verwerken van complexe gegevens. 

Zelfs NASA, Tesla, The Emmy Award, ... websites gebruiken Drupal voor hun websites.

## Opstarten CMS met Docker
Laten we nu zelf eerst Drupal opstarten met Docker. Voor dat we een container voor Drupal starten gaan we een container voor MySQL moeten starten omdat hier al de content van de website, data van gebruikers en meer gaat worden opgeslagen.

Het commando voor een MySQL database te starten via Docker is (in de Docker Cheat Sheet kan je vinden wat alles in dit commando doet):
```terminal
docker run -d --name mysqldatabase -e MYSQL_ROOT_PASSWORD=root mysql:latest
```

Omdat een Drupal server te starten gebruik je volgend commando:
```terminal
docker run -d --name drupalcontainer -p 8080:80 --link mysqldatabase -e MYSQL_USERNAME=root -e MYSQL_PASSWORD=root drupal:latest
```

Om te kijken of beide containers aan het runnen zijn kun je gebruik maken van het ```ps``` commando.
```terminal
docker ps
```

![image](https://github.com/user-attachments/assets/210815c0-4f4c-4553-9ca9-81743b7a4d4f)

Je kan ook naar je Docker Desktop gaan en hier kijken bij het ```Containers``` tabblad of de containers aan het runnen zijn.

![image](https://github.com/user-attachments/assets/19f20a16-4292-4122-a788-d11047f39cb2)

Wanneer beide commandos runnen (zoals hierboven) kan je naar je [localhost:8080](http://localhost:8080/core/install.php) gaan en dan zou volgende pagina moeten verschijnen.

![image](https://github.com/user-attachments/assets/adec4030-16c8-42c4-b99d-fe341f9f5d23)

Bij ```Choose language``` mag je zelf kiezen in welke taal je wil verdergaan, ik ga deze veranderen naar Nederlands voor alles duidelijk te houden. Wanneer je een taal hebt gekozen kan je op de ```Save and continue``` knop drukken.

![image](https://github.com/user-attachments/assets/2f3356e0-9fe9-42cf-a656-8fcf0274b704)

Bij het kiezen van een profiel mag je het op ```Standaard``` laten staan. Klik terug op de ```Opslaan en doorgaan``` knop.

![image](https://github.com/user-attachments/assets/6e31b756-4225-4940-ba13-80383f814098)

Kies hier voor ```MySQL``` als databasetype. Vul bij de ```Databasenaam``` dezelfde naam dat je hebt gekozen bij het aanmaken van je container in (in mijn geval is dit ```mysqldatabase```). Bij ```Databasegebruikersnaam``` en ```Databasewachtwoord``` kies je ook dezelde waarden als in je commandos. 

Bij de ```Uitgebreide opties``` vul je bij ```Host``` ook opnieuw je databasenaam in en laat je de rest op de defaultwaarden staanN.

![image](https://github.com/user-attachments/assets/f56607b7-7e12-40f7-b057-e1dde213067d)

Wacht hierna tot Drupal geïnstalleerd is.

![image](https://github.com/user-attachments/assets/70f33178-bc6c-41c9-8d79-6cfa681dc0f8)

Bij ```Website instellen``` mag je overal kiezen wat je invult. Hieronder staat alles wat ik heb ingevuld, je kan dit zonder problemen overnemen.

![image](https://github.com/user-attachments/assets/80b9e7fd-d8fa-45af-9bb7-9218d2641b39)

Wanneer alles is ingevuld en je op de ```Opslaan en doorgaan``` klikt zou Drupal automatisch moeten openen.

![image](https://github.com/user-attachments/assets/8a8e2722-bfc4-4267-a910-b2754f8680cd)

## CV in Drupal

Nu dat we een Drupal website hebben aangemaakt via Docker gaan we een CV website maken. Via deze pagina kunnen mensen dan je CV bekijken voor toekomstige jobs of andere redenen.

Begin met naar ```Beheren``` en ```Structuur``` te gaan.

![image](https://github.com/user-attachments/assets/2535aad0-4bea-4ab4-abed-c878e8b16588)

Ga hier naar ```Inhoudstypen```.

![image](https://github.com/user-attachments/assets/dd412805-9c39-41a5-b4ba-0193d6d0e189)

Ik ga de ```Eenvoudige pagina``` aanpassen waar ik de CV ga zetten, je kan ook zelf een nieuw inhoudstype toevoegen, maar dit duurt langer :). Ga bij de ```Eenvoudige pagina``` en klik dan op ```Velden beheren```.

![image](https://github.com/user-attachments/assets/46be11ac-94b8-4460-ad06-862ff1a3b55e)

Klik hier op ```+ Een nieuw veld aanmaken```.

![image](https://github.com/user-attachments/assets/9c43ec3c-17ef-47ae-bf38-dd938a377e30)

Wanneer je hier bent kies dan voor de optie ```Bestandsupload``` en ga door.

![image](https://github.com/user-attachments/assets/ad0688a3-132d-4ecd-8ec2-8c8e5be4565b)

Bij ```Label``` vul je ```CV``` in en kies voor een ```Bestand``` en ga dan door.

![image](https://github.com/user-attachments/assets/df6aeac3-9f32-473b-80db-596784512adb)

Scroll naar beneden tot je bij ```Toegestane bestandsextensies``` komt en plak hier 

```txt
pdf doc docx 
```

En kies dan ook voor een maximale bestandsgrootte van 2MB (de maximum) en klik dan op ```Instellingen opslaan```.

![image](https://github.com/user-attachments/assets/25f22c1c-695e-43c2-8804-54216d29dd34)

Nu is het inhoudstype aangemaakt en kunnen we het gebruiken in de inhoud zelf, ga daarom naar ```Beheren``` en  ```Inhoud```

![image](https://github.com/user-attachments/assets/c609b760-8b35-44b0-a6df-835284197d42)

Klik op de knop met ```+ Inhoud toevoegen``` en kies dan voor ```Eenvoudige pagina``` (dit is de pagina dat we net hebben aangepast, als je een nieuwe pagina had gemaakt zou deze hier ook tussen staan als optie).

![image](https://github.com/user-attachments/assets/879f94a9-fee5-448f-98b7-290561c80f8e)

Vul bij de ```Titel``` en titel naar keuze in, geef ook kleine beschrijving over wat er op deze pagina staat (dit is niet verplicht maar kan wel helpen), en bij ```CV``` en ```Bestand kiezen``` upload je je CV. Klik dan op de knop met ```Opslaan```.

![image](https://github.com/user-attachments/assets/839b5167-94df-4e54-b8e3-dcc28e818493)

![image](https://github.com/user-attachments/assets/bf432fdd-ce8d-4a6c-8bef-a7ef85777316)

Normaal gezien zou je dan je pagina moeten kunnen zien!!!

![image](https://github.com/user-attachments/assets/4cea8385-8990-40de-a2ca-87268a300300)

**Tot hier toe de tutorial over CMS en Drupal**