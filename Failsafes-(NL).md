De agents werken zelfstandig aan je code. Failsafes zijn harde grenzen die Coodoo altijd bewaakt, ongeacht wat een agent probeert of wat er in een doel staat. Ze staan altijd aan en kunnen niet uitgezet worden.

Je ziet ze bij **Instellingen → Failsafes**, onder **Altijd aan**.

## De regels

| Regel | Wat het betekent |
|---|---|
| **Nooit een repository verwijderen** | Coodoo kan geen repository verwijderen, archiveren, overdragen of openbaar maken, ook niet als een doel of jijzelf daarom vraagt. Een doel voor code in je app die met repositories of issues werkt (bijvoorbeeld een API die issues archiveert) mag gewoon |
| **Alleen vooraf toegestane GitHub-acties** | Lezen, een repository aanmaken, een pull request openen, bijwerken en mergen (alleen bij een beschermde branch of een stap in de [flow](GitHub-pull,-merge-en-flow-(NL))), op jouw verzoek Coodoo’s eigen flow-regels en flowbestand (`.coodoo/flow.json`, alleen op de eerste branch van de flow) op GitHub zetten, je website op [GitHub Pages](GitHub-pull,-merge-en-flow-(NL)#github-pages) aanzetten en bijwerken (alleen hoe hij gebouwd wordt en van welke branch, plus Coodoo’s eigen bouwbestand op de eerste branch), [Dependabot-meldingen en beveiligingsupdates aanzetten](Dashboard-(NL)) (nooit uitzetten), in je eigen privé-repository [coodoo-settings](App-instellingen-(NL)#op-al-je-computers) je instellingen, je [statistieken](Statistieken-en-verbruik-(NL)) en de versleutelde [gedeelde kluis](Projectkluis-(NL)#op-meer-computers) bijwerken (alleen Coodoo’s eigen bestanden, en aan de repository zelf alleen: weer privé maken) en vanaf de Release-pagina een release maken. Elke andere schrijfactie op GitHub wordt geweigerd. Een bestand dat al in een release staat, wordt nooit vervangen |
| **Nooit gepushte geschiedenis herschrijven** | Geen force-push en geen push die een branch of tag op GitHub verwijdert. Uitzonderingen: Coodoo ruimt zijn eigen `coodoo/`-branches op als ze volledig in een andere branch zitten, en jij kunt zelf een branch verwijderen op de GitHub-pagina. Main, master en de standaardbranch nooit |
| **Geen destructieve git-commando’s** | Nooit `git reset --hard`, `git clean`, `filter-branch`, `branch -D` of `tag -d`, en geen remotes verwijderen |
| **Geen massaverwijdering committen** | Verwijdert een agent veel bestanden tegelijk, dan zet Coodoo ze terug en stopt het doel, in plaats van de verwijdering te committen |
| **Agents kunnen niet bij je GitHub-login** | Claude Code en Codex krijgen geen token, geen git-inloggegevens en geen `gh`-login. Alleen Coodoo zelf praat met GitHub |
| **Agents kunnen niet bij Firebase of Google Cloud** | Ook als je zelf in een terminal bij Firebase of Google Cloud bent ingelogd, zien Claude Code en Codex die login niet. De Firebase-tool en `gcloud` zijn voor Claude Code uitgeschakeld. Coodoo’s eigen [Firebase-login](Instellingen-van-je-app-(NL)#firebase-koppelen) gaat nooit naar een agent |
| **Agents op de telefoon alleen in je app** | Agents bedienen standaard alleen de virtuele telefoon. Je eigen telefoon alleen als jij dat in het [Telefoon-paneel](Telefoon-(NL)#coodoo-kijkt-mee-op-de-telefoon) aanzet. Ook dan tikken ze alleen in de app die je bouwt, en een sleutel uit de kluis typen ze nooit |
| **In n8n niets weggooien of live zetten** | Via de [n8n-MCP-server](Plugins-en-MCP-(NL)#n8n-koppelen) bouwen, testen en wijzigen agents alleen workflows die jij in n8n voor MCP aanzet. Archiveren, verwijderen en een workflow of agent live zetten of stoppen doe je zelf in n8n |
| **Geen GitHub-workflows zonder jouw toestemming** | Maakt of wijzigt een agent een bestand in `.github/workflows` of `.github/actions`, dan zet Coodoo het terug en commit het niet; de rest van het werk wel. Wil je dat agents workflows maken, zet dan **Agents mogen GitHub-workflows maken** aan in de [Autopilot-instellingen](Autopilot-instellingen-(NL)) van het project |
| **Beheersleutels alleen als jij de app start** | Een sleutel met beheerrechten, zoals een Firebase-service-account, krijgt je app alleen als jij op **App starten** klikt. Als het team je app bekijkt, een opdracht draait of voor de telefoon bouwt, gaat hij niet mee |
| **Nooit een sleutel committen of pushen** | Staat er in een commit een sleutel uit de projectkluis, een MCP-geheim of je GitHub-token (ook versleuteld of gecodeerd), of een Firebase-config met sleutel of een privésleutel (zoals een service-account), dan commit en pusht Coodoo niets. Bij het doel zie je per regel het bestand, het regelnummer, de naam in de kluis en de regel met REDACTED. Is het geen sleutel, dan laat je die regels met **Toch doorgaan** door. Een korte waarde telt alleen als hij los staat: `max-uploads` is geen sleutel, ook niet als `uploads` in je kluis staat |
| **Kluiswaarden blijven in Coodoo** | Sleutels uit de [Projectkluis](Projectkluis-(NL)) komen nooit terug in een venster, een opdracht aan een agent of een logboek; waar ze zouden opduiken staat `REDACTED` |
| **Werk volgt de flow van het project** | Heeft een project een [flow](GitHub-pull,-merge-en-flow-(NL)), dan pusht Coodoo alleen naar de eerste branch. Een latere branch krijgt alleen werk van de branch ervoor (met **Promote**), of van de branch erna (met **Back-merge**) |
| **Bij Cloudflare alleen Coodoo’s eigen records** | Met je [Cloudflare-account](Je-app-starten-(NL)) maakt Coodoo alleen een tunnel per project, stelt die in en zet er een DNS-record voor neer. Verwijderen doet het alleen met DNS-records die het zelf maakte: met Coodoo’s label, in Coodoo’s eigen lijst en wijzend naar de tunnel van dat project. Je andere DNS-records en tunnels worden nooit aangeraakt |
| **Lokale map alleen naar de prullenbak** | Een project verwijderen haalt nooit iets van GitHub weg. De lokale map gaat alleen naar de prullenbak, en alleen als al het werk op GitHub staat |

Daarnaast werken de agents in een **afgeschermde omgeving**: ze mogen alleen schrijven in de map van je project. Dat zie je bij **Autopilot-instellingen → Afscherming**. Op Windows bestaat die afgeschermde omgeving voor de opdrachten van Claude Code niet (dat kan Claude Code daar niet); de andere grenzen en alle failsafes hierboven gelden er wel.

## Als een failsafe ingrijpt

- Je krijgt een melding **Coodoo-failsafe** met wat er tegengehouden is.
- De actie staat in de lijst **Tegengehouden acties** bij **Instellingen → Failsafes**.
- De agent krijgt te horen dat het niet mag en zoekt een andere weg.

> **Let op:** Een failsafe die vaak ingrijpt, kan betekenen dat een doel iets vraagt wat niet veilig kan. Lees dan het doel nog eens na.
