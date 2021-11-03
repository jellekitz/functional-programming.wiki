**Fetch** is een web API die te gebruiken is in JavaScript, het is een goed alternatief voor de oude **XMLHttpRequest** voor het ophalen van externe data. Het is namelijk een stuk minder complex en promise based. Dit houd in dat je beloftes kan meegeven, ik ga hier verder niet op in omdat ik het niet echt gebruik in mijn project. Maar het komt er op neer dat je een stukje code uitvoert als de data is ingeladen, in het voorbeeld hieronder is dat we de data console loggen.

```
fetch("https://www.thecocktaildb.com/api/json/v1/1/search.php?f=a")
  .then(response => response.json())
  .then(data => console.log(data));
```

## Waarom gebruik ik fetch?

Het simpele antwoord is eigenlijk, dit is waar we over verteld kregen... 😆 We kregen in week twee wel meerdere varianten te zien van Joost Faber maar tegen die tijd heb ik mijn **fetch** al aan de praat gekregen en het zag er niet zo complex uit als de **XMLHttpRequest**.