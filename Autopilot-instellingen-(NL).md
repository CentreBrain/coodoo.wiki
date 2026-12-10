Hoe de autopilot werkt, stel je per project in. Open het venster **Autopilot-instellingen** (rechts). Wijzigingen gelden meteen.

## Fases per doel

| Instelling | Standaard | Wat het doet |
|---|---|---|
| **Research vooraf** | aan | De onderzoeker bekijkt eerst de codebase en het web |
| **Design vooraf** | aan | De ontwerper maakt eerst een UI/UX-ontwerp en iconen (geen techniek) |
| **Plannen vooraf** | aan | De ontwikkelaar maakt eerst een technisch ontwerp en deelt het doel op in taken. Uit: hij begint direct aan het hele doel in één keer. Sneller bij kleine doelen, maar zonder plan krijg je ook geen veiligheidsanalyse vooraf |
| **Projectkaart gebruiken** | aan | De agents krijgen de [Projectkaart](Projectkaart-(NL)) als gereedschap |
| **Flows bijhouden** | aan | Na een doel werkt een agent de [flows](Projectkaart-(NL)#tabblad-flows) bij waarvan de code veranderde. Dat kost tokens; zonder flows gebeurt er niets |
| **Agent kiest de stappen** | aan | Slaat research en design over als een doel ze niet nodig heeft. Een fase die je uitzette, gaat nooit aan |
| **App starten en bekijken** | aan | Na elke taak opent Coodoo de app en kijkt of hij werkt; zie [App starten en bekijken](App-starten-en-bekijken-(NL)) |
| **Code review per taak** | aan | De reviewer keurt elke taak goed of af |
| **Verbeterrondes** | 2 | Hoe vaak de ontwikkelaar mag verbeteren na een afkeuring (0 tot 5). Daarna gaat de taak door met de open punten erbij |

> **Tip:** Zet review niet uit om tijd te winnen. De review vangt de meeste fouten, ook beveiligingsproblemen. Zonder review kijken alleen Coodoo's scanners nog mee.

## Autonomie

| Instelling | Standaard | Wat het doet |
|---|---|---|
| **Doorlopend werken** | uit | Is de wachtrij leeg, dan bedenkt het team zelf een nieuw doel |
| **GitHub-workflows bij mergen** | uit | Uit: Coodoo merget meteen, zonder te wachten op checks, en zet `[skip ci]` in de merge, zodat GitHub niets opnieuw bouwt of test. Dat geldt ook voor deploys: zet het aan bij een project dat bij een merge live moet gaan. Een website die Coodoo op GitHub Pages zet, wordt altijd gebouwd. Checks die GitHub verplicht stelt, wachten altijd |
| **Opnieuw testen bij mergen** | uit | Uit: bij een merge bouwt en test Coodoo niet alles opnieuw, want elk doel is al getest op zijn eigen branch. Alleen als er bij het samenvoegen conflicten opgelost moesten worden, test hij wel. Aan: Coodoo bouwt en test altijd het geheel, en start de app als **App starten en bekijken** aan staat |
| **Agents mogen GitHub-workflows maken** | uit | Uit: maakt een agent een GitHub-workflow (bijvoorbeeld een build of deploy in `.github/workflows`), dan zet Coodoo die terug. Zet het alleen aan als je dat echt wilt |
| **Beveiliging eerst** | aan | Kritieke en hoge lekken die Dependabot meldt, worden eerst opgelost |
| **Hele project controleren** | Elke week | Hoe vaak het hele project op veiligheid gecontroleerd wordt: **Elke dag**, **Elke week**, **Elke maand** of **Alleen als ik erom vraag**; zie [Veiligheid](Veiligheid-(NL)#het-hele-project-controleren) |
| **Terugvallen** | aan | Lukt het een agent niet, of ontbreekt hij, dan neemt de andere het over |

## Versies

| Instelling | Standaard | Wat het doet |
|---|---|---|
| **Versienummers bijhouden** | aan | Na elk doel per onderdeel het versienummer en de changelog bijwerken; zie [Release](Release-(NL)#versienummers) |

## Afscherming

Hier zie je de map waarin de agents mogen schrijven. Daarbuiten kunnen ze niets aanpassen. Met **Toon map** open je hem.

## Elders in de app

Een paar projectinstellingen staan op een andere plek, omdat ze daar beter passen:

| Instelling | Waar |
|---|---|
| **Eigen branch per doel** en **Issues tonen** | **GitHub → Instellingen** |
| De standaardbranch (**Maak standaard**) | **GitHub → Instellingen → Branches** |
| Wie welke rol heeft | Venster **Team** |
| **Startopdracht** | Venster **App** |
| Plugins en MCP-servers | Vensters **Plugins** en **MCP** |
| Release-instellingen | Pagina **Release** |
