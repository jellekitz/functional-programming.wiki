**Fetch** is een web API die te gebruiken is in JavaScript, het is een goed alternatief voor de oude **XMLHttpRequest** voor het ophalen van externe data. Het is namelijk een stuk minder complex en promise based. Dit houd in dat je beloftes kan meegeven, ik ga hier verder niet op in omdat ik het niet echt gebruik in mijn project. Maar het komt er op neer dat je een stukje code uitvoert als de data is ingeladen, in het voorbeeld hieronder is dat we de data console loggen.

```
fetch("https://www.thecocktaildb.com/api/json/v1/1/search.php?f=a")
  .then(response => response.json())
  .then(data => console.log(data));
```

## Waarom gebruik ik fetch?

Het simpele antwoord is eigenlijk, dit is waar we over verteld kregen... 😆 We kregen in week twee wel meerdere varianten te zien van Joost Faber maar tegen die tijd heb ik mijn **fetch** al aan de praat gekregen en het zag er niet zo complex uit als de **XMLHttpRequest**.

## Bronnen

* [Using Fetch - Web APIs | MDN. (2021, 13 oktober). Developer.Mozilla.](Geraadpleegd op 3 november 2021, van https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
* [How to use Fetch with JavaScript. (2018, 5 maart). [Video]. YouTube.](https://www.youtube.com/watch?v=tVQgfKqbX3M)