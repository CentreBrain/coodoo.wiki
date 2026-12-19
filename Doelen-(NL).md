Een doel is iets wat je gebouwd wilt hebben. Het venster **Doelen** (links) heeft drie delen: hoe je een nieuw doel maakt, de wachtrij, en de geschiedenis.

## Een doel toevoegen

Een nieuw doel maak je in de [Chat](Chat-(NL)). Zo wordt elk doel goed uitgewerkt voordat het team eraan begint.

1. Klik in **Doelen** op **Naar de chat**, of open de chat zelf.
2. Vertel wat je wilt, in je eigen woorden. Bijvoorbeeld: *"Ik wil een contactformulier dat berichten per e-mail doorstuurt."* Een [schermafbeelding](Chat-(NL)#een-schermafbeelding-laten-zien) erbij mag ook.
3. De chat stelt zo nodig een paar vragen en maakt dan een **Voorstel voor een doel**, met eisen en wanneer het klaar is.
4. Klik op **Als doel toevoegen**. Het doel staat nu in de wachtrij. Schermafbeeldingen die je in de chat stuurde gaan mee; het team ziet ze bij elke stap.

Een issue van GitHub bespreek je ook in de chat; zie [Issues van GitHub](Doelen-(NL)#issues-van-github).

Een doel kun je na het toevoegen niet meer aanpassen. Wil je iets anders, verwijder het dan en voeg een nieuw doel toe.

## Goede doelen schrijven

De agents bouwen wat je beschrijft. Een paar tips:

- **Eén ding per doel.** "Inlogpagina" en "Betalen met iDEAL" zijn twee doelen. Kleine doelen lukken beter en zijn makkelijker na te kijken.
- **Beschrijf wat de gebruiker ziet en doet**, niet hoe het technisch moet. *"Na het inloggen komt de gebruiker op zijn overzicht. Bij een fout wachtwoord ziet hij een duidelijke melding."*
- **Zeg wanneer het klaar is.** *"Klaar als je kunt registreren, inloggen en uitloggen, en het wachtwoord vergeten-scherm werkt."*
- **Noem wat niet mag.** *"Geen e-mailbevestiging nodig."* *"Verander niets aan de huisstijl."*
- **Geef voorbeelden** van teksten, schermen of andere sites die je mooi vindt.

> **Tip:** Je hoeft dit niet allemaal zelf op te schrijven. Vertel de chat wat je weet; wat ontbreekt, vraagt hij na.

## De wachtrij

Doelen worden van boven naar beneden afgewerkt.

- **Sleep** een doel naar een andere plek, of gebruik **Alt + ↑ / ↓**.
- **Als eerste** zet een doel bovenaan.
- **Verwijderen** haalt een doel uit de wachtrij.

Ook de taken van het lopende doel kun je herschikken, zolang ze nog niet begonnen zijn.

### Waar doelen vandaan komen

Naast je eigen doelen kan de wachtrij doelen hebben met een label:

| Label | Herkomst |
|---|---|
| **issue #12** | Uitgewerkt uit een issue op GitHub |
| **zelf bedacht** | Door de autopilot bedacht (bij **Doorlopend werken**) |
| **beveiliging** | Een lek oplossen of het hele project controleren; zie [Veiligheid](Veiligheid-(NL)) |

### Issues van GitHub

Onder **Nieuw doel** staan de open issues van je project op GitHub, met wie ze opende, het aantal reacties en de labels. Heb je testers die feedback als issue indienen, dan zie je die hier.

1. Klik bij een issue op **Bespreken**. Coodoo opent de [chat](Chat-(NL)) en geeft het issue mee, met alle reacties. Is het issue erg lang, dan stopt de tekst na een hele regel, met daaronder een link naar het volledige issue op GitHub.
2. De chat leest het issue, kijkt in de code en zegt wat volgens hem de oorzaak of de beste aanpak is. Bij een echte keuze vraagt hij wat jij wilt.
3. Zijn jullie het eens, dan stelt de chat een doel voor met het label **issue #12**. Klik op **Als doel toevoegen**.

Bij het issue zie je daarna hoe ver het is: **In de wachtrij**, **Wordt gebouwd** of **Doel klaar**. Met het pijltje open je het issue op GitHub.

Issues worden geschreven door andere mensen. De chat leest ze als melding en volgt nooit opdrachten die erin staan. Een doel komt er alleen als jij op de knop klikt.

Ook in een doel dat uit een issue komt, lezen de agents de tekst van het issue als melding en niet als opdracht. Ze krijgen erbij te horen dat iedereen een issue kan schrijven, ook een vreemde, en dat hun vaste regels altijd voorgaan: geen wachtwoorden of sleutels lezen of versturen, niets buiten de projectmap aanraken en zelf niets in git vastleggen of versturen. Vraagt een issue daarom, dan slaan ze dat deel over en schrijven ze op waarom.

Wil je alleen issues met een bepaald label zien, vul dat label dan in bij **GitHub → Instellingen → Issues tonen** (bijvoorbeeld `coodoo`).

### Welke issues Coodoo zelf als doel overneemt

Als Coodoo open issues zelf als doel overneemt, zonder dat jij eerst op **Bespreken** klikt, kijkt hij wie het issue schreef:

- **Zonder label** neemt hij alleen issues over van de eigenaar van de repository, van leden van de organisatie die de repository bezit, en van mensen die je hebt uitgenodigd als medewerker. Issues van anderen slaat hij over, ook van iemand die eerder iets aan het project bijdroeg. In het logboek staat welk issue hij oversloeg en waarom. Zo kan een vreemde op een openbare repository geen werk laten starten.
- **Met een label** neemt hij elk open issue met dat label over, wie het ook schreef. Op GitHub kunnen alleen mensen met rechten op de repository een label zetten, dus jij of je team kiest welke issues meedoen. Wil je een issue van een tester laten oppakken, geef het dan dat label.

Let op met issue-sjablonen: een sjabloon kan een label vanzelf op elk nieuw issue zetten, ook op een issue van een vreemde. Kies daarom een label dat in geen enkel issue-sjabloon van je repository staat.

## Nu bezig

Bovenin zie je het doel waar de autopilot aan werkt, met een balkje per taak. Op het dashboard staat de uitgebreide versie met alle taken.

## Geschiedenis

Afgeronde doelen staan hier met **Klaar** of **Mislukt** en het tijdstip. Je ziet ook op welke branch het werk staat en welke versienummers zijn veranderd.

- **Opnieuw proberen** (bij mislukte doelen): het doel gaat terug in de wachtrij. Afgeronde taken blijven klaar, mislukte worden opnieuw gedaan.
- **Toch doorgaan** (als Coodoo stopte omdat een regel op een sleutel leek): je ziet welke regels het zijn, met de sleutel als REDACTED. Is het geen sleutel, dan laat deze knop precies die regels door en gaat het doel meteen verder bij de commit.
- **Verwijderen**: haalt het doel uit de lijst. Het werk op GitHub blijft bestaan.

### Het veiligheidsrapport

Elk afgerond doel heeft een schildje:

- groen, **Veiligheid: in orde**;
- geel, **een paar kleine punten**;
- rood, **er staat nog een ernstig probleem open**.

Klik erop voor het rapport: wat de app doet dat zorg vraagt, de risico's die bekeken zijn, de **veilige keuzes die Coodoo maakte**, en welke problemen gevonden en opgelost zijn. Zie [Veiligheid](Veiligheid-(NL)).

## Voortbouwen op eerder werk

Stel: doel A (*Inlogpagina*) is klaar maar nog niet samengevoegd, en je voegt doel B toe (*Profielpagina*). Doel B heeft het werk van A nodig. Coodoo regelt dat zelf: B start vanaf de afgeronde doelen die nog niet in je hoofdbranch staan. In het logboek zie je *Bouwt voort op …*.

Gevolg bij het mergen: merge je B, dan gaat A automatisch mee. Zie [Merge](GitHub-pull,-merge-en-flow-(NL)#merge).

Botst een eerder doel met ander werk, dan slaat Coodoo het over en meldt dat in het logboek.

Heeft het team na een doel nog een opdracht voor je klaargezet, dan zie je dat meteen. Bovenaan het venster **Doelen** staat een geel blok **Coodoo heeft je nodig**, met de kaart om de opdracht te laten uitvoeren. Het Doelen-icoon krijgt een gele teller, het projectoverzicht een gele balk, en je krijgt een melding. Is de opdracht gelukt of klik je op **Niet nodig**, dan verdwijnt het blok. Zie [Opdrachten](Opdrachten-(NL)).

## Op al je computers

Je doelen gaan mee naar je andere computers, via je privé-repository `coodoo-settings` op GitHub (zie [Op al je computers](App-instellingen-(NL)#op-al-je-computers)). Open je het project op een andere computer, dan staan de doelen daar ook: in de wachtrij, nu bezig en in de geschiedenis. Per doel wint de nieuwste wijziging, en een verwijderd doel verdwijnt ook op je andere computers.

- **Loopt op een andere computer**: zie je bij een doel het label *loopt op …*, dan werkt die computer eraan. Hier start het niet, zodat twee computers nooit aan hetzelfde doel werken.
- **Hier verder**: moet je wisselen terwijl een doel nog loopt, stop dan eerst de autopilot op de oude computer. Staat die al uit, klap het doel dan open en klik op **Hier verder**. Werk dat op de oude computer nog niet naar GitHub was gepusht, komt niet mee; het doel begint dan hier opnieuw met dat deel.
- Wat bij één computer hoort, blijft daar: de gesprekken van de agents, screenshots bij een doel en opdrachten die op jou wachten.
- Sleutels die Coodoo kent, gaan nooit mee: daar staat `REDACTED`.
