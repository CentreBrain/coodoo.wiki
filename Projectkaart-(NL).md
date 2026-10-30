De projectkaart is een kaart van je code. Ze laat zien welke bestanden er zijn, wat erin zit, wat elk onderdeel doet en hoe ze met elkaar samenhangen. De agents gebruiken haar om snel de juiste plek te vinden, zonder elke keer het hele project te lezen. Dat scheelt tijd en tokens.

Open de pagina **Projectkaart** (knop links).

## Tabblad Kaart

- Klik op **Kaart maken** (de eerste keer) of **Opnieuw opbouwen**. Coodoo leest je code; dat duurt van een paar seconden tot een minuut.
- De kaart toont de bestanden als bollen in lagen, met lijnen tussen bestanden die elkaar gebruiken. **De kern van je project** staat in het midden.
- **Zoek** een onderwerp, functie of bestand, bijvoorbeeld *login*.
- Klik op een bestand voor de details: **Wat zit erin** (functies, onderdelen), **Gebruikt** (waar het van afhangt) en **Wordt gebruikt door**.
- **Uitleg** vertelt in gewone taal hoe je de kaart leest.

De agents krijgen de kaart als gereedschap (een MCP-server) als **Projectkaart gebruiken** aan staat bij **Autopilot-instellingen**. Bovenaan de pagina zie je hoe vaak ze de kaart iets vroegen, en waarvoor.

Coodoo houdt de kaart bij terwijl je werkt: verandert er een bestand, dan leest hij alleen dat bestand opnieuw.

## Zoeken op betekenis

De agents vinden code niet alleen op naam, maar ook op wat de code doet. Vraagt een agent naar *"waar wordt de mail met het nieuwe wachtwoord verstuurd"*, dan vindt hij ook een functie die `mailResetLink` heet, al staat het woord *wachtwoord* er niet in.

- Dat doet een klein AI-model dat **op je eigen computer** draait. Je code gaat nergens heen.
- Coodoo downloadt het model één keer, ongeveer 160 MB. Daarna indexeert hij je code op de achtergrond; de kaart en het zoeken op woorden werken intussen al.
- Bovenaan de pagina zie je hoe het ervoor staat, bijvoorbeeld **Zoeken op betekenis: aan**.
- Op een Mac met een Intel-chip kan het model niet draaien. Daar zoeken de agents alleen op woorden.

> **Tip:** het model kent vooral Engels, net als de meeste code. Zoek je zelf op de kaart, gebruik dan bij voorkeur Engelse woorden, zoals *login* of *payment*.

## Tabblad Lessen

Het team leert van fouten. Keurt de reviewer iets af, of mislukt een stap, dan schrijft Coodoo een **les** op. Volgende keer krijgen de agents die lessen mee, zodat ze dezelfde fout niet opnieuw maken.

- Je ziet hier alle lessen per project.
- **Zelf een les toevoegen**: vertel het team iets wat het moet onthouden, bijvoorbeeld *"Gebruik altijd Nederlandse teksten in de interface"*. Klik op **Les bewaren**.
- **Les weghalen** verwijdert een les die niet meer klopt.

De kaart en de lessen worden bewaard in Coodoo's eigen map, niet in je repository.
