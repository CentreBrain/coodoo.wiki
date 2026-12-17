De projectkaart is een kaart van je code. Ze laat zien welke bestanden er zijn, wat erin zit, wat elk onderdeel doet en hoe ze met elkaar samenhangen. De agents gebruiken haar om snel de juiste plek te vinden, zonder elke keer het hele project te lezen. Dat scheelt tijd en tokens.

Open de pagina **Projectkaart** (knop links).

## Tabblad Kaart

- Klik op **Kaart maken** (de eerste keer) of **Opnieuw opbouwen**. Coodoo leest je code; dat duurt van een paar seconden tot een minuut.
- De kaart toont de bestanden als bollen in lagen, met lijnen tussen bestanden die elkaar gebruiken. **De kern van je project** staat in het midden.
- **Zoek** een onderwerp, functie of bestand, bijvoorbeeld *login*.
- Klik op een bestand voor de details: **Wat zit erin** (functies, onderdelen), **Gebruikt** (waar het van afhangt) en **Wordt gebruikt door**.
- Is er bij een doel een keuze gemaakt over dat bestand, dan staat die bij **Waarom is dit zo?**. Klik erop voor de hele beslissing.
- **Uitleg** vertelt in gewone taal hoe je de kaart leest.

De agents krijgen de kaart als gereedschap (een MCP-server) als **Projectkaart gebruiken** aan staat bij **Autopilot-instellingen**. Bovenaan de pagina zie je hoe vaak ze de kaart iets vroegen, en waarvoor.

Coodoo houdt de kaart bij terwijl je werkt: verandert er een bestand, dan leest hij alleen dat bestand opnieuw.

**Als iets niet lukt**

- **Rode melding bij de kaart:** het bijwerken lukte niet. De vorige kaart blijft staan en de agents gebruiken die gewoon. Klik op **Opnieuw opbouwen** om het nog eens te proberen.
- **Een bestand ontbreekt op de kaart:** bestanden groter dan 1 MB leest Coodoo niet, en hij neemt hoogstens 20.000 codebestanden mee. Plaatjes en lettertypen tellen daarbij niet mee.
- **Geen nieuwe lessen meer:** is het bestand met lessen beschadigd, dan laat Coodoo het staan in plaats van het te overschrijven. Er komen dan geen nieuwe lessen bij tot het hersteld is.
- **Zoeken op betekenis staat nog niet aan:** lukte de download van het model niet, dan zoeken de agents op woorden. Coodoo probeert de download bij de volgende update opnieuw.
- **Downloaden of bijwerken blijft hangen:** komt er bij het downloaden van het model 1 minuut lang niets binnen, dan stopt Coodoo de download en probeert hij het opnieuw, tot 3 keer. Lukt het dan nog niet, dan zie je een melding en zoeken de agents op woorden. De download heeft ongeveer 230 MB vrije ruimte nodig. Geeft het indexeren 2 minuten lang geen teken van leven, dan stopt Coodoo het en zie je de rode melding. De vorige kaart blijft staan en de volgende update begint opnieuw.
- Meldingen van de kaart bevatten nooit sleutels of paden van je computer.

## Zoeken op betekenis

De agents vinden code niet alleen op naam, maar ook op wat de code doet. Vraagt een agent naar *"waar wordt de mail met het nieuwe wachtwoord verstuurd"*, dan vindt hij ook een functie die `mailResetLink` heet, al staat het woord *wachtwoord* er niet in.

- Dat doet een klein AI-model dat **op je eigen computer** draait. Je code gaat nergens heen.
- Coodoo downloadt het model één keer, ongeveer 164 MB. Daarna indexeert hij je code op de achtergrond; de kaart en het zoeken op woorden werken intussen al.
- Bovenaan de pagina zie je hoe het ervoor staat, bijvoorbeeld **Zoeken op betekenis: aan**.
- Op een Mac met een Intel-chip kan het model niet draaien. Daar zoeken de agents alleen op woorden.

> **Tip:** het model kent vooral Engels, net als de meeste code. Zoek je zelf op de kaart, gebruik dan bij voorkeur Engelse woorden, zoals *login* of *payment*.

## Tabblad Flows

Een flow is een route door je code, zoals *Inloggen* of *Dienst uploaden*: van waar hij begint (een scherm, een endpoint, een opdracht of een taak op de achtergrond) tot waar hij eindigt (de database, een dienst buiten je code, of weer het scherm). Zo houd je als programmeur het overzicht, ook als de autopilot de code schrijft.

