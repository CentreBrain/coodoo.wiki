Wil je zelf zien wat het team gebouwd heeft? Met één klik start Coodoo je app.

## Starten

Klik bovenin op **App starten** of open het venster **App** (onder). De knop laat zien wat er gebeurt:

| Knop | Betekenis |
|---|---|
| **App starten** | Klaar om te starten |
| **Installeren…** | Coodoo installeert eerst de onderdelen die je app nodig heeft |
| **App start…** | De app wordt opgestart |
| **App draait** | De app werkt; klik om het venster te openen |

Een website opent met **Openen in je browser**. Een desktop-app opent vanzelf in zijn eigen venster.

In het venster **App** zie je ook wat de app laat zien terwijl hij draait (de uitvoer). Verder: **Stoppen** en **Opnieuw starten**. Sluit je Coodoo af, dan stopt je app ook.

## Hoe weet Coodoo hoe je app start?

Elk project start anders. Coodoo zoekt het in deze volgorde uit:

1. De **Startopdracht** die je zelf invulde in het venster **App**;
2. wat het team opschreef in `.coodoo/run.json`;
3. wat het project zelf zegt: de scripts in `package.json`, of een Django-, Rust- of Go-project.

Je ziet wat Coodoo gevonden heeft als **Automatisch: npm run dev** (bijvoorbeeld).

### Laat de agent het uitzoeken

Vindt Coodoo niets, of klopt het niet? Klik op **Laat Claude het uitzoeken** (of Codex). De agent leest je project en stelt een startopdracht voor, die je ziet bij **Gevonden:**.

### Zelf instellen

Weet je het zelf, vul dan bij **Startopdracht** de opdracht in, bijvoorbeeld `npm run dev`. Laat het veld leeg om Coodoo het weer zelf te laten bepalen.

## Ontbreekt er iets?

Heeft je app Node.js, Python of Java nodig en staat dat niet op je computer, dan zie je dat bij [Benodigdheden](Benodigdheden-(NL)). Coodoo installeert het met één klik.

Mist je app een instelling of sleutel (een `.env`-bestand), dan zie je dat hier met de knop **Invullen**; zie [Instellingen van je app](Instellingen-van-je-app-(NL)).

Heeft je app eenmalig iets nodig voor de eerste start (zoals de database klaarzetten), dan vindt de agent dat ook en zie je een knop **Laat Coodoo dit doen**; zie [Opdrachten](Opdrachten-(NL)).
