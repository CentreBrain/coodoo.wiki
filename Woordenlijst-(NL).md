De woorden die je in Coodoo tegenkomt, in gewone taal.

Coodoo gebruikt de echte Engelse woorden van GitHub, zodat je ze op GitHub zelf herkent. Staat een woord met een stippellijn eronder, beweeg er dan met je muis over of klik erop voor een korte uitleg. Onder **Instellingen → Algemeen → Uitleg bij GitHub-termen** kies je hoeveel uitleg je ziet: bij **Beginner** staat onder knoppen en tabbladen altijd een korte regel uitleg, bij **Gevorderd** alleen de term zelf.

Twee woorden heeft Coodoo zelf bedacht: **Promote** en **Back-merge**. Ze heten **Coodoo-woord**. Bij die woorden staat wat Coodoo er op GitHub voor doet.

## Commit

Een opgeslagen stap in de geschiedenis van je code, met een korte beschrijving van wat er veranderde. Je kunt altijd terugkijken wat er in een commit zat, en zo nodig teruggaan.

**Vergelijk het met:** een opslagpunt in een spel.

## Push

Je commits van deze computer naar GitHub sturen. Pas daarna staan ze ook online en kunnen anderen (en de autopilot op een andere computer) ze zien.

**Vergelijk het met:** foto's van je telefoon uploaden naar de cloud.

## Pull

Het nieuwste werk van GitHub naar deze computer halen. Doe dit voordat je verder werkt, zodat je niet op een oude versie bouwt.

**Vergelijk het met:** een gedeeld document verversen om de laatste versie te zien.

## Merge

