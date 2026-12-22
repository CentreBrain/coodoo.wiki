Hoe lang duurde het werk, hoeveel tokens gebruikten de agents en wat kostte dat? Dat zie je op de pagina **Statistieken**. Bovenin de app zie je daarnaast hoeveel van je abonnementen je gebruikt.

## De pagina Statistieken

Kies bovenaan de periode: **7 dagen**, **30 dagen** (standaard) of **Alles**. Met de schakelaar kies je of de grafieken kosten, tokens of tijd tonen.

### Totalen

| Getal | Betekenis |
|---|---|
| **Tijd** | Hoe lang de agents bezig waren |
| **Agenttijd** | De tijd van alle stappen opgeteld |
| **Tokens** | Invoer (met het deel uit de cache) en uitvoer |
| **Kosten** | Wat het werk kostte; zie hieronder |
| **Stappen** | Hoeveel keer een agent aan het werk ging |
| **Doelen** en **Taken** | Hoeveel er klaar en mislukt zijn, en hoe lang een taak gemiddeld duurt |

### Uitsplitsingen

- **Per dag**: een grafiek over de periode;
- **Per agent**: Claude tegenover Codex;
- **Per rol**: ontwikkeling, research, design, review;
- **Per doel**: klik op een doel voor de stappen;
- **Langste stappen** en **Mislukte stappen**;
- **Voorbereiding** (research, design, plan) en **Mergen en opleveren**.

## Hoe de kosten berekend worden

- **Claude**: Claude Code meldt na elke stap zelf wat die kostte. Coodoo telt dat op.
- **Codex**: Codex meldt alleen tokens. Coodoo schat de kosten met de API-prijzen van OpenAI (opgehaald uit een openbare prijslijst, hooguit eens per dag, met een ingebouwde lijst als reserve). Daarom staat er **≈** voor. Een prijs die geen geldig getal is of onder nul ligt, slaat Coodoo over; voor dat model geldt dan de ingebouwde lijst.

> **Let op:** Werk je met een abonnement (Claude Pro/Max of ChatGPT Plus/Pro), dan betaal je niet per token. De kosten laten zien wat hetzelfde werk via de API gekost zou hebben. Handig om te vergelijken, maar geen rekening.

De gegevens staan in `.coodoo/logs/steps.jsonl` in je project.

### Op al je computers

Werk je op meer computers aan hetzelfde project, dan telt de pagina Statistieken het werk van al die computers mee. Elke computer zet zijn eigen stappen in je privé-repository [coodoo-settings](App-instellingen-(NL)#op-al-je-computers), één bestand per maand, en haalt die van de andere computers op. Zo wordt niets dubbel geteld. Dat gebeurt samen met je instellingen, elke vijf minuten of met **Nu synchroniseren**. Sleutels en tokens gaan nooit mee: die maakt Coodoo onleesbaar voordat er iets weggaat.

**Als iets niet lukt**

- Lukt het bij één project niet, dan gaan de andere projecten gewoon door. Wat gelukt is, stuurt Coodoo de volgende keer niet opnieuw. Een korte melding staat bij [Op al je computers](App-instellingen-(NL)#op-al-je-computers) in de instellingen, zonder sleutels of tokens. Na een geslaagde ronde verdwijnt hij.
- Kan Coodoo een kluis op deze computer niet lezen, dan weet hij niet welke sleutels hij moet weghalen. Hij stuurt die ronde dan geen statistieken en meldt dat.
- Een kapotte of lege regel van een andere computer slaat Coodoo over; de rest telt gewoon mee.

## Verbruik van je abonnementen

Bovenin de app, naast de status, staan per agent twee balkjes:

- **5u**: het blok van 5 uur. Claude en Codex beperken hoeveel je binnen vijf uur mag gebruiken.
- **7d**: het verbruik van deze week.

Klik erop voor **Verbruik van je abonnementen**. Per agent zie je **Blok van 5 uur** en **Deze week**, met hoeveel procent gebruikt is, de **Reset** (houd de muis erop voor hoe lang het nog duurt), en wanneer het gecontroleerd is. **Nu opnieuw controleren** haalt de nieuwste stand op.

Coodoo kijkt kort na het starten, elke vijf minuten en na elke stap van de autopilot.

### Het tempo

In elk balkje staat een **streep**: waar je verbruik nu zou zijn als je het gelijk over het blok of de week verdeelt. Een week heeft 7 dagen, dus per dag hoort er ongeveer 14% bij. Halverwege de week staat de streep op 50%.

- Zit je verbruik **onder de streep**, dan kom je de week door. Het balkje is dan blauw, en in het overzicht staat **Onder tempo**. Houd de muis op dat label voor de prognose, bijvoorbeeld *Nu 23% verwacht. Op deze snelheid eindig je op 41%*.
- Zit je **erboven**, dan wordt het balkje oranje, de streep rood en staat er **Boven tempo**, met in de tooltip waar je op deze snelheid eindigt of wanneer het vol is.

### Binnen het tempo blijven

In **Verbruik van je abonnementen** kies je **per agent** bij **Binnen tempo** voor **5u** (het blok van 5 uur), **7d** (de week), of allebei. Zo kun je het voor Codex aanzetten en voor Claude uit laten. Heeft je abonnement geen blok van 5 uur, dan zie je alleen **7d**. Komt een agent waarvoor het aanstaat en die je project gebruikt boven de streep, dan pauzeert de autopilot. De lopende stap gaat bij hervatten verder waar hij was. Zodra het verbruik weer onder de streep zit (de streep schuift mee met de tijd), of het blok of de week opnieuw begint, gaat de autopilot vanzelf verder. Op het dashboard van het project zie je waarom hij gepauzeerd is. De instelling gaat via `coodoo-settings` mee naar je andere computers.

### Een reset gebruiken

Soms krijg je van Codex of Claude een **reset** cadeau: daarmee vul je je tegoed in één keer weer aan.

**Codex.** Je ziet hoeveel resets je hebt en wanneer de eerste vervalt. Klik op **Gebruiken**; Coodoo vraagt dan of je het zeker weet. Een gebruikte reset krijg je niet terug, en je week kan daarna op een andere dag opnieuw beginnen.

Coodoo weigert een reset die je niet nodig hebt:

- zolang elke limiet van je abonnement onder de 80% zit (heb je alleen een weeklimiet, dan telt alleen de week);
- als het volle blok binnen een half uur, of de volle week binnen 6 uur, vanzelf opnieuw begint.

Vlak voor het toepassen haalt Coodoo je verbruik nog een keer op. De autopilot en de agents gebruiken nooit zelf een reset.

**Claude.** Coodoo kan het aantal resets bij Claude nog niet ophalen. Met **Openen** ga je naar de pagina op claude.ai waar je ze ziet en gebruikt.

> **Tip:** Zit een agent aan zijn limiet, dan wacht de autopilot of laat hij de andere agent het overnemen (bij **Terugvallen**). Zie [Autopilot](De-autopilot-(NL)#als-een-agent-niet-wil).
