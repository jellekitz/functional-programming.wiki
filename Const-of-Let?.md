Sinds de komst van ES6 is de normale var declaratie min of meer vervangen door twee nieuwe varianten, **const** en **let** genaamd. Ik heb zelf nooit echt goed begrepen wat het verschil tussen beide is en daarom ben ik wat research gaan doen om een beter beeld te krijgen en hoe ik dit het beste in mijn project kan toepassen.

## Var

Var is voor de komst van ES6 altijd de enige variabele geweest die gebruikt werd. Var is function scoped, dit houd in dat je buiten een functie de variabele nog steeds zou kunnen oproepen, waarbij const en let dit niet kunnen omdat deze block scoped zijn en allen bereikbaar zijn binnen de {}.

```
if (true) {
    var result = "this is true!";
}

console.log(result); // this is true!
```

Dit werkt dus, mocht je een let gebruiken dan is de uitkomst dus:

```
if (true) {
    let result = "this is true!";
}

console.log(result); // Uncaught ReferenceError: result is not defined
```

## Let

**Let** lijkt erg op de oudere variant **var**. Het is namelijk mogelijk om de waarde van de variabele later te veranderen, dit is dus niet het geval bij **const**. Hieronder geef ik een voorbeeld:

```
let leeftijdJelle = 23;
leeftijdJelle = 100;

console.log(leeftijdJelle); // uitkomst: 100
```

Als ik een const zou gebruiken in dit geval:

```
const leeftijdJelle = 23;
leeftijdJelle = 100;

console.log(leeftijdJelle); // uitkomst: Uncaught TypeError: Assignment to constant variable."
```

## Const

Wanneer je een waarde toewijst aan een **const** variabele, betekent dit dat je die variabele later geen andere waarde kunt geven. Met andere woorden, als je een **const** variabele probeert te wijzigen dan krijg je een foutmelding terug. Waarom gebruik je dan geen **let**? Dit was voor mij altijd de rede om **let** te gebruiken, maar er zit meer achter een **const**. Een **const** verbruikt minder geheugen dan een **let** omdat het altijd dezelfde waarde blijft hebben en het dus minder ruimte in beslag neemt.

## Bronnen

* [Richards, A. (2020, 3 februari). Const vs Let vs Var in Javascript. Which One Should You Use? Medium. Geraadpleegd op 3 november 2021, van] (https://levelup.gitconnected.com/const-vs-let-vs-var-in-javascript-which-one-should-you-use-c56cf9b9e2a3)
* [Atuonwu, S. C. (2021, 28 april). Var, Let, and Const – What's the Difference? FreeCodeCamp.Org. Geraadpleegd op 3 november 2021, van] (https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/)
* [16.2: const - Topics of JavaScript/ES6. (2017, 28 september). [Video]. YouTube.](https://www.youtube.com/watch?v=2iLVFyYwyRA&t=287s)
* [Differences Between Var, Let, and Const. (2018, 10 november). [Video]. YouTube.](https://www.youtube.com/watch?v=9WIJQDvt4Us)