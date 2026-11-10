Veel apps hebben instellingen nodig die niet in de code staan: een poort, het adres van een database, of een sleutel van je betaalprovider. Die staan in een `.env`-bestand. In Coodoo vul je ze in zonder zelf bestanden te openen. Open het venster **Instellingen van je app** (rechts).

## Wat Coodoo laat zien

Coodoo zoekt in je project naar `.env`-bestanden en hun voorbeelden, zoals `.env.example`. Heeft een map alleen een voorbeeld, dan maakt Coodoo de `.env` voor je aan zodra je opslaat.

Per instelling zie je de naam en de uitleg die de agent erboven zette. Instellingen die nog leeg zijn, krijgen het label **nog invullen**. Het venster **App** waarschuwt ook als je app nog iets mist.

## Per regel kiezen

| Keuze | Wanneer |
|---|---|
| **Zelf invullen** | Gewone waarden zonder geheim, zoals `PORT` of de naam van je app |
| **Uit de kluis** | Sleutels en wachtwoorden. Kies er een uit de [Projectkluis](Projectkluis-(NL)) of maak er meteen een nieuwe aan |
| **Leeg laten** | De app heeft hem (nog) niet nodig |

Klik daarna op **Opslaan**.

### Een sleutel uit de kluis: twee manieren

- **Alleen bij starten** (veiligst, standaard). De sleutel staat nergens in een bestand. Coodoo geeft hem mee als het je app start, met **App starten** of als het team je app bekijkt. Agents krijgen hem nooit.
- **Ook in het .env-bestand.** Je app vindt de sleutel dan ook als je hem buiten Coodoo start. Coodoo zorgt eerst dat het bestand buiten git blijft. Let op: de agents kunnen het bestand lezen.

Staat een bestand in git (het gaat mee naar GitHub), dan kan alleen de eerste manier.

## Er staat al een sleutel in het bestand

Een waarde die op een sleutel lijkt, laat Coodoo niet zien. Je ziet **Laten zoals het is**. Met **Naar de kluis** gaat de waarde de kluis in en haalt Coodoo hem uit het bestand; daarna geeft Coodoo hem alleen bij het starten mee.

## Firebase koppelen

Gebruikt je app Firebase, dan zie je bovenaan het venster een Firebase-kaart. Coodoo regelt de sleutels; je hoeft niets te kopiëren of te plakken.

1. **Inloggen met Google.** Je logt in op de inlogpagina van Google zelf. Coodoo bewaart de login versleuteld op deze computer en ziet je wachtwoord niet.
2. **Firebase-project kiezen.** Kies een bestaand project of laat Coodoo een nieuw project maken.
3. Coodoo zet je Android-, iOS- en web-app in Firebase als ze er nog niet zijn, en haalt hun configuratie op:
   - **Sleutels** (API-keys, `google-services.json`, `GoogleService-Info.plist`) gaan naar de [Projectkluis](Projectkluis-(NL)). Coodoo geeft ze alleen mee als het je app start of bouwt.
   - **Gewone gegevens** zoals de project-id en de app-id komen als gewone waarde in `.env`.
   - Heeft je app nog geen Firebase-instellingen, dan zet Coodoo de gebruikelijke namen in `.env.example`, zodat de agents weten hoe ze heten.
   - `google-services.json` en `GoogleService-Info.plist` zet Coodoo alleen tijdens het bouwen in je project en haalt ze daarna weer weg. Maakt je project het bestand zelf uit een voorbeeld, dan geeft Coodoo alleen de sleutel mee.
   - De vingerafdruk (SHA-1) van je test-builds komt bij de Android-app, zodat inloggen met Google werkt.
4. **Server-sleutel** (alleen als je server of scripts `firebase-admin` gebruiken): download het service-account-bestand in de Firebase-console en kies het in Coodoo. Het gaat de kluis in zonder dat je het ziet, en Coodoo biedt aan het gedownloade bestand naar de prullenbak te verplaatsen. Vraagt je app om `GOOGLE_APPLICATION_CREDENTIALS`, dan zet Coodoo het bestand bij het starten in zijn eigen map, niet in je project. Het service-account gaat alleen mee als jij zelf op **App starten** klikt, niet als het team je app bekijkt, een opdracht draait of voor de telefoon bouwt.

Firebase-bestanden staan in `.gitignore`. Een commit met een Firebase-sleutel of een service-account erin houdt Coodoo tegen, ook als de sleutel nog niet in de kluis staat.

## Op meer computers

Welke instelling welke kluissleutel gebruikt, staat in `.coodoo/env.json` (alleen namen, nooit waarden) en gaat mee naar GitHub. De kluis zelf staat op elke computer apart. Op een andere computer zie je dus welke sleutel er in de kluis ontbreekt, en voeg je hem daar toe.

## Nieuwe instellingen

Heeft een nieuw doel een sleutel nodig, dan zet de agent hem in `.env.example` met uitleg erboven. Hij verschijnt dan vanzelf in dit venster. Plak een sleutel nooit in de chat; vul hem hier in.
