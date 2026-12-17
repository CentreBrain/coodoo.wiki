Om je app te bouwen en te draaien zijn vaak programma's nodig, zoals **Node.js** voor een website, **Python** voor een script, **Java** voor een Android-app of **PHP** voor een Laravel-app. Je hoeft niet uit te zoeken welke en hoe je ze installeert: Coodoo doet dat.

## Hoe Coodoo weet wat nodig is

- Uit je project zelf: bijvoorbeeld `.nvmrc` of `package.json` (Node.js), `pyproject.toml` of `requirements.txt` (Python), Gradle of Maven (Java), `composer.json` of `artisan` (PHP).
- Uit het plan: bij elk doel schrijft de ontwikkelaar op wat het werk nodig heeft, met de versie en de reden.
- Van jou: begin je een nieuw project zonder bestanden, bijvoorbeeld een Laravel-app, klik dan onderaan Benodigdheden op **+ PHP** (of een ander programma). Met **Weghalen** haal je het weer weg.

## Programma's: voor heel Coodoo

Onder **Instellingen → Programma's** (of **Beheren** bij Programma's op het dashboard) zie je Node.js, Python, Java en PHP voor heel Coodoo, ook zonder open project:

- welke versies er op je computer staan, en of Coodoo ze heeft geïnstalleerd;
- **Installeren**: kies een versie, bijvoorbeeld PHP 8.4 of Node 22. Je kunt meerdere versies naast elkaar hebben;
- **Standaard maken**: de versie die Coodoo gebruikt als een project niets bijzonders vraagt;
- **Weghalen**: een versie die Coodoo heeft geïnstalleerd. Wat al op je computer stond, laat Coodoo met rust.

Git en de agents Claude Code en Codex staan niet in deze lijst. Hoe Coodoo die installeert en wat je doet als dat niet lukt, lees je in [Wat je nodig hebt](Wat-je-nodig-hebt-(NL)).

### Services: MySQL, PostgreSQL, Laravel Herd en Docker

Onder **Services** in Programma's staan de databases die Coodoo zelf kan draaien, zonder Docker en zonder beheerderswachtwoord:

- **MySQL** (8.4, de versie met lange ondersteuning, van mysql.com) en **PostgreSQL** (van Maven Central). Installeer een versie zoals een taal.
- De server luistert alleen op je eigen computer (`127.0.0.1`), met gebruiker `root` (MySQL) of `postgres` (PostgreSQL) en geen wachtwoord. De poort is 3306 of 5432, of de eerstvolgende vrije als die al bezet is.
- Kies de database in het venster **App** onder **Services**. Bij **App starten** start Coodoo de server en maakt een database met de naam van je projectmap. Je app-instellingen krijgen `DB_HOST`, `DB_PORT`, `DB_DATABASE` en `DB_USERNAME` voorgesteld.
- Op de pagina van de service zie je of hij draait, met **Starten** en **Stoppen**. Bij het afsluiten van Coodoo stopt hij.
- De gegevens staan per versielijn in Coodoo's map. Ze blijven bewaard als je een versie weghaalt of bijwerkt.
- **Laravel Herd** en **Docker Desktop** hebben een eigen installatieprogramma dat om je wachtwoord vraagt. Coodoo installeert ze dus niet zelf, maar ziet of ze er zijn en brengt je naar de officiële site.
- Zodra Coodoo Herd vindt, staat op de pagina van **Laravel Herd** het blok **Services per project**. Daar pas je de poort aan van een service die niet van Coodoo is (Herd Pro, DBngin, Docker) of voeg je een eigen service toe.

### Games en 3D: Blender en Unity

Onder **Games en 3D** staan **Blender** en **Unity**. Die installeer je zelf; Coodoo vindt ze daarna vanzelf en laat de agents ermee werken, altijd zonder venster.