Het werk van de ene branch in een andere branch zetten, zodat ze weer één geheel zijn. Botsen twee wijzigingen, dan ontstaat er een [conflict](Woordenlijst-(NL)#conflict).

**Vergelijk het met:** twee versies van een recept samenvoegen tot één recept met alle verbeteringen.

## Branch

Een aparte versie van je code, zodat werk in uitvoering je hoofdversie niet raakt. Is het werk klaar, dan merge je de branch terug.

**Vergelijk het met:** een kopie van een document waarin je vrij kunt proberen, terwijl het origineel heel blijft.

## Pull request

Een verzoek op GitHub om het werk van een branch in een andere branch te mergen. Zo kan het werk eerst bekeken en gecontroleerd worden, bijvoorbeeld door [checks](Woordenlijst-(NL)#checks).

**Vergelijk het met:** een voorstel dat je ter goedkeuring indient voordat het wordt doorgevoerd.

## Repository

Een project op GitHub, met alle code en de hele geschiedenis ervan. Vaak afgekort tot *repo*.

**Vergelijk het met:** een projectmap die ook elke eerdere versie bewaart.

## Fork

Een eigen kopie van de repository van iemand anders, onder je eigen GitHub-account. Je kunt daarin vrij werken zonder het origineel te raken.

**Vergelijk het met:** een recept uit een kookboek overschrijven in je eigen schrift om het aan te passen.

## Tag

Een vast label op één commit, meestal een versienummer zoals `v1.2.0`. Een tag verschuift niet meer.

**Vergelijk het met:** een bladwijzer met een naam erop in een boek.

## Release

Een uitgebrachte versie van je app op GitHub, met een tag, een beschrijving en eventueel bestanden om te downloaden. Zie ook [Release](Release-(NL)).

**Vergelijk het met:** een nieuwe druk van een boek die in de winkel komt te liggen.

## GitHub Pages

Een gratis dienst van GitHub die een website rechtstreeks vanuit je repository online zet.

**Vergelijk het met:** een etalage: wat je in de repository klaarzet, is voor iedereen te zien.

## Uncommitted changes

Wijzigingen in je bestanden die nog niet in een commit zijn opgeslagen. Ze staan alleen op deze computer.

**Vergelijk het met:** voortgang in een spel na je laatste opslagpunt: nog niet bewaard.

## Behind / Ahead

Hoeveel commits een branch achterloopt (*behind*) of voorloopt (*ahead*) op een andere branch of op GitHub. Loop je achter, dan doe je een pull; loop je voor, dan een push.

**Vergelijk het met:** twee mensen die hetzelfde boek lezen: de een is een paar hoofdstukken verder dan de ander.

## Conflict

Twee wijzigingen raken dezelfde regels en git weet niet welke het moet houden, dus iemand moet kiezen. Coodoo helpt je daarbij.

**Vergelijk het met:** twee mensen die tegelijk dezelfde zin in een document elk anders herschrijven.

## Protected branch

Een branch waar GitHub regels voor bewaakt, bijvoorbeeld dat werk er alleen via een pull request in mag, of pas als de checks goed zijn.

**Vergelijk het met:** een kluis waar je alleen met toestemming iets in mag leggen.

## Checks

Automatische controles op GitHub, zoals tests en een build, die bij een commit of pull request draaien. Groen betekent dat alles goed ging.

**Vergelijk het met:** de APK van een auto: pas als alles goed is, mag hij de weg op.

## Promote

*Coodoo-woord.* Het werk van een branch één stap verder zetten, naar de volgende branch in de flow van je project (bijvoorbeeld van development naar main). Heette eerder *Doorzetten*.

**Op GitHub:** Coodoo maakt een pull request naar de volgende branch en merget die.

**Vergelijk het met:** een conceptversie die na goedkeuring de officiële versie wordt.

## Back-merge

*Coodoo-woord.* Werk dat al op een latere branch in de flow staat, maar nog niet op de branch ervoor, terugzetten naar die eerdere branch. Heette eerder *Terughalen*.

**Op GitHub:** Coodoo maakt een pull request van de latere branch naar de branch ervoor en merget die.

**Vergelijk het met:** een verbetering die meteen in de gedrukte versie is gemaakt en die je daarna ook in het concept overneemt.

## Andere woorden

| Woord | Betekenis |
|---|---|
| **Agent** | Een AI die zelfstandig werk doet. In Coodoo: Claude Code en Codex |
| **API** | Een manier waarop programma's met elkaar praten |
| **Autopilot** | Het deel van Coodoo dat de doelen zelfstandig laat afwerken |
| **Build** | Je code omzetten in een werkend programma |
| **Changelog** | Een lijst van wat er per versie veranderde (`CHANGELOG.md`) |
| **CLI** | Een programma dat je via de opdrachtregel gebruikt, zoals Claude Code en Codex |
| **Compacteren** | Een agent vat zijn gesprek samen als zijn geheugen vol raakt |
| **Contextvenster** | Hoeveel tekst een agent tegelijk kan overzien |
| **Dependabot** | Dienst van GitHub die meldt als onderdelen van je project bekende lekken hebben |
| **Doel** | Iets wat je gebouwd wilt hebben; wordt opgedeeld in taken |
| **`.env`** | Bestand met geheime instellingen van je app, zoals wachtwoorden en sleutels. Hoort nooit in git |
| **Failsafe** | Een vaste veiligheidsregel die Coodoo altijd bewaakt |
| **Flow** | De vaste volgorde van branches die werk aflegt naar je live versie, bijvoorbeeld development → main |
| **git** | Het systeem dat de geschiedenis van je code bijhoudt |
| **GitHub** | De website waar je code online staat |
| **Issue** | Een melding of wens op GitHub; kan een doel worden |
| **Kluis** | Zie Projectkluis |
| **MCP** | Standaard om een agent extra gereedschap te geven |
| **Plugin** | Een pakketje met extra vaardigheden voor een agent |
| **Projectkaart** | Een kaart van je code, voor jou en de agents |
| **Projectkluis** | Versleutelde opslag voor sleutels die Coodoo nodig heeft |
| **Review** | Het nakijken van werk door een andere agent |
| **Semgrep** | Een scanner die code doorzoekt op bekende foute patronen |
| **Taak** | Een stap uit het plan van een doel |
| **Teamgeheugen** | De notities van het team in de map `.coodoo/` |
| **Token** | (1) Een stukje tekst waarin AI rekent: verbruik wordt in tokens gemeten. (2) Een sleutel om ergens toegang toe te geven, zoals je GitHub-token |
| **Wachtrij** | De doelen die nog gedaan moeten worden, op volgorde |
