De instellingen voor Coodoo zelf, voor alle projecten, vind je onder het tandwiel rechtsboven (**Instellingen**). Er zijn zeven onderdelen. Klik op **Opslaan** om wijzigingen te bewaren; de weergave verandert meteen.

## Algemeen

### Weergave

- **Taal**: Nederlands of English. Standaard Engels; je kunt hem ook rechtsonder op het licentiescherm wisselen.
- **Licht of donker**: **Licht**, **Donker** (standaard) of **Systeem** (volgt je computer).

### Vensters

**Ander project openen**: **Elke keer vragen** (standaard), **In dit venster** of **In een nieuw venster**.

### Meldingen

**Systeemmeldingen**: meldingen als een doel klaar of mislukt is, de wachtrij leeg is, een failsafe ingrijpt, er updates zijn of je GitHub-token bijna verloopt. Staat standaard aan.

### Op al je computers

Coodoo bewaart je instellingen in je eigen **privé**-repository `coodoo-settings` op GitHub. Werk je op een andere computer, dan haalt Coodoo ze daar vanzelf op, en je hoeft niets opnieuw in te stellen. Coodoo maakt de repository zelf aan, de eerste keer dat hij hem nodig heeft.

- `settings/global/settings.json`: de instellingen van de app, zoals modellen, denkniveau, context, thema, taal en meldingen.
- `settings/<eigenaar>/<repo>/settings.json`: de instellingen van een project, zoals rollen, fases, release en MCP-servers. Geheime waarden staan daar niet in.
- `settings/<eigenaar>/<repo>/vault.enc`: de [gedeelde kluis](Projectkluis-(NL)#op-meer-computers) van het project, versleuteld.
- `settings/global/vault.enc`: je Cloudflare-, Bunny- en ElevenLabs-sleutels, versleuteld (zie [Delen met anderen](Je-app-starten-(NL)) en [Nova](Nova-(NL))).

Wat bij één computer hoort, blijft daar: de projectmap, de paden naar Claude Code en Codex, poorten en je eigen diensten. De flow staat in het project zelf. Pas je op twee computers verschillende instellingen aan, dan wint per instelling de nieuwste.

`coodoo-settings` moet privé blijven. Coodoo controleert dat bij elke synchronisatie. Is hij openbaar gemaakt, dan maakt Coodoo hem meteen weer privé en stuurt hij niets tot dat gelukt is. Je ziet dan een melding bij deze instelling. Met **Nu synchroniseren**, of overal in Coodoo met **⌘⇧S** (Windows: **Ctrl+Shift+S**), haal je meteen de nieuwste instellingen op.

Je token heeft hiervoor toegang tot **alle repositories** nodig, zodat het ook voor `coodoo-settings` geldt.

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

## Bunny

Koppel je Bunny-account om met [Release](Release-(NL)#bunny-cdn) naar Bunny CDN uit te brengen: app-downloads of een website. Je ziet hier je storage zones en op welk adres ze online staan.

## ElevenLabs

Koppel ElevenLabs om [Nova](Nova-(NL)) een menselijke stem te geven. Je kiest hier de stem en het model, en of Nova ElevenLabs gebruikt. Hoe je koppelt, staat bij [Nova](Nova-(NL)#een-menselijke-stem-met-elevenlabs).

## Failsafes

De vaste veiligheidsregels en de lijst **Tegengehouden acties**. Zie [Failsafes](Failsafes-(NL)).

## Licentie

Je abonnement en wanneer het verloopt. **Nu controleren** kijkt de licentie opnieuw na; **Afmelden op dit apparaat** meldt deze computer af. Vanaf een maand voor het einde staat er ook **Verlengen**: daarmee koop je het volgende jaar.

Verloopt je licentie, dan pauzeren alle autopilots en staat de app achter het licentiescherm tot je een geldige sleutel invoert.

Zonder internet blijft Coodoo **3 dagen** werken na de laatste geslaagde controle. Daarna gaat hij op slot, maar je sleutel blijft op deze computer staan: je ziet **Verbinding maken…**, Coodoo probeert het vanzelf opnieuw en gaat weer open zodra er verbinding is. Je hoeft je sleutel dan niet opnieuw in te voeren. Komt je laptop uit de slaapstand, dan wacht Coodoo eerst tot het internet terug is voordat hij de licentie controleert. Een inlogpagina van een wifi-netwerk (hotel, trein) of een storing bij de licentieserver telt ook als geen verbinding. Alleen als de licentieserver zegt dat je sleutel niet (meer) geldig is, vraagt Coodoo om een sleutel.

## Updates

Klik onderin op het versienummer voor **Over Coodoo en updates**.

### Coodoo zelf

Coodoo kijkt kort na het starten, daarna elk half uur, en als je na een tijdje terugkomt in het venster of er een nieuwe versie is. Meteen kijken kan via **Over Coodoo en updates**.

De update wordt op de achtergrond gedownload, op Windows en op macOS. Klik op **Herstarten en bijwerken**; een lopende autopilot wordt eerst gepauzeerd, zodat er geen werk verloren gaat. Na de herstart ga je verder met **Hervatten**.

Coodoo voor macOS is ondertekend en door Apple gecontroleerd (genotariseerd), dus macOS opent hem zonder waarschuwing. Had je een versie van vóór 1.26.0? Installeer de nieuwe versie dan één keer zelf vanaf de releasepagina; daarna gaat bijwerken vanzelf. Lukt het bijwerken op de Mac een keer niet, dan zie je weer **Downloaden**.

### Claude Code en Codex

Coodoo kijkt ook of er nieuwe versies van de agents zijn en meldt dat. Klik op **Bijwerken**. Terwijl de autopilot draait kan dat niet, zodat een agent niet midden in zijn werk verandert.

## Opstartscherm

Bij het starten toont Coodoo een opstartscherm met de stappen die het doorloopt (instellingen laden, licentie controleren, Claude Code en Codex zoeken, updates zoeken…). Het staat minstens vijf seconden in beeld.
