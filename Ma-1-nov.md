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

### Display function

In eerste instantie ben ik bezig geweest met het maken van losse functies voor een render function. Hieronder zie je zo'n voorbeeld van een functie die een titel omzet tot een html element met de data in dat element. Dit werkte een tijdje heel goed totdat ik het wilde stylen.

<img src="https://user-images.githubusercontent.com/15923433/140091630-777e9370-ad87-4f85-a5d0-34e0d247cbb4.png" alt="displayFunction1" width="500" />

Ik besloot daarna een functie te schrijven waar alle elementen in samenkomen. Dit wilde ik in eerste instantie niet doen omdat ik bang was dat dit tegen de regel van functional programming gaat.

<img src="https://user-images.githubusercontent.com/15923433/140091498-9cd6f1e6-db15-40bd-aef2-7fe36aaced6a.png" alt="displayFunction2" width="500" />

Toen ik de functie had omgeschreven merkte ik al gauw tijdens het stylen dat dit helemaal niks had opgelost... Er moest nog een container omheen. Het voelde allemaal ook heel omslachtig dus ik ben terug naar de tekentafel gegaan om te kijken wat voor soorten oplossingen er zijn.

<img src="https://user-images.githubusercontent.com/15923433/140091509-e8838ff0-5af3-4b18-b641-f84c6d5a8c7a.png" alt="displayFunction3" width="500" />

Uiteindelijk kwam ik op deze functie. Ik geef de data die ik wil meegeven mee als parameter. Ik pak vervolgens de section.container om daar vervolgens een article in te zetten met als class "cocktail". vervolgens stop ik de gegeven data in variabelen om ze later op te roepen op hun plek in de html elementen die ik vervolgens return.

Ook heb ik in deze functie verwerkt dat als het label "geen" bevat in de string, ik een andere class mee geef aan het label, dit zie je goed terug in het uiteindelijke resultaat.

## Check-out
* **Vandaag** heb ik de opdracht enquete survey omgezet naar de eindopdracht. Verder heb ik een aantal functies erbij geschreven en gerefactored.
* **Morgen** wil ik een begin maken aan het stylen van de eindopdracht.