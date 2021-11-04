## Data lokaal ophalen

### JSON met require

Tijdens de eerste week maakte ik gebruik van een lokaal JSON bestand. Deze data lade ik in mijn code met de `require()` functie. De data uit dit bestand ging ik vervolgens schoonmaken. Ik draaide de code toen met het commando `node index.js`. De uitkomst werd dat in de console gelogd. Toen ik echter aan een simpele visualisatie wilde beginnen kwam ik er achter dat het niet mogelijk was om require te gebruiken in frontend JavaScript code. Bij nader inzien is dit natuurlijk heel logisch. Ik moest mijn code dus op een server gaan draaien.

Ik heb dit uiteindelijk gedaan door een simpele backend aan te maken met Express. Op deze manier kon ik de content ook dynamisch renderen met een templating engine, net als we bij project tech gedaan hadden. Ik kwam er echter later achter dat het misschien makkelijker was geweest om de data middels een fetch in te laden.

Klik [hier](https://github.com/Steinberg99/functional-programming/wiki/Data-ophalen-API) om te lezen hoe ik externe data uit een API heb geladen.
