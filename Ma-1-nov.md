Vandaag zijn we begonnen met het onderzoeken van verschillende API's die we zouden kunnen gebruiken voor ons eindproduct. Ik heb gekozen voor [TheCocktailDB API](https://www.thecocktaildb.com/). Deze API is gratis en heeft een aantal gratis endpoints die je kan gebruiken. Ik heb gekozen voor de endpoint "List all cocktails by first letter".

## Nog even tweaken met de filter functie

Ik kon het niet laten dus ook vandaag ben ik verder gegaan met de functie. Deze keer ben ik helemaal overnieuw begonnen met schrijven. Ik kwam een stuk verder dit keer omdat ik ipv twee aparte functies één functie geschreven heb. Ik ben ver gekomen maar het werkt nog niet naar behoren, daarom heb ik er voor gekozen het voor nu even te laten.

## Nieuwe API inladen

Na de presentatie van de API's ben ik aan de slag gegaan met het zoeken naar een nieuwe API, maar stiekem had ik al iets leuks gevonden ik heb namelijk gekozen voor de [TheCocktailDB API](https://www.thecocktaildb.com/). Deze API heeft verschillende soorten gratis endpoints die je kunt gebruiken. Ik heb gekozen voor de endpoint: "List all cocktails by first letter", hiermee kan ik alle cocktails uit de API ophalen.

### Hoe te beginnen?

Toen ik de code van de API in de browser zag dacht ik... "Okay, en nu...". Voor dat ik ben begonnen met de data te fetchen wilde ik eerst even een overzicht creëren zodat ik een beter beeld krijg van de data voordat ik het ga manipuleren. Ik heb een tooltje gevonden die de JSON opschoont naar een logische structuur zoals we hem kennen, een soort van beautifier. Dit ziet er uit als volgt:

<img src="https://user-images.githubusercontent.com/15923433/139830686-e2433768-2a78-417f-8b31-2b53144b26d3.png" alt="JSON-formatted" />

En zo zag het eruit:

<img src="https://user-images.githubusercontent.com/15923433/139831121-de4bf7e0-7cc0-4a88-8e7f-0c8213dfb3fa.png" alt="JSON-notFormatted" />

Toch een hele verbetering ten opzichte van hoe het was.

### Fetch API

Hieronder fetch ik de data van de API binnen mijn project. Je ziet dat ik de data log en een paar functies oproep. Die functies benoem ik later. Ik haal dus de data op dmv fetch, als de fetch completed is dan zet zet ik de JSON om naar een javascript object:
```
.then((result) => result.json())
```
Vervolgens ga ik met de data aan de slag. Vanaf hier kan ik deze dus beïnvloeden. Dit doe ik dmv logs, functions etc, daar ga ik zo meer over vertellen.

<img src="https://user-images.githubusercontent.com/15923433/139834033-fa2323ec-b7d6-4402-a082-319af90081b1.png" alt="Fetch" />

### Cleaning functions

