Vandaag zijn we begonnen met het onderzoeken van verschillende API's die we zouden kunnen gebruiken voor ons eindproduct. Ik heb gekozen voor [TheCocktailDB](https://www.thecocktaildb.com/) API. Deze API is gratis en heeft een aantal gratis endpoints die je kan gebruiken. Ik heb gekozen voor de endpoint "List all cocktails by first letter".

## Nog even tweaken met de filter functie

Ik kon het niet laten dus ook vandaag ben ik verder gegaan met de functie. Deze keer ben ik helemaal overnieuw begonnen met schrijven. Ik kwam een stuk verder dit keer omdat ik ipv twee aparte functies één functie geschreven heb. Ik ben ver gekomen maar het werkt nog niet naar behoren, daarom heb ik er voor gekozen het voor nu even te laten.

## Nieuwe API inladen

Na de presentatie van de API's ben ik aan de slag gegaan met het zoeken naar een nieuwe API, maar stiekem had ik al iets leuks gevonden ik heb namelijk gekozen voor de [TheCocktailDB](https://www.thecocktaildb.com/) API. Deze API heeft verschillende soorten gratis endpoints die je kunt gebruiken. Ik heb gekozen voor de endpoint: "List all cocktails by first letter", hiermee kan ik alle cocktails uit de API ophalen.

### Hoe te beginnen?

Toen ik de code van de API in de browser zag dacht ik... "Okay, en nu...". Voordat ik ben begonnen met de data te fetchen wilde ik eerst even een overzicht creëren zodat ik een beter beeld krijg van de data voordat ik het ga manipuleren. Ik heb een tooltje gevonden die de JSON opschoont naar een logische structuur zoals we hem kennen, een soort van beautifier. Dit ziet er als volgt uit:

<img src="https://user-images.githubusercontent.com/15923433/139830686-e2433768-2a78-417f-8b31-2b53144b26d3.png" alt="JSON-formatted" width="700" />

En zo zag het eruit:

<img src="https://user-images.githubusercontent.com/15923433/139831121-de4bf7e0-7cc0-4a88-8e7f-0c8213dfb3fa.png" alt="JSON-notFormatted" width="700" />

Toch een hele verbetering ten opzichte van hoe het was.

### Fetch API

Hieronder fetch ik de data van de API binnen mijn project. Je ziet dat ik de data log en een paar functies oproep. Die functies benoem ik later. Ik haal dus de data op dmv fetch, als de fetch completed is dan zet ik de JSON om naar een javascript object:
```
.then((result) => result.json())
```
Vervolgens ga ik met de data aan de slag. Vanaf hier kan ik deze dus beïnvloeden. Dit doe ik dmv logs, functions etc.

<img src="https://user-images.githubusercontent.com/15923433/139834033-fa2323ec-b7d6-4402-a082-319af90081b1.png" alt="Fetch" width="500" />

### Cleaning functions

Nadat ik de data binnen heb gehaald, ben ik bezig geweest met het schrijven van functies volgens het principe ["functional programming"](https://github.com/jellekitz/functional-programming/wiki/Functional-programming). Bij de opdracht van vorige week heb ik dus al een aantal functies geschreven en kon ik dus hergebruiken. Ik zal niet alle functies doorlichten maar het is misschien wel leuk om er één of twee uit te lichten.

**makeLowerCase**

In deze functie geef ik de data die ik uit de API fetch mee als parameter. Vervolgens return ik gelijk die data met als method toLowerCase() die alle letters omzet naar lower case.

<img src="https://user-images.githubusercontent.com/15923433/139872908-13e85a3f-bd3b-40d7-9f64-be12cd84ca3b.png" alt="makeLowerCase" width="500" />

**capitalize**

In deze functie pak ik de eerste letter van de zin en maak ik hier een makeUpperCase van om deze vervolgens aan het begin van  het resterende deel van de string te plakken. Eigenlijk was deze functie niet nodig omdat de data van de dataset al behoorlijk clean is en al voorzien is van hoofdletters. Maar mocht je een andere dataset inladen dan werkt deze wel. Ik heb nu heel omslachtig eerst alles omgezet naar lower case om het vervolgens weer een hoofdletter te geven ;), maar een goede oefening was het zeker!

<img src="https://user-images.githubusercontent.com/15923433/139875200-d6f4e515-f84e-4b5d-975e-319cf9a127db.png" alt="capitalize" width="500" />


