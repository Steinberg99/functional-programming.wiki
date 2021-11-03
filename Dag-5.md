## Dag 5 (29-10)

### Refactoring

Vandaag ben ik bezig geweest met het herschrijven van al mijn code. Ik heb meerdere dingen aan mijn project aangepast:

- Project structuur. De structuur van mijn project is erg veranderd. Ik heb nieuwe mapjes aangemaakt en de functies uit het index.js bestand gehaald. Deze functies staan nu in de module `functions.js`.
- Functies en variabelen hernoemen. Tijdens deze dag heb ik aandacht besteed aan het leesbaarder maken van mijn code. Dit heb ik onder andere gedaan door het hernoemen van variabelen en functies. Deze hebben nu allemaal duidelijkere en beter beschrijvende namen.
- Betere comments. Ik heb meer en betere comments in mijn code geplaatst om deze duidelijker te maken.
- Ik heb de `home.pug` en `styles.css` bestanden deels herschreven om deze efficiënter en leesbaarder te maken.
- Voor het veranderen van gesorteerde objecten uit mijn `sortObject()` functie naar arrays heb ik een nieuwe functie geschreven. Deze functie heet `sortedObjectToArray()` en staat hieronder. Door middel van deze functie kan ik de gekozen kleuren per vakje weergeven in mijn visualisatie. De functie staat hieronder.

```javascript
function sortedObjectToArray(object) {
  let array = [];
  Object.keys(object).forEach((key) => {
    for (let i = 0; i < object[key]; i++) {
      array.push(key);
    }
  });
  return array;
}
```

- Herschrijven gradient functie. Om mijn `gradient()` functie leesbaarder te maken heb ik hem grotendeels herschreven. De nieuwe functie staat hieronder.

```javascript
function gradient(colorArray) {
  let interval = 100 / (colorArray.length - 1);
  let string = "linear-gradient(to right,";
  // If the array contains more then one color, create the gradient.
  if (colorArray[1]) {
    for (let i = 0; i < colorArray.length; i++) {
      // To create the desired effect the hex color has to be repeated.
      string += ` ${colorArray[i]} ${interval * i}%,`;
      string += ` ${colorArray[i]} ${interval * (i + 1)}%,`;
    }
    string = string.slice(0, -1) + ")";
    return string;
  }
  // If the array of colors only contains one color return this color.
  return colorArray[0];
}
```

### Oude code

Hieronder staat de eerste versie van mijn code. In deze versie stond al mijn javascript code in het index.js bestand. Kijk voor de nieuwe versie van dit bestand en de nieuwe structuur van mijn website naar de code in deze repository.

```javascript
const express = require("express");
const app = express();
const port = 4200;

app.set("view engine", "pug");
app.use(express.urlencoded({ extended: true }));

const data = require("./data.json");
const hexColors = require("./hexColors.json");

let clothingColors = [];
let mergedClothingColors = [];
let clothingHexColors = [];
let colorDistribution;
let colorPercentages;
let sortedColorDistribution;
let sortedColorPercentages;
let sortedClothingHexColors = [];
let colorGradients = [];

// Render the homepage.
app.get("/", (req, res) => {
  res.render("home", {
    colorGradients: colorGradients,
    sortedClothingHexColors: sortedClothingHexColors,
    sortedColorPercentages: sortedColorPercentages,
    getHexColor: getHexColor,
  });
});

// Main function.
function main() {
  // Retrieve the clothing colors from the data.json file.
  for (let i = 0; i < data.length; i++) {
    clothingColors.push(
      commaSeperatedStringToArray(data[i]["clothing-colors"])
    );
  }
  // Merge the cloting colors array.
  mergedClothingColors = [].concat.apply([], clothingColors);

  // Retrieve the hex colors codes.
  clothingHexColors = clothingColors.map(getHexColors);

  // Retrieve the distribution of colors.
  colorDistribution = distribution(mergedClothingColors);

  // Retrieve the color percentages based on the distribution of colors.
  colorPercentages = percentage(colorDistribution);

  // Sort the color distribution object.
  sortedColorDistribution = sortObject(colorDistribution);

  console.log(sortedColorDistribution);

  // Sort the color percentages object.
  sortedColorPercentages = sortObject(colorPercentages);

  Object.keys(sortedColorDistribution).forEach((key) => {
    for (let i = 0; i < sortedColorDistribution[key]; i++) {
      sortedClothingHexColors.push(getHexColor(key));
    }
  });

  // Retrieve the css gradient strings.
  for (let i = 0; i < clothingHexColors.length; i++) {
    colorGradients.push(gradient(clothingHexColors[i]));
  }
}

function commaSeperatedStringToArray(string) {
  // Replace whitespace using Regex.
  string = string.replace(/\s+/g, "");
  return string.split(",");
}

// Retrieves the hex colors.
function getHexColors(colors) {
  return colors.map((color) => hexColors[color]);
}

function getHexColor(color) {
  return hexColors[color];
}

// Retrieves the distribution of strings and numbers in an array.
function distribution(data) {
  let object = {};
  for (let i = 0; i < data.length; i++) {
    if (!object.hasOwnProperty(data[i])) {
      Object.assign(object, { [data[i]]: 0 });
    }
    object[[data[i]]]++;
  }
  return object;
}

// Retrieves the distribution of strings and numbers in an array in percentages.
function percentage(object) {
  let totalAnswers = 0;
  // Retrieve the total answers.
  Object.keys(object).forEach((key) => {
    totalAnswers += object[key];
  });
  Object.keys(object).forEach((key) => {
    object[key] = Math.round((object[key] / totalAnswers) * 100);
  });
  return object;
}

// Retrieves the CSS gradient based on the provided hex color codes.
function gradient(colors) {
  if (colors[1]) {
    let gradient = "linear-gradient(to right,";
    for (let i = 0; i < colors.length - 1; i++) {
      // To create the desired effect the color needs to be repeated twice.
      gradient += ` ${colors[i]} ${(100 / (colors.length - 1)) * i}%,`;
      gradient += ` ${colors[i]} ${(100 / (colors.length - 1)) * (i + 1)}%,`;
    }
    gradient += ` ${colors[colors.length - 1]} ${
      (100 / (colors.length - 1)) * (colors.length - 2)
    }%,`;
    gradient += ` ${colors[colors.length - 1]} ${
      (100 / (colors.length - 1)) * (colors.length - 1)
    }%)`;
    return gradient;
  }
  // If the array of colors only contains one color this color gets returned.
  return colors[0];
}

// Sort object based on numeric values.
function sortObject(object) {
  var array = [];
  for (let key in object) {
    array.push([key, object[key]]);
  }
  array.sort(function (a, b) {
    return b[1] - a[1];
  });
  let sortedObject = {};
  array.forEach((item) => {
    sortedObject[item[0]] = item[1];
  });
  return sortedObject;
}

main();

// Start server on local port.
app.listen(port, () => {
  console.log(`Listening at https://localhost:${port}`);
});
```

### Schrijven README.md

Vandaag heb ook de README.md geschreven voor deze repository. Hier heb ik een aantal dingen in opgenomen, namelijk:

- Een korte introductie van de opdracht en mijn uitwerking.
- Een installatie gids.
- De technologieën die ik heb gebruik.
- De licence die ik heb gebruik.

Bekijk [hier](https://github.com/Steinberg99/functional-programming/wiki/Dag-6) wat ik de volgende dag heb gedaan.
