Een **release** is een versie van je app die je uitbrengt: met een versienummer, een label op GitHub en de bestanden die mensen kunnen downloaden. Dat doe je op de pagina **Release**.

## Versienummers

Coodoo houdt versienummers bij volgens **semantic versioning**: `1.4.2` betekent grote versie 1, functieversie 4, fixversie 2.

- Na elk doel verhoogt Coodoo het nummer van elk onderdeel dat veranderde en schrijft wat er nieuw is in `CHANGELOG.md`. Dit staat aan bij **Autopilot-instellingen → Versienummers bijhouden**.
- De nummers staan in `.coodoo/versions.json`, het enige teamgeheugenbestand dat wel in git staat.
- Op het dashboard zie je ze bij **Onderdelen**.

## Changelog voor gebruikers

`CHANGELOG.md` is technisch. Daarnaast schrijft Coodoo bij elke nieuwe versie een changelog voor de mensen die je app gebruiken: alleen wat zij merken, in gewone taal, gegroepeerd onder Nieuw, Opgelost en Verbeterd.

- Kies de talen bij **Autopilot-instellingen → Changelog voor gebruikers**. Standaard is dat Nederlands. Een taal die je later toevoegt, krijgt een item vanaf de volgende versie; oudere versies vul je aan op de pagina [Changelog](Changelog-(NL)).
- Per taal staat de changelog in `changelog/nl.md`, `changelog/en.md` enzovoort, met de nieuwste versie bovenaan. De bestanden gaan mee in de versie-commit.
- Merken gebruikers niets van een versie, bijvoorbeeld bij alleen onderhoud, dan staat er één neutrale zin.
- Lukt het schrijven niet, dan gaat de versie gewoon door. Coodoo onthoudt in `.coodoo/versions.json` welk item nog ontbreekt.
- Bij een release op GitHub wordt deze changelog de releasetekst: in de taal van Coodoo als je project die heeft, anders in de eerste gekozen taal.

## Eenmalig instellen

De eerste keer klik je op **Eerst eenmalig instellen**. Je beantwoordt een paar vragen:

### Vanaf welke branch?

De branch waaruit je uitbrengt, meestal `main`.

### Waar wordt er gebouwd?

- **Op deze computer**: gratis. Vul het **Bouwcommando** in, of klik op **Voorstel invullen** zodat Coodoo het voorstelt.
- **Op GitHub (Actions)**: GitHub bouwt het. Vul de **Naam van de workflow** in (standaard `release.yml`). De workflow moet met de hand te starten zijn (`workflow_dispatch`) en een invoer `tag` hebben.

### Voor welke platformen? (desktop-apps)

Herkent Coodoo een desktop-app, dan kies je hier voor welke platformen hij gebouwd wordt: **Windows**, **macOS** en **Linux**, ook meerdere tegelijk. Coodoo stelt het bouwcommando en de bestanden voor de release dan zelf samen; die hoef je niet in te vullen. Wil je dat toch zelf doen, zet dan alle platformen uit.

Coodoo herkent:

| Soort app | Wat op welke computer kan |
|---|---|
| **Electron (electron-builder)** | macOS op een Mac; Windows op Windows en op een Mac; Linux op Linux |
| **Electron (Forge)**, **Tauri**, **Flutter** | Alleen het platform van de computer waarop je bouwt |
| **.NET** | Alle platformen vanaf elke computer, behalve WPF en Windows Forms (alleen Windows) |

Bij elk platform staat of het **Op deze computer** kan. Wat hier niet kan, slaat Coodoo bij een release over; dat bouw je op een andere computer, of met GitHub Actions. Flutter- en .NET-builds gaan als zip in de release.

### Ondertekenen

Een ondertekende app opent zonder waarschuwing van macOS of Windows. Kies per platform welk certificaat erbij hoort:

- **macOS: Developer ID**, om de app te ondertekenen;
- **macOS: notarisatie bij Apple**, zodat macOS hem zonder vragen opent;
- **Windows: codesigning-certificaat**.

Coodoo kan ondertekenen voor **Electron (electron-builder)**, en voor macOS bij **Tauri**. Zonder certificaat wordt de app gewoon gebouwd, maar niet ondertekend.

De certificaten zelf voeg je toe bij **Instellingen → Certificaten**. Ze gelden voor al je projecten. Je kiest er een bestand voor (.p12 of .pfx met het wachtwoord, of voor de notarisatie een .p8-sleutel met de Key ID en de Issuer ID). Coodoo controleert of het wachtwoord past en bewaart bestand en wachtwoord versleuteld in de kluis van Coodoo. Via coodoo-settings komen ze ook op je andere gekoppelde computers. Coodoo laat ze nooit meer zien; tijdens het bouwen staan ze even in een afgeschermde tijdelijke map, die daarna weer weg is.

### Welke bestanden komen in de release?

Patronen voor de bestanden die mee moeten, zoals `dist/*.dmg` of `build/*.zip`.

### Geavanceerd: variabelen voor de build

Heeft de build sleutels nodig (bijvoorbeeld om je app te ondertekenen)? Kies per variabele een sleutel uit de [Projectkluis](Projectkluis-(NL)) of een **Gewone waarde**.

### Waar kunnen releases heen?

| Bestemming | Wat je nodig hebt |
|---|---|
| **GitHub, in deze repository** | Niets extra |
| **GitHub, in een andere repository** | De **Repository**, en een token: **Mijn GitHub-login in Coodoo** of een token uit de kluis |
| **Eigen opslag (S3)** | Bucket, **Regio**, eventueel het **Adres van de opslag** (voor Cloudflare R2, DigitalOcean Spaces of MinIO), een **Map in de bucket** (standaard `{tag}/`) en de toegangssleutels uit de kluis |

## Een mobiele app (Android en iOS)

Heeft je project een mobiele app (Tauri v2, Expo, React Native, Flutter of een Android-project), dan staat bij **Hoe wordt de app gebouwd?** een blok **Mobiel**. Kies **Android**, **iOS** of allebei.

### Android

Coodoo bouwt een **AAB** voor Google Play en een **APK** om zelf te installeren, met het versienummer van de release.

Elke Android-app wordt ondertekend met een **uploadsleutel**:

- **Uploadsleutel maken**: Coodoo maakt er een en zet hem in de [Projectkluis](Projectkluis-(NL)). Hij komt nooit in je project, en via de gedeelde kluis staat hij ook op je andere computers.
- **Ik heb al een sleutel**: staat je app al in Google Play, kies dan het sleutelbestand dat je daar al voor gebruikt, en vul het wachtwoord in. Coodoo controleert het en zet het in de kluis.

Een andere sleutel nodig? Klik **Andere sleutel gebruiken**. Staat je app al in Google Play, doe dat dan alleen als Google je nieuwe uploadsleutel heeft goedgekeurd: met een andere sleutel neemt Google je updates niet aan. Coodoo bewaart de oude sleutel als vorige sleutel in de kluis; met **Vorige sleutel terugzetten** heb je hem terug. Coodoo laat de SHA-1-vingerafdruk van de sleutel zien. Die heb je nodig in Google Play en Firebase.

Installeer eerst Android in het [Telefoon-paneel](Telefoon-(NL)), als je dat nog niet hebt gedaan.

### iOS

Hiervoor heb je nodig:

- een **Mac met Xcode** uit de App Store (de Command Line Tools zijn niet genoeg);
- een **Apple Developer-account**;
- een **App Store Connect API-sleutel** in Coodoo's certificaten (dezelfde soort als voor de notarisatie van een macOS-app);
- je **Team ID** (op developer.apple.com bij Membership).

Xcode regelt de certificaten en profielen dan zelf. Coodoo bouwt een **IPA** en stuurt die naar **TestFlight**. Na de verwerking bij Apple, meestal een kwartier, staat hij daar. Heeft je project CocoaPods nodig, dan installeert Coodoo dat met Homebrew.

## Als een build mislukt

Mislukt het bouwen, dan laat Coodoo direct een agent uitzoeken wat er misging. Je ziet het onder de melding op de Release-pagina, eerst als **zoekt uit wat er misging…**, daarna met:

- **Wat er misging**: de oorzaak, in gewone taal;
- **Zo los je het op** of **Zo lost het team het op**: de stappen.

De agent leest het logboek en je project, maar past niets aan. Sleutels en wachtwoorden staan in het logboek al als `REDACTED`, dus die ziet hij niet.

Zit de oplossing in de code of de build-instellingen van je project, dan staat er een knop **Laat het team het oplossen**. Die zet de oplossing als doel in de wachtrij; start daarna de autopilot en probeer de release opnieuw. Ligt het buiten je project (een programma dat ontbreekt, een certificaat, inloggen), dan zegt de agent wat jij moet doen.

## Een versie uitbrengen

1. Klik op **Nieuwe versie uitbrengen**.
2. **Welke versie wordt dit?** Coodoo doet een voorstel op basis van wat er veranderde (**aanbevolen**). Of kies zelf: **Grote wijziging**, **Nieuwe functies**, **Alleen fixes**, de **Huidige versie**, of **Zelf invullen**.
3. **Waarheen**: kies de bestemming.
4. Klik op **Uitbrengen**.

Coodoo doorloopt dan: **Controleren** → **Versie zetten** → **Bouwen** → **Versielabel op GitHub** → **Uploaden**. Bestanden gaan eerst naar een concept-release, die pas gepubliceerd wordt als alles gelukt is.

Bij **Eerdere releases** zie je wat er al uitgebracht is.

> **Let op:** Een bestand dat al in een release staat, wordt nooit vervangen, en Coodoo verwijdert nooit iets. Wil je een release opnieuw doen, breng dan een nieuwe versie uit.
