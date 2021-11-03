## Dag 2 (28-10)

### Sort objects

Vandaag ben ik verder gegaan met het visualiseren van de data uit de enquête. Ik wilde graag de distributie van de kleuren van de kleren weergeven. Ik heb dit gedaan middels vakjes. Elk vakje staat in mijn visualisatie voor één gekozen kleur. Ik wilde deze vakjes ordenen in de volgorde van meest naar minst gekozen kleur. Hiervoor moest ik mijn `color Distribution` object sorteren.

```javascript
{
Zwart: 24,
Grijs: 17,
Blauw: 13,
Wit: 19,
Rood: 3,
Groen: 6,
Bruin: 5,
Oranje: 2,
Paars: 2,
Geel: 2
}
```

Dit heb ik gedaan door de functie `orderObject()` te schrijven. Deze functie plaatst de keys en hun respectievelijke value eerst samen in een array. Deze arrays worden vervolgens in de `array` variabele geplaatst. Deze array wordt vervolgens gesorteerd gebaseerd op de tweede waarde in de arrays, namelijk `a[1]` en `b[1]`. Door `b[1] - a[1]` te gebruiken in plaats van `a[1] - b[1]`worden de cijfers van boven naar beneden gesorteerd. Deze waardes zijn de integer waardes uit het object. Nadat de array is gesorteerd wordt de data weer in een object geplaatst, namelijk het `sortedObject` object. Dit object wordt vervolgens geretourneerd.

```javascript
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
```

Het object is na het uitvoeren van deze functie gesorteerd en ziet er als volgt uit.

```javascript
{
  Zwart: 26,
  Wit: 20,
  Grijs: 18,
  Blauw: 14,
  Groen: 6,
  Bruin: 5,
  Rood: 3,
  Oranje: 2,
  Paars: 2,
  Geel: 2
}
```

### Visualisatie

Ook ben ik vandaag verder gegaan met het visualiseren van de data. Naast de distributie van de kleuren heb ik de verhouding van de kleuren weergegeven. Dit doe ik met procenten die worden berekend in de `percentage()` functie.

Bekijk [hier](https://github.com/Steinberg99/functional-programming/wiki/Dag-5) wat ik de volgende dag heb gedaan.