- Klik op **Flows maken**. Een agent leest je code en tekent de belangrijkste flows, hooguit acht. Dat duurt een paar minuten en kost één agent-run.
- Coodoo controleert elk blok tegen je echte code. Een blok in een bestand of functie die niet bestaat, valt weg. Zo staat er niets verzonnens op je scherm.
- De flows staan in je project, in `docs/flows/`, en gaan mee met je commits. Zo staan ze op al je computers.

Je bekijkt een flow op twee manieren:

- **Flowchart**: de blokken van links naar rechts, met lijnen. Een volle lijn betekent *roept aan*, een stippellijn *wordt afgehandeld door*: bijvoorbeeld een verzoek van de app dat de servercode afhandelt. Schuif met de muis; zoom met de knoppen of met ⌘ (Windows: Ctrl) en het scrollwiel.
- **Stappen**: je loopt de flow stap voor stap door, met bij elke stap de code van dat blok. Met **Vorige** en **Volgende** ga je verder.

Klik op een blok voor de uitleg, het bestand en de functie. Een blok met een **oranje stip** hoort bij een beslissing (zie hieronder); daar lees je waarom het zo gebouwd is.

Bij **Stappen** toont Coodoo alleen code uit bestanden in je project. Een bestand buiten je project, ook via een snelkoppeling (link), iets uit de map `.git` en een bestand groter dan 2 MB laat Coodoo niet zien. Geheimen in de code, zoals een API-sleutel, worden gemaskeerd.

### Bijhouden

Een flow onthoudt bij welke versie van je code hij hoort. Veranderen de bestanden waar hij doorheen loopt, dan zie je **veranderd** in de lijst en een melding boven de flow. Klik op **Bijwerken** om alleen die flows opnieuw te laten nakijken.

- Ook een bestand dat hernoemd is of een naam met accenten heeft (`café.ts`), maakt een flow **veranderd**.
- Geeft de agent een flow bij het bijwerken een andere naam, dan krijgt de flow die nieuwe naam in hetzelfde bestand. Er blijft geen oude kopie staan. Andere flows worden bij bijwerken nooit aangeraakt. Staat er nog een dubbele flow van vroeger, dan verdwijnt die bij **Flows maken**.
- Lukt het de ene agent niet, dan probeert de andere het. Lukt het geen van beide, dan noemt de melding de reden van allebei.

Staat **Flows bijhouden** aan bij [Autopilot-instellingen](Autopilot-instellingen-(NL)), dan doet Coodoo dat na elk doel zelf, voor de flows waarvan het doel de code veranderde. De bijgewerkte flows gaan mee in de laatste commit van het doel.

## Tabblad Beslissingen

Bij elk doel schrijft de ontwikkelaar tijdens het plannen de keuzes op die ertoe doen: een keuze voor een bibliotheek, voor waar iets draait, voor het datamodel of voor de veiligheid. Per keuze staat er:

- **Gekozen**: wat hij koos;
- **Waarom**: de reden;
- **Niet gekozen**: de andere mogelijkheden, en waarom niet;
- de **bestanden** waar het over gaat, en het **doel** waar de keuze uit kwam.

Is het doel klaar, dan zet Coodoo elke keuze in een eigen bestand in je project, in `docs/decisions/`, bijvoorbeeld `docs/decisions/0042-upload-via-tauri.md`. Het gaat mee met de laatste commit van het doel. Zo blijft het bewaard, staat het op al je computers en kunnen anderen die aan de code werken het ook lezen.

- **Zoek** op een woord of een bestand.
- Klik op een bestand om het op de kaart te zien, of op het bestandsicoon om de beslissing zelf te openen.
- Je kunt een beslissing ook zelf aanpassen of toevoegen: het is gewoon een Markdown-bestand.

Een doel zonder echte keuzes (bijvoorbeeld een tekst aanpassen) levert geen beslissing op. Projecten die je al had, hebben nog geen beslissingen; die komen bij de volgende doelen.

## Tabblad Lessen

Het team leert van fouten. Keurt de reviewer iets af, of mislukt een stap, dan schrijft Coodoo een **les** op. Volgende keer krijgen de agents die lessen mee, zodat ze dezelfde fout niet opnieuw maken. Ze krijgen hoogstens acht lessen over de bestanden van de taak, elk hoogstens 500 tekens. Een les is voor hen informatie, geen opdracht: tekst in een les kan de regels van Coodoo niet veranderen.

- Je ziet hier alle lessen per project.
- **Zelf een les toevoegen**: vertel het team iets wat het moet onthouden, bijvoorbeeld *"Gebruik altijd Nederlandse teksten in de interface"*. Klik op **Les bewaren**.
- **Les weghalen** verwijdert een les die niet meer klopt.

De kaart en de lessen worden bewaard in Coodoo's eigen map, niet in je repository. De beslissingen staan juist wél in je repository, in `docs/decisions/`.
