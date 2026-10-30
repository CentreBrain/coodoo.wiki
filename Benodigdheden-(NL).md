Om je app te bouwen en te draaien zijn vaak programma's nodig, zoals **Node.js** voor een website, **Python** voor een script of **Java** voor een Android-app. Je hoeft niet uit te zoeken welke en hoe je ze installeert: Coodoo doet dat.

## Hoe Coodoo weet wat nodig is

- Uit je project zelf: bijvoorbeeld `.nvmrc` of `package.json` (Node.js), `pyproject.toml` of `requirements.txt` (Python), Gradle of Maven (Java).
- Uit het plan: bij elk doel schrijft de ontwikkelaar op wat het werk nodig heeft, met de versie en de reden.

## Het venster Benodigdheden

Open **Benodigdheden** (rechts). Per programma zie je:

- de **versie** die nodig is, en waarom;
- of het er al is: **Versie 20.11 staat al op je computer**, of **door Coodoo geïnstalleerd**;
- als het ontbreekt: wat Coodoo zou installeren, hoe groot het is en waar het vandaan komt.

Klik op **Installeren** voor één programma, of op **Alles klaarzetten** voor alles wat ontbreekt. Met **Opnieuw kijken** controleert Coodoo het opnieuw.

## Veilig en netjes

- Coodoo installeert alleen van de **officiële bron**: nodejs.org, Eclipse Temurin (adoptium.net) voor Java, en Python via uv.
- Elk bestand wordt gecontroleerd met een controlesom.
- Alles komt in Coodoo's **eigen map**. Er is geen beheerderswachtwoord nodig en er verandert niets aan je systeem.
- De agents en je app gebruiken automatisch de versie die bij je project hoort.

## Zelf installeren tijdens de autopilot

Staat **Zelf installeren tijdens de autopilot** aan (standaard), dan installeert Coodoo wat ontbreekt voordat de eerste taak van een doel begint. Staat het uit, dan meldt hij in het logboek wat er mist.

> **Tip:** Is een programma niet te installeren, dan gaan de agents toch verder. Bouwen of testen lukt dan misschien niet; je ziet dat in het logboek.
