## Dag 3 (27-10-2021)

### Gradient

Vandaag heb ik een begin gemaakt met het visualiseren van de data uit de enquête. Ik wilde graag de kleuren van de kleren van mijn klasgenoten uitbeelden. Hiervoor wilde ik een gradient gebruiken. De gradient moest per klasgenoot dynamisch worden aangemaakt gebaseerd op zijn geselecteerde kleuren. Hiervoor heb ik de `gradient()` functie geschreven. Deze functie geeft een string terug die in CSS als `background` gebruikt kon worden.

```javascript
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
```

### Main

Om de data uit de enquête voor mijn visualisatie te verwerken heb ik een `main()` functie geschreven. Deze `main()` functie implementeert al mijn andere functies om de benodigde variabelen te creëren.

```javascript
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
  // Retrieve the css gradient strings.
  for (let i = 0; i < clothingHexColors.length; i++) {
    colorGradients.push(gradient(clothingHexColors[i]));
  }
}
```

### Express and Pug

Om de visualisatie dynamisch aan te maken heb ik gebruik gemaakt van Express in combinatie met de templating engine Pug. Met behulp van Pug kan ik de data uit de enquête dynamisch weergeven. Met de volgende code loop ik over de `colorGradients` die in backend worden aangemaakt. Per `gradient` wordt er een list element aangemaakt die de gradient als `background` mee krijgt.

```
ul(id="clothingColors")
    each gradient in colorGradients
        li(style=`background: ${gradient}`)
```

### CSS

Om mijn visualisatie er een beetje mooi uit te laten zien ben ik begonnen met het schrijven van CSS. Voor het gemak heb ik hier niet te veel aandacht aan besteed. De CSS kan dus niet volledig “correct” zijn.

Bekijk [hier](https://github.com/Steinberg99/functional-programming/wiki/Dag-4) wat ik de volgende dag heb gedaan.
