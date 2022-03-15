# Component

## Feature
De main feature van mijn app is dat de gebruiker aanbevelingen krijgt voor plekken dat die heen kan gaan op basis van de voorkeuren die de gebruiker geeft.
Voor FED heb ik tijdens het registeren dat je als gebruiker je huidige land van afkomst kan aangegeven. Hierbij maak ik gebruik van de RESTCountry DATA api om alle landen en de continent info te krijgen. Daarna kan je als gebruiker de voorkeuren aangeven. Hierbij kan je o.a. aangeven waar je op vakantie wil, bijvoorbeeld in eigen land, hetzelfde continent, of globaal. Dit is op basis van wat de gebruiker tijdens het registeren heeft aangegeven. 

Gebruikers kunnen daarnaast ook zelf recommendations toevoegen op de website.

### Progressive enhancement
Als progressive enhancement probeer ik dat de gebruiker d.m.v. de geolocation web api en reverse geo coding api gewoon zijn of haar locatie kan doorgeven waarbij de dropdown menu direct de juiste land aangeeft. Met die land kan de gebruiker op de voorkeuren pagina aangeven waar die op vakantie wil; in eigen land, zelfde continent of globaal. Daarnaast gebruik ik de Intersection Observer API om de recommendations te laten zien.

Ik heb ook een progressive enhancement voor het toevoegen van een recommendation. Zonder JS kan je wel een recommendation toevoegen maar dan krijg je geen feedback, wanneer JS aan staat krijg je wel een pop up waardoor de gebruiker weet dat het gelukt is.
