Het scherm van Coodoo lijkt op dat van een ontwikkelomgeving zoals IntelliJ: een balk bovenin, smalle stroken met knoppen aan de zijkanten, en in het midden tabbladen. Hieronder lopen we alles langs.

> **Liever in de app zelf?** Klik bovenaan de documentatie op **Rondleiding door de app**, of op **Rondleiding** in het welkomstscherm. Coodoo licht dan elk onderdeel stap voor stap op. De rondleiding is vrijblijvend: Coodoo biedt hem één keer aan, en je kunt hem altijd overslaan of stoppen.

## De balk bovenin

Van links naar rechts:

| Onderdeel | Wat het doet |
|---|---|
| **Projectmenu** (naam van je repository) | Wisselen tussen je 3 **Recente projecten** en **Alle projecten**, **Project openen van GitHub…**, **Project sluiten** en **Verwijderen uit Coodoo…** |
| **Branch** | De branch waar je projectmap nu op staat, met ↑ (nog niet gepusht) en ↓ (nog binnen te halen) |
| **App starten** | Start je app; zie [Je app starten](Je-app-starten-(NL)) |
| **Verbruik** | Hoeveel van je Claude- en Codex-abonnement je gebruikt hebt; zie [Verbruik en limieten](Statistieken-en-verbruik-(NL)#verbruik-van-je-abonnementen) |
| **Status** | Wat de autopilot doet, bijvoorbeeld *Autopilot · Review*, en hoeveel doelen er wachten |
| **Afspeel-, pauze- en stopknop** | De autopilot bedienen; zie [Autopilot](De-autopilot-(NL)) |
| **Vraagteken** | Deze documentatie (ook met **F1**) |
| **Poppetje** | **Accounts**: inloggen bij Claude, Codex en GitHub |
| **Tandwiel** | **Instellingen**; zie [App-instellingen](App-instellingen-(NL)) |

## De stroken met knoppen

Links, rechts en linksonder staan knoppen die een venster openen. Sommige openen een paneel aan de zijkant, andere een volledige pagina als tabblad in het midden.

| Knop | Opent | Wat je er vindt |
|---|---|---|
| **Project** | paneel | De bestanden van je project. Klik op een bestand om het te lezen (alleen lezen: de agents doen het schrijfwerk) |
| **Doelen** | paneel | De wachtrij en de geschiedenis (nieuwe doelen maak je in de chat); zie [Doelen](Doelen-(NL)) |
| **GitHub** | pagina | Commit history, pull, merge, flow, GitHub Pages en instellingen; zie [GitHub](GitHub-pull,-merge-en-flow-(NL)) |
| **Release** | pagina | Een versie uitbrengen; zie [Release](Release-(NL)) |
| **Changelog** | pagina | Wat er per versie nieuw is voor je gebruikers, per taal; zie [Changelog](Changelog-(NL)) |
| **Projectkaart** | pagina | Een kaart van je code en de lessen van het team; zie [Projectkaart](Projectkaart-(NL)) |
| **Statistieken** | pagina | Tijd, tokens en kosten; zie [Statistieken](Statistieken-en-verbruik-(NL)) |
| **Documentatie** | pagina | Deze uitleg |
| **Run** | paneel onder | Live logboek van de agents |
| **App** | paneel onder | Je app starten en stoppen, met wat hij laat zien |
| **Wijzigingen** | paneel onder | Bestanden die gewijzigd maar nog niet gecommit zijn |
| **Chat** | paneel | Vragen stellen over je project; zie [Chat](Chat-(NL)) |
| **Team** | paneel | Agents, rollen en verbruik; zie [Het team](Het-team-(NL)) |
| **Autopilot-instellingen** | paneel | Fases, autonomie en versies; zie [Autopilot-instellingen](Autopilot-instellingen-(NL)) |
| **MCP** | paneel | Extra gereedschap voor de agents; zie [Plugins en MCP](Plugins-en-MCP-(NL)) |
| **Plugins** | paneel | Vaardigheden per agent; zie [Plugins en MCP](Plugins-en-MCP-(NL)) |
| **API-docs** | paneel | Welke API-docs dit project gebruikt; zie [API-docs](API-docs-(NL)) |
| **Benodigdheden** | paneel | Node.js, Python en Java; zie [Benodigdheden](Benodigdheden-(NL)) |
| **Projectkluis** | paneel | Versleutelde sleutels; zie [Projectkluis](Projectkluis-(NL)) |

Terwijl de autopilot werkt, krijgen **Doelen**, **Run** en **Team** een stipje.

### Knoppen verplaatsen

Vind je een venster handiger aan de andere kant? **Sleep** de knop naar links, rechts of onder. Of **rechtsklik** op de knop en kies **Verplaatsen naar…**. Met **Standaardindeling herstellen** zet je alles terug. Coodoo onthoudt je indeling en de breedte van de vensters.

## Het midden: tabbladen

Het tabblad **Autopilot** is het dashboard en staat er altijd. Pagina's (GitHub, Release, Projectkaart, Statistieken, Documentatie), bestanden en verschillen openen als extra tabblad. Sluit een tabblad met het kruisje of met een klik op het muiswiel.

### Het dashboard

- **Bovenaan**: het doel waar Coodoo aan werkt, met de voortgang (*3 van 5 taken · 60%*) en de fases.
- **Taken**: de taken van het doel en hun status (**Gepland**, **Wordt gebouwd**, **In review**, **Wordt verbeterd**, **Klaar**, **Mislukt**).
- **Laatste activiteit**: de belangrijkste meldingen.
- **Team**: een kaart per agent met wat hij doet.
- **Hierna**: de eerstvolgende doelen.
- **Veiligheid van je app** en **Beveiliging**: zie [Veiligheid](Veiligheid-(NL)).
- **Onderdelen**: de versienummers van je project.
- **Gedeelde kennis**: snelkoppelingen naar het onderzoek, het ontwerp, de techniek, het plan en de notities van het team.

Staat er nog niets in de wachtrij, dan toont het dashboard de stappen om te beginnen.

## De statusbalk onderin

Hier zie je de fase en de taak (*taak 2/5*), of er Dependabot-meldingen open staan, of er updates zijn, en de versie van Coodoo. Klik op de versie voor **Over Coodoo en updates**.

## Meerdere projecten

Elk venster heeft één project. Open je een tweede project in een nieuw venster, dan kunnen beide autopilots tegelijk werken. Op de Mac blijven de agents doorwerken als je het venster sluit.

## Toetsen

| Toets | Doet |
|---|---|
| **F1** | Documentatie openen |
| **Enter** | Versturen (chat, namen en sleutels) |
| **Shift + Enter** | Nieuwe regel in de chat |
| **Escape** | Venster of menu sluiten |
| **Alt + ↑ / ↓** | Doel of taak in de wachtrij verplaatsen |