- **Blender** (van blender.org): de agents draaien er Python-scripts mee, maken en bewerken modellen, exporteren ze voor een game (bijvoorbeeld als `.glb`) en renderen een plaatje om hun werk zelf te bekijken.
- **Unity** installeer je met **Unity Hub**, met je eigen Unity-account. De agents schrijven de C#-code, laten Unity die controleren en draaien de tests. Coodoo gebruikt per project precies de Unity-versie waarmee het gemaakt is. Staat die versie niet op je computer, dan draait Coodoo Unity niet op dat project, want een andere versie zet het hele project om; installeer dan die versie via Unity Hub.
- Meldt Unity een licentiefout, log dan één keer in bij Unity Hub.
- De bestanden die Unity zelf maakt (`Library/`, `Temp/`, `Logs/` …) en de reservekopieën van Blender (`.blend1`) gaan nooit mee in git: Coodoo zet ze in `.gitignore`.
- Blender draait niet in de zandbak van de agents, want daar kan hij niet bij de grafische kaart. Coodoo draait Blender voor de agents in een eigen zandbak: Blender mag de grafische kaart gebruiken, maar schrijft alleen in het project en heeft geen internet. Dat geldt ook voor de scripts die de agents voor Blender schrijven.
- Voor Unity gaat de zandbak van de agents alleen open voor de mappen waarin Unity zijn eigen instellingen bewaart, en voor de licentie- en pakketservers van Unity. Verder niets.
- Op de pagina **Preview** (in de zijbalk links) zie je de 3D-modellen in je project (`.glb` en `.gltf`). Je draait ze met de muis rond, zoomt met scrollen en schuift door rechts te slepen. Daaronder staan de renders die de agents maakten om hun werk te controleren, de nieuwste eerst. Een nieuwe export of render verschijnt vanzelf.
- Opent een model of render niet, dan zegt de Preview waarom. Hij toont alleen modellen en afbeeldingen die echt in je project staan. Een snelkoppeling (link) met een naam als `render.png` die naar een ander soort bestand wijst, zoals `.env`, of naar een plek buiten je project, laat hij niet zien. Zo komen je geheimen nooit op het scherm.
- Grote bestanden, zoals textures, geluid en modellen van meer dan een paar MB, horen niet zomaar in git. Daarvoor is Git LFS nodig, en dat regelt Coodoo nog niet.

### Updates en patches

Coodoo kijkt elke dag of er een nieuwere **patch** is van de versies die het heeft geïnstalleerd. Een patch is een veiligheids- of foutoplossing binnen dezelfde versie, zoals Node 22.23.4 naar 22.23.5 of PHP 8.4.23 naar 8.4.24.

- Op de tegel staat dan **Update**, en bij de versie de knop **Bijwerken naar …**. De nieuwe patch komt in de plaats van de oude; was de oude de standaard, dan wordt de nieuwe dat.
- Met **Patches vanzelf installeren** (standaard aan) doet Coodoo dat zelf, op de achtergrond. Niet terwijl de autopilot of je app draait. De oude patch gaat weg bij de volgende start van Coodoo, en je krijgt een melding wat er is bijgewerkt.
- Met **Nu controleren** kijkt Coodoo meteen.
- Een nieuwe hoofdversie, zoals Node 24 naast 22, kies je altijd zelf.
- Bij PHP werkt Coodoo Composer mee bij. Op een Mac en Linux komen nieuwe PHP-patches met elke nieuwe versie van Coodoo; op Windows ziet Coodoo ze meteen.

Alles blijft binnen Coodoo, een beetje zoals bij Docker. De programma's staan in Coodoo's eigen map en alleen Coodoo gebruikt ze: de agents, de terminal in Coodoo, App starten en de opdrachtknoppen krijgen de juiste versie vooraan in hun PATH. Je eigen Terminal en de rest van je computer merken er niets van.

## Het venster Benodigdheden

Open **Benodigdheden** (rechts). Per programma zie je:

- de **versie** die nodig is, en waarom;
- of het er al is: **Versie 20.11 staat al op je computer**, of **door Coodoo geïnstalleerd**;
- als het ontbreekt: wat Coodoo zou installeren, hoe groot het is en waar het vandaan komt.

Klik op **Installeren** voor één programma, of op **Alles klaarzetten** voor alles wat ontbreekt. Met **Opnieuw kijken** controleert Coodoo het opnieuw.

## Veilig en netjes

- Coodoo installeert alleen van een **vaste, bekende bron**: nodejs.org, Eclipse Temurin (adoptium.net) voor Java, Python via uv, PHP van static-php-cli (static-php.dev) op een Mac en Linux, en de officiële builds van windows.php.net op Windows, en Composer van getcomposer.org.
- Elk bestand wordt gecontroleerd met een controlesom. Voor PHP staan die controlesommen in Coodoo zelf; een nieuwere PHP komt dus met een nieuwere Coodoo.
- Alles komt in Coodoo's **eigen map**. Er is geen beheerderswachtwoord nodig en er verandert niets aan je systeem.
- De agents en je app gebruiken automatisch de versie die bij je project hoort.

### Als het installeren van uv mislukt

Coodoo installeert uv voor Python en voor sommige MCP-servers (de knop **uv installeren**). Lukt dat niet, dan zie je in één zin wat er misging. Er blijft dan niets half achter en er is niets aan je computer veranderd.

- **Geen verbinding** of **duurde te lang**: controleer je internet, zet je VPN even uit en probeer het opnieuw.
- **De server gaf een fout (HTTP …)**: de downloadsite heeft een storing. Probeer het later opnieuw.
- **Controlegetal wijkt af**: de download is niet goed binnengekomen. Probeer het opnieuw; blijft het zo, gebruik dan een ander netwerk.
- **Installeren mislukt**: de details staan in het logboek. Probeer het opnieuw, of vraag Coodoo in de chat om hulp.

## PHP en Laravel

Voor een PHP-project heb je **geen Laravel Herd** nodig. Coodoo zet PHP en Composer klaar:

- Staat er al een passende PHP op je computer (van Herd, Homebrew of een andere), dan gebruikt Coodoo die.
- Anders installeert Coodoo zelf PHP 8.3, 8.4 of 8.5, afhankelijk van wat `composer.json` vraagt, met Composer erbij. Dat werkt op een Mac, op Linux en op Windows. Op Windows heeft PHP de Microsoft Visual C++ Runtime nodig; die staat op de meeste pc's al, en anders zegt Coodoo waar je hem haalt.
- **App starten** start een Laravel-app met `composer run dev` (of `php artisan serve`). Je app staat dan op `http://127.0.0.1:8000`. Ontbreken de onderdelen of de `.env`, dan regelt Coodoo dat eerst.

### Extensies

PHP heeft losse onderdelen, **extensies**, zoals `intl` of `gd`. Coodoo leest uit `composer.json` en `composer.lock` welke je project nodig heeft, en kiest een PHP die ze allemaal heeft. De PHP van Coodoo heeft de gangbare extensies, waaronder `intl`, `gd`, `zip`, `sodium` en de databases MySQL, PostgreSQL en SQLite. Op een Mac en Linux zitten ook `imagick` en `redis` erin; op Windows niet.

Heeft geen enkele PHP een extensie die je project nodig heeft, dan zie je dat in Benodigdheden, met welke extensie het is. Installeer dan Laravel Herd en kies het onder [Services](Services-(NL)). De agents weten welke extensies er zijn en kiezen bij nieuwe code pakketten die daarmee werken.

## Zelf installeren tijdens de autopilot

Staat **Zelf installeren tijdens de autopilot** aan (standaard), dan installeert Coodoo wat ontbreekt voordat de eerste taak van een doel begint. Staat het uit, dan meldt hij in het logboek wat er mist.

> **Tip:** Is een programma niet te installeren, dan gaan de agents toch verder. Bouwen of testen lukt dan misschien niet; je ziet dat in het logboek.
