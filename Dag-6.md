## Dag 6 (1-11)

### Fetch

Vandaag hadden we de opdracht gekregen om data uit een externe API te halen. Hiervoor heb ik vandaag de Star Wars API gekozen. Door middel van deze API is het mogelijk om JSON data over onder andere de characters uit de Star Wars films op te halen. Met behulp van deze JSON data maak ik per character een JavaScript object aan. De code die ik hiervoor heb geschreven staat hieronder.

Voor het ophalen van deze data wilde ik alleen gebruik maken van de Fetch API en niet van de `async` en `await` keywords. Ook wilde ik het principe chaining uitproberen. Dit heb ik toegepast in de eerste functie `fetchCharacterData()`. Met behulp van de data die ik krijg uit deze fetch maak ik met de `characterData()` functie een JavaScript object aan. Dit object gebruik ik vervolgens weer in het volgende deel van de chain uit de originele `fetch`. Voor de informatie over de `homeworld` van het character moet er namelijk nog een fetch uitgevoerd worden. Nadat de `fetchHomeworldData()` functie is uitgevoerd wordt het complete object aangemaakt. Deze ziet er nu als volgt uit.

```javascript
{
    name: 'Luke Skywalker',
    gender: 'male',
    height: '172',
    mass: '77',
    homeworld: {
        name: 'Tatooine',
        climate: 'arid',
        terrain: 'desert'
    }
}
```

In de `getCharacters()` functie worden middels een `for` loop de eerste tien characters uit de database gehaald. De `fetchCharacterData()` functie geeft natuurlijk nog een promise terug. Deze worden vervolgens in de `promises` array opgeslagen. Met behulp van de `Promise.all()` functie resolve ik deze array van promises in een array met de objecten, namelijk de `characters` array. Deze array wordt vervolgens in de console uitgeprint. Hieronder staat de code die ik vandaag heb geschreven.

```javascript
import fetch from "node-fetch";

// Fetch the Star Wars character data.
function fetchCharacterData(id) {
  const url = `https://swapi.dev/api/people/${id}`; // Create the url.
  return fetch(url)
    .then((response) => response.json())
    .then((data) => characterData(data)) // Create an object with the character data.
    .then((characterData) => fetchHomeworldData(characterData)) // Fetch the data of the homeworld of the character.
    .then((completeData) => completeData) // Combine the character and homeworld data into one object.
    .catch((error) => console.log(error));
}

// Create an object with the character data.
function characterData(data) {
  return {
    name: data.name,
    gender: data.gender,
    height: data.height,
    mass: data.mass,
    homeworld: data.homeworld,
  };
}

// Fetch the data of the homeworld of the character.
function fetchHomeworldData(characterData) {
  return fetch(characterData.homeworld)
    .then((response) => response.json())
    .then((data) => completeData(data, characterData))
    .then((data) => data);
}

// Combine the character and homeworld data into one object.
function completeData(homeworldData, characterData) {
  characterData.homeworld = {
    name: homeworldData.name,
    climate: homeworldData.climate,
    terrain: homeworldData.terrain,
  };
  return characterData;
}

async function getCharacters() {
  let promises = [];
  let characters = [];

  // Push the promises into one array.
  for (let i = 1; i < 11; i++) {
    promises.push(fetchCharacterData(i));
  }

  // Resolve the array of promises at once resulting in an array of character objects.
  await Promise.all(promises).then((results) => {
    characters = results;
  });

  console.log(characters);
}

getCharacters();
```

Bekijk [hier](https://github.com/Steinberg99/functional-programming/wiki/Dag-7) wat ik de volgende dag heb gedaan.
