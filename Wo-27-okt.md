Vandaag ben ik begonnen met het omzetten van simpele logs naar functies zodat je deze kunt hergebruiken. Hieronder zie je een voorbeeld van hoe ik hoofdletters direct in me console logde:

<img src="https://user-images.githubusercontent.com/15923433/139033723-ec8db12e-b2f9-4a12-abb7-d9dcf98ae2b8.png" alt="before" width="500"/>

Hieronder zie je een aantal aparte functies die ieder een stukje data opschonen. De eerste functie maakt van alle hoofdletters een kleine letter. De tweede functie verwijderd alles na een spatie, dit heb ik gedaan omdat sommige values vanuit de dataset twee dieren bevatten.

<img src="https://user-images.githubusercontent.com/15923433/139036718-43e4111e-ee23-4061-bfd1-afac6e3557dc.png" alt="functions" width="500"/>

Daarna ga ik voor elk object in de dataset op zoek naar de key "Wat is je favoriete soort huisdier?", deze stop ik vervolgens in een variabele genaamd favPet. vervolgens roep ik de functie makeLowerCase aan en geef ik als parameter de favPet mee, deze stop ik dan weer in een variable om hetzelfde te doen bij de functie takeFirstWord. Nu word het antwoord van "Wat is je favoriete soort huisdier?" low capitalize en alle woorden na de spatie worden verwijderd.

<img src="https://user-images.githubusercontent.com/15923433/139136036-817c9dd0-82b1-469f-85e9-02586abca5f3.png" alt="foreach function" width="500"/>

De splitString variabel geef ik mee als parameter voor een functie die de data omzet naar allemaal paragraphs zodat deze op het document te zien zijn.

<img src="https://user-images.githubusercontent.com/15923433/139137847-fc36c265-c6ce-44c3-a56f-5e31976a02ba.png" alt="display function" width="500"/>

## Check-out

* **Vandaag** heb ik functies geschreven voor het opschonen van de data.
* **Morgen** ga ik verder met het maken van opschoon functies en ik wil een begin maken met een filter functie.