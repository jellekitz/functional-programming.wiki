Functional programming is een manier van structureel code schrijven waarbij het draait om de functies, "Functions are kings". Het idee achter functional programming is dat je als het ware je functies kunt gaan hergebruiken, je maakt je code dus dynamisch. Je functies schrijf je zo dat ze maar één output bevatten, dus de functie geeft maar één ding terug. Dat kan een string, number of object zijn, maar altijd maar één iets. Dus niet bijvoorbeeld 4 verschillende soorten numbers.

## Voorbeeld van FP

Een goed voorbeeld wat ik uit één van de onderstaande bronnen vond beschrijf ik hieronder:

```
// Geen FP

let score = 300

function addBonus() {
  score = score + 10;
  return score;
}

// FP

function addBonus(score) {
  return score + 10;
}
```

Je ziet dat je bij functional programming de data en de functie apart van elkaar houd, het bovenste voorbeeld laat zien dat je een variable nodig heb buiten de local scope van de functie. Bij functional programming (het onderste voorbeeld) blijf je binnen de local scope van de functie. Je haalt je data dus op via een parameter en doet daar iets mee binnen de functie en dat return je vervolgens weer als output.

## State change

Ook een onderdeel van functional programming is het hernoemen van bepaalde variabelen. In FP is het dus niet de bedoeling dat je de variabelen onder dezelfde naam blijft veranderen maar voor elke verandering een andere variabele naam te maken.

```
// Geen FP

jelleZegt = "hoi"
jelleZegt = "hoi, hoe gaat het?"
jelleZegt = "hoi, hoe gaat het met je?"

// FP

jelleZegtNu = "hoi"
jelleZegtStraks = "hoi, hoe gaat het?"
jelleZegtMorgen = "hoi, hoe gaat het met je?"
```

## Function als parameter of als variabele

In functional programming is het mogelijk om je functies op te slaan in variabele, dat zou er als volgt uit zien:

```
const myFunction = function(){...}
```

Ook is het mogelijk om je functies mee te geven als parameter:

```
myFunction(function(){...}){
  return function(){...}
}
```

Nogmaals, functions are kings, je zou er eigenlijk alles mee kunnen doen als je bovenstaande voorbeelden bekijkt.

## Bronnen

- [What is Functional Programming? (2020, 23 maart). [Video]. YouTube.](https://www.youtube.com/watch?v=KHojnWHemO0)
- [What is functional programming | Easy way. (2020, 22 januari). [Video]. YouTube.](https://www.youtube.com/watch?v=dAPL7MQGjyM)