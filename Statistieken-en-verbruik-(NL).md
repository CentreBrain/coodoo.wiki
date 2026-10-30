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
- **Voorbereiding** (research, design, plan) en **Samenvoegen en opleveren**.

## Hoe de kosten berekend worden

- **Claude**: Claude Code meldt na elke stap zelf wat die kostte. Coodoo telt dat op.
- **Codex**: Codex meldt alleen tokens. Coodoo schat de kosten met de API-prijzen van OpenAI (opgehaald uit een openbare prijslijst, hooguit eens per dag, met een ingebouwde lijst als reserve). Daarom staat er **≈** voor.

> **Let op:** Werk je met een abonnement (Claude Pro/Max of ChatGPT Plus/Pro), dan betaal je niet per token. De kosten laten zien wat hetzelfde werk via de API gekost zou hebben. Handig om te vergelijken, maar geen rekening.

De gegevens staan in `.coodoo/logs/steps.jsonl` in je project.

## Verbruik van je abonnementen

Bovenin de app, naast de status, staan per agent twee balkjes:

- **5u**: het blok van 5 uur. Claude en Codex beperken hoeveel je binnen vijf uur mag gebruiken.
- **7d**: het verbruik van deze week.

Klik erop voor **Verbruik van je abonnementen**. Per agent zie je **Blok van 5 uur** en **Deze week**, met hoeveel procent gebruikt is, **Weer vrij over … ·** het tijdstip waarop het weer vrijkomt, en wanneer het gecontroleerd is. **Nu opnieuw controleren** haalt de nieuwste stand op.

Coodoo kijkt kort na het starten, elke vijf minuten en na elke stap van de autopilot.

> **Tip:** Zit een agent aan zijn limiet, dan wacht de autopilot of laat hij de andere agent het overnemen (bij **Terugvallen**). Zie [Autopilot](De-autopilot-(NL)#als-een-agent-niet-wil).
