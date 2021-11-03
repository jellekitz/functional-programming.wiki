Sinds de komst van ES6 is de normale var declaratie min of meer vervangen door twee nieuwe varianten, **const** en **let** genaamd. Ik heb zelf nooit echt goed begrepen wat het verschil tussen beide is en daarom ben ik wat research gaan doen om een beter beeld te krijgen en hoe ik dit het beste in mijn project kan toepassen.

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