De instellingen voor Coodoo zelf, voor alle projecten, vind je onder het tandwiel rechtsboven (**Instellingen**). Er zijn zeven onderdelen. Klik op **Opslaan** om wijzigingen te bewaren; de weergave verandert meteen.

## Algemeen

### Weergave

- **Taal**: Nederlands of English. Standaard Engels; je kunt hem ook rechtsonder op het inlogscherm wisselen.
- **Licht of donker**: **Licht**, **Donker** (standaard) of **Systeem** (volgt je computer).
- **Prestaties tonen**: het gebruik van processor, geheugen en GPU door Coodoo en de programma's die het startte, onderin in de statusbalk. Klik erop voor de laatste tien minuten. Coodoo meet alleen zolang dit zichtbaar is en stopt een minuut later. Kan Coodoo de GPU op je computer niet meten, dan staat er "onbekend op dit systeem". Staat standaard uit.

### Vensters

**Ander project openen**: **Elke keer vragen** (standaard), **In dit venster** of **In een nieuw venster**.

### Meldingen

**Systeemmeldingen**: meldingen als een doel klaar of mislukt is, de wachtrij leeg is, een failsafe ingrijpt, er updates zijn of je GitHub-token bijna verloopt. Staat standaard aan.

### Op al je computers

Coodoo bewaart je instellingen in je eigen **privé**-repository `coodoo-settings` op GitHub. Werk je op een andere computer, dan haalt Coodoo ze daar vanzelf op, en je hoeft niets opnieuw in te stellen. Coodoo maakt de repository zelf aan, de eerste keer dat hij hem nodig heeft.

- `settings/global/settings.json`: de instellingen van de app, zoals modellen, denkniveau, context, thema, taal en meldingen.
- `settings/<eigenaar>/<repo>/settings.json`: de instellingen van een project, zoals rollen, fases, release en MCP-servers. Geheime waarden staan daar niet in.
- `settings/<eigenaar>/<repo>/goals.json`: de [doelen](Doelen-(NL)#op-al-je-computers) van het project.
- `settings/<eigenaar>/<repo>/vault.enc`: de [gedeelde kluis](Projectkluis-(NL)#op-meer-computers) van het project, versleuteld.
- `settings/global/vault.enc`: je Cloudflare-, Bunny- en ElevenLabs-sleutels en de sleutels van je API-docs, versleuteld (zie [Delen met anderen](Je-app-starten-(NL)), [Nova](Nova-(NL)) en [API-docs](API-docs-(NL))).

Wat bij één computer hoort, blijft daar: de projectmap, de paden naar Claude Code en Codex, poorten en je eigen diensten. De flow staat in het project zelf. Pas je op twee computers verschillende instellingen aan, dan wint per instelling de nieuwste.

`coodoo-settings` moet privé blijven. Coodoo controleert dat bij elke synchronisatie. Is hij openbaar gemaakt, dan maakt Coodoo hem meteen weer privé en stuurt hij niets tot dat gelukt is. Je ziet dan een melding bij deze instelling. Met **Nu synchroniseren**, of overal in Coodoo met **⌘⇧S** (Windows: **Ctrl+Shift+S**), haal je meteen de nieuwste instellingen op.

Je token heeft hiervoor toegang tot **alle repositories** nodig, zodat het ook voor `coodoo-settings` geldt.

**Als iets niet lukt**

- **Openbaar en niet privé te maken**: mist je token bijvoorbeeld de permissie om de zichtbaarheid te wijzigen, dan zie je een melding met de reden van GitHub. Coodoo stuurt dan niets, ook geen kluis of statistieken, tot je de repository op GitHub zelf weer privé zet. Daarna verdwijnt de melding. Coodoo controleert dit vlak voor elk bestand dat hij wegschrijft.
- **Groot bestand**: een bestand boven 1 MB haalt Coodoo apart op. Boven 100 MB, of als het niet goed binnenkomt, krijg je een melding en laat Coodoo het bestand op GitHub staan. Hij leest het nooit als leeg en schrijft er dus ook niet overheen.
- **Onvolledige lijst**: heeft je repository zoveel bestanden dat GitHub de lijst afkapt, dan vraagt Coodoo hem per map op. Lukt ook dat niet helemaal, dan stopt de ronde met een melding en verwijdert Coodoo niets.
- **Ander GitHub-account**: log je in met een ander account, dan controleert Coodoo meteen de `coodoo-settings` van dat account. Meldingen over de repository van het vorige account verdwijnen.

### Projectmap

Waar Coodoo projecten neerzet als je ze opent of aanmaakt. Standaard `~/CoodooProjects`. Wijzig met **Kies…**.

## Agents

Per agent (Claude Code en Codex):

- of hij **gevonden** is, en welke versie;
- **Model** en **denkkracht**; zie [Het team](Het-team-(NL)#model-en-denkkracht);
- **Geavanceerd → Pad naar CLI**: als het programma op een ongewone plek staat.

**Opnieuw zoeken** zoekt de agents opnieuw.

**Uitvoering → Time-out per stap**: hoe lang een stap maximaal mag duren voordat hij wordt afgebroken, van 5 tot 240 minuten. Standaard 45.

## Context

- **Contextvenster**: hoeveel tekst een agent tegelijk kan overzien: 200k, 400k, 500k, 750k of 1M tokens (standaard 1M, of minder als het model niet meer aankan).
- **Compacteren bij**: bij hoeveel procent vol de agent zijn gesprek samenvat, van 30 tot 90%. Standaard 50%. Lager betekent vaker samenvatten maar een frissere blik; hoger betekent meer onthouden.

## GitHub

Je account, het soort token en wanneer het verloopt, en de **Permissies** die het heeft. Beheren doe je bij **Accounts**; **Afmelden** koppelt GitHub los.

## API-docs

De lijst met API-docs voor al je projecten. Je voegt ze hier één keer toe en zet ze per project aan. Zie [API-docs](API-docs-(NL)).

## Bunny

Koppel je Bunny-account om met [Release](Release-(NL)#bunny-cdn) naar Bunny CDN uit te brengen: app-downloads of een website. Je ziet hier je storage zones en op welk adres ze online staan.

Coodoo bewaart de sleutel pas als het je storage zones ermee kon ophalen. Lukt dat niet, dan zie je waarom (verkeerde sleutel, geen antwoord, offline) en blijft er niets bewaard. Lukt alleen het ophalen van de pull zones niet, dan staan je storage zones er wel, met een melding eronder: na een release leegt Coodoo de cache dan niet. Wat er bij een release gebeurt als iets niet lukt, staat bij Release onder **Bunny CDN**.

## ElevenLabs

Koppel ElevenLabs om [Nova](Nova-(NL)) een menselijke stem te geven. Je kiest hier de stem en het model, en of Nova ElevenLabs gebruikt. Hoe je koppelt, staat bij [Nova](Nova-(NL)#een-menselijke-stem-met-elevenlabs).

## Failsafes

De vaste veiligheidsregels en de lijst **Tegengehouden acties**. Zie [Failsafes](Failsafes-(NL)).

## Account

Met welk account je bent ingelogd, en wanneer Coodoo dat voor het laatst bij de server heeft gecontroleerd. **Nu controleren** kijkt het opnieuw na; **Uitloggen op dit apparaat** logt deze computer uit, ook bij de server.

Coodoo controleert bij het opstarten, elk half uur, vlak voor de autopilot start en na de slaapstand of je account nog toegang heeft. Is je inlog niet meer geldig, of log je uit, dan pauzeren alle autopilots en staat de app achter het inlogscherm.

Zonder internet blijft Coodoo **3 dagen** werken na de laatste geslaagde controle. Daarna gaat hij op slot, maar je blijft ingelogd: je ziet **Verbinding maken…**, Coodoo probeert het vanzelf opnieuw en gaat weer open zodra er verbinding is. Je hoeft dan niet opnieuw in te loggen. Komt je laptop uit de slaapstand, dan wacht Coodoo eerst tot het internet terug is. Een inlogpagina van een wifi-netwerk (hotel, trein) of een storing bij de server telt ook als geen verbinding. Alleen als de server zegt dat je inlog niet meer geldig is, vraagt Coodoo je opnieuw in te loggen.

## Updates

Klik onderin op het versienummer voor **Over Coodoo en updates**.

### Coodoo zelf

Coodoo kijkt kort na het starten, daarna elk half uur, en als je na een tijdje terugkomt in het venster of er een nieuwe versie is. Meteen kijken kan via **Over Coodoo en updates**.

De update wordt op de achtergrond gedownload, op Windows en op macOS. Klik op **Herstarten en bijwerken**; een lopende autopilot wordt eerst gepauzeerd, zodat er geen werk verloren gaat. Na de herstart ga je verder met **Hervatten**.

Coodoo voor macOS is ondertekend en door Apple gecontroleerd (genotariseerd), dus macOS opent hem zonder waarschuwing. Had je een versie van vóór 1.26.0? Installeer de nieuwe versie dan één keer zelf vanaf de releasepagina; daarna gaat bijwerken vanzelf. Lukt het bijwerken op de Mac een keer niet, dan zie je weer **Downloaden**.

### Wat is er nieuw

De eerste keer dat Coodoo na een update start, zie je het venster **Wat is er nieuw**: wat er veranderd is sinds de versie die je had, in gewone taal. Sloeg je updates over, dan staan de laatste versies (hooguit 8) erin. Sluit je het venster, dan komt het pas bij de volgende update terug. Na een nieuwe installatie of bij een versie zonder nieuws zie je het niet.

Later teruglezen kan altijd: klik op het startscherm (geen project open) op **Wat is er nieuw**. Daar staan alle versies tot en met de versie die je nu hebt.

### Claude Code en Codex

Coodoo kijkt ook of er nieuwe versies van de agents zijn en meldt dat. Klik op **Bijwerken**. Terwijl de autopilot draait kan dat niet, zodat een agent niet midden in zijn werk verandert.

### Als iets niet lukt

- **Geen verbinding met de updateserver**: controleer je internet of VPN. Coodoo kijkt vanzelf opnieuw, of klik in **Over Coodoo en updates** op **Opnieuw controleren**.
- **Er is nog geen release gepubliceerd** of **GitHub laat Coodoo even niet zoeken**: je hoeft niets te doen. Coodoo probeert het later opnieuw.
- **Lukt bijwerken op de Mac niet**, of klopt de handtekening van de nieuwe versie niet: klik op **Downloaden** en installeer de nieuwe versie zelf vanaf de releasepagina.
- **Herstarten om bij te werken lukte niet**: klik nog een keer op **Herstarten en bijwerken**.
- **Een agent bijwerken mislukt**: de melding noemt de laatste regels van het updateprogramma. Vindt Coodoo de agent niet meer, installeer hem dan opnieuw. Na 5 minuten stopt Coodoo een update die blijft hangen; probeer het later opnieuw.
- **Er wordt al een agent bijgewerkt**: wacht tot die update klaar is en klik dan op **Bijwerken** bij de volgende.

Meldingen tonen nooit je tokens of de map van je gebruikersaccount; die zie je als `~`.

## Je gegevens op deze computer

Coodoo bewaart je instellingen, je projectenlijst, je tokens, je geheimen en de kluis in zijn gegevensmap:

- Windows: `%APPDATA%\Coodoo`
- macOS: `~/Library/Application Support/Coodoo`
- Linux: `~/.config/Coodoo`

Tokens, geheimen en de kluis staan daar versleuteld met de sleutelbos van je computer, en alleen jouw gebruiker kan ze lezen.

Coodoo schrijft een bestand altijd helemaal of helemaal niet. Valt de stroom uit of loopt Coodoo vast tijdens het opslaan, dan blijft de vorige versie heel. Wat er van zo'n onderbroken opslag over is, ruimt Coodoo bij de volgende start op.

### Een beschadigd bestand

Is een bestand toch beschadigd, bijvoorbeeld door een fout op de schijf, dan bewaart Coodoo eerst een kopie voordat het er iets overheen schrijft. De kopie heet zoals het bestand, met `.corrupt-` en de datum en tijd erachter, bijvoorbeeld `projects.json.corrupt-20261210-142233`. Je krijgt dan een melding met die naam. Coodoo gaat verder met de standaardwaarden; je projecten kun je opnieuw openen vanuit hun map.

Bij een beschadigde kluis, beschadigde MCP-geheimen of beschadigde GitHub-tokens van organisaties weigert Coodoo het opslaan met een melding, zodat de rest niet verloren gaat. Een nieuw GitHub-token kun je altijd opslaan; het oude bestand staat dan als kopie ernaast.

De wachtrij met doelen van een project staat in `.coodoo/state.json` in de projectmap. Is dat bestand beschadigd, dan bewaart Coodoo er ook eerst een kopie van in `.coodoo` en begint met een lege wachtrij; je doelen staan nog in de kopie. Kan Coodoo het bestand even niet lezen (omdat een ander programma het open heeft), dan laat het het staan en neemt het geen nieuwe doelen aan tot het weer te lezen is.

Coodoo haalt de kopieën nooit zelf weg. Heb je ze niet meer nodig, dan mag je ze verwijderen. Een kopie van een geheim bestand blijft versleuteld.

Is de sleutelbos van je computer op slot (bijvoorbeeld vlak na het inloggen), dan is een bestand niet beschadigd: Coodoo slaat dan niets op en vraagt je het opnieuw te proberen.

## Opstartscherm

Bij het starten toont Coodoo een opstartscherm met de stappen die het doorloopt (instellingen laden, inlog controleren, Claude Code en Codex zoeken, updates zoeken…). Het staat minstens vijf seconden in beeld.
