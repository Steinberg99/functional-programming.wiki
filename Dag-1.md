## Dag 1 (25-10)

### Fouten en inconsistenties

Vandaag ben ik begonnen met het vinden van de soorten fouten en inconsistenties die voorkomen in de opgeven dataset. Deze soorten die ik heb gevonden staan hieronder:

- Namen van de kolommen zelf.
- Spelling van de tekstuele antwoorden.
- Consistentie in hoofdlettergebruik.
- Consistentie in het gebruik van leestekens.
- Lege antwoorden.
- Foute of onbruikbare antwoorden.
- Antwoorden in verschillende datatypes per vraag.

### Boilerplate

Verder heb ik alvast een beginsel gemaakt door het opzetten van een boilerplate. Ik heb momenteel een `index.js` bestand aangemaakt waarin ik de opgegeven data middels node in de command line log.

### data.json

Ook heb ik handmatig de namen van de kolommen aangepast in mijn `data.json` bestand. Deze data heeft nu de volgende vorm. Dit kan echter beter met een script gedaan worden. Ik laad de data in middels de functie `require()`.

```json
{
  "favourite-pet": "kat",
  "eye-color": "Bruin",
  "favourite-wind-direction": "Oost",
  "excitement-for-tech-track": 7,
  "choose-to-answer-this-question": "Oke",
  "favourite-date": "15/01/1999",
  "favourite-date-in-text": "vijftien januari negentiennegenennegentig",
  "favourite-dairy-product": "Melk",
  "clothing-colors": "Zwart, Grijs",
  "favourite-floor-to-study": 2,
  "future-occupation": "Frontend developer",
  "future-occupation-eight-year-old": "Piloot",
  "is-cheese-a-mammal": "Wat.",
  "future-car-brand": "Mercedes C63 AMG"
}
```

Bekijk [hier](https://github.com/Steinberg99/functional-programming/wiki/Dag-2) wat ik de volgende dag heb gedaan.
