Binnen een doel houdt elke rol één gesprek: de ontwikkelaar gaat van plan naar taken naar verbeteringen en weet nog wat hij deed en waarom, en de reviewer weet wat hij al aanwees. Wordt dat gesprek te vol, dan vat de agent het samen (compacteren). Een nieuw doel begint met nieuwe gesprekken.

De rollen praten niet met elkaar. Daarom schrijft het team alles wat een ander nodig heeft op, in de map `.coodoo/` in je project. Zo leest de ontwikkelaar wat de onderzoeker vond, en weet de reviewer wat het plan was.

Op het dashboard staan bij **Gedeelde kennis** snelkoppelingen naar de belangrijkste bestanden.

## De bestanden

| Bestand | Wat erin staat |
|---|---|
| `research.md` | Het onderzoek van de onderzoeker |
| `design.md` en `design/` | Het ontwerp: schermen, teksten, iconen |
| `technical.md` | Het technisch ontwerp |
| `plan.json` | Het plan met de taken |
| `notes.md` | Overdrachtsnotities tussen de agents |
| `reviews/` | Het oordeel van de reviewer per taak |
| `security.json` | Wat de app doet dat zorg vraagt, de risico's en de veilige keuzes |
| `needs.json` | Welke programma's het werk nodig heeft |
| `run.json` | Hoe de app start |
| `run-check/` | Het rapport en de schermafbeeldingen van de app-controle |
| `next-goal.json` | Het idee voor het volgende doel (bij **Doorlopend werken**) |
| `commit-msg.txt` | De commitboodschap van de ontwikkelaar |
| `state.json` | De wachtrij en de geschiedenis van de doelen |
| `pause.json` | Een bewaarde pauze |
| `logs/` | Het logboek (`run.log`) en de gegevens voor de statistieken |
| `versions.json` | De versienummers van je onderdelen |

## Buiten git

Op `versions.json` na staat het teamgeheugen **niet in git**. Zo botsen branches er niet op en komt er geen werkmateriaal in je repository. De bestanden blijven gewoon op je computer staan.

## Wat elders bewaard wordt

Sommige dingen staan niet in je project maar in Coodoo's eigen map: de lessen en de [Projectkaart](Projectkaart-(NL)), de chatgesprekken, de geschiedenis van releases, het logboek van de [Failsafes](Failsafes-(NL)), de prijslijst voor de statistieken en de door Coodoo geïnstalleerde [Benodigdheden](Benodigdheden-(NL)).

> **Tip:** Je kunt de bestanden zelf lezen via het venster **Project**. Pas ze liever niet aan terwijl de autopilot werkt.
