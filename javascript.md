# Javascript
Dit was het eerste keer dat ik JS gebruikte als een server. In principe was ik bekend met de basis maar toen moesten we met Async and API's werken. In het begin was het voor mij nog een raadsel hoe een API eruit ziet todat ik er achter kwam dat het soms gewoon een ingebouwd stuk code is. 

In het begin wilde ik als web api de geolocation web api en reverse geo coding api gebruiken maar dit was lastig en ik zat er dagen mee te puzzelen. Ik kon moeilijk goede bronnen vinden omdat ik ook niet precies wist hoe ik het moest opzoeken. Daarom heb ik voor de locastorage web api gekozen.

## localstorage web api
Voor mijn app heb ik de local storage web api gekozen om value van de ene naar de andere pagina te overbrengen. Bij de registratie pagina kan de gebruiker aangegeven in welk land hij of zij zich nu bevind. Die data wordt dan doorgegeven d.m.v. de api naar de andere pagina om te bepalen of de gebruiker op vakantie wil in eigen land, hetzelfde continent, of wereldwijd.

Het was een uitdaging om de juiste info op de juiste plek te krijgen maar door de hulp van student assistent Sam is het wel gelukt. 

## REST Countries data api
Om de lijst van landen te krijgen heb ik de REST Countries data api gebruikt. Dit was makkelijk om te laten werken dan de localstorage web api. 
In de voorbeeld gebruikte ze .then en .catch dus hier heb ik een aysnc await function gemaakt om consistentie te houden met rest van mijn code.

## Bronnen:
- MongoDB. (2022). Query and Projection Operators — MongoDB Manual. Geraadpleegd op 18 maart 2022, van https://docs.mongodb.com/manual/reference/operator/query/
- MDN. (2022, 18 februari). Window.localStorage - Web APIs | MDN. MDN Web Docs. Geraadpleegd op 18 maart 2022, van https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage
- Haritha Computers & Technology. (2019, 13 maart). local storage javascript pass dropdown select option value to next page [Video]. YouTube. https://www.youtube.com/watch?v=0fYuREeRCAo&t=1s
- Coding Journey. (2018, 11 juli). REST Countries API [Video]. YouTube. https://www.youtube.com/watch?v=THZyM2z8s-o&t=3939s
