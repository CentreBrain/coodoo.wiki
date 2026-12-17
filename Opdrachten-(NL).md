Soms moet er in je project een opdracht draaien, zoals `npm run db:migrate` of `npm install`. Dat hoef je nooit zelf in een terminal te typen: Coodoo doet het voor je.

## Waar je ze ziet

Een opdracht verschijnt als kaart met een korte uitleg en de knop **Laat Coodoo dit doen**:

- in de [Chat](Chat-(NL)), als de agent voorstelt iets uit te voeren;
- bovenaan het venster [Doelen](Doelen-(NL)), bij **Coodoo heeft je nodig**, als het team na een doel iets voor je klaarzette (bijvoorbeeld nadat je een sleutel hebt ingevuld);
- in het venster [App](Je-app-starten-(NL)), als je app eenmalig iets nodig heeft voor de eerste start.

## Uitvoeren

1. Lees wat de opdracht doet. Bij `npm run …` zie je ook wat dat script uitvoert.
2. Klik op **Laat Coodoo dit doen**. Je ziet de uitvoer live; met **Stoppen** breek je hem af.
3. **Gelukt** of **Mislukt** verschijnt bovenaan de kaart. Mislukt het, klik dan op **Vraag wat er misging**: de chat krijgt de foutmelding mee en legt uit wat je kunt doen.

Coodoo gebruikt de Node, Python of Java die het voor dit project installeerde (zie [Benodigdheden](Benodigdheden-(NL))), en de sleutels uit [Instellingen van je app](Instellingen-van-je-app-(NL)).

## Meerdere opdrachten van het team

Wachten er twee of meer opdrachten bij **Coodoo heeft je nodig**, dan bekijkt een lichte agent ze eerst. Die leest alleen in je project en verandert niets.

- **Op volgorde, genummerd.** De opdrachten staan in de volgorde waarin ze moeten draaien, bijvoorbeeld eerst installeren en dan de database bijwerken. Bij elke opdracht staat in één zin waarom.
- **Alles uitvoeren** voert ze één voor één uit, in die volgorde. Mislukt er een, dan stopt Coodoo daar en zie je welke het was. De opdrachten daarna draaien dan niet.
- **Waarschijnlijk niet meer nodig.** Opdrachten die al gedaan zijn, dubbel zijn of door later werk overbodig werden, staan apart onderaan, met de reden. Ze verdwijnen pas als jij op **Overslaan** of **Allemaal overslaan** klikt: de agent kan zich vergissen. Zegt de agent niet duidelijk dat een opdracht overbodig is, dan blijft die bij de opdrachten die nodig zijn.
- Komt er een nieuwe opdracht bij, dan bekijkt Coodoo de lijst opnieuw. Met **Opnieuw bekijken** doe je dat zelf.

## Als het werk op een opdracht wacht

Het team geeft bij elke opdracht aan of het volgende werk erop moet wachten, zoals een database-migratie waar volgende doelen op bouwen. Bij zo'n opdracht staat **Werk wacht hierop**.

- De autopilot **pauzeert** dan na dat doel, en je krijgt een melding, ook op je telefoon met [Remote control](Remote-control-(NL)).
- Voer je de opdracht uit of klik je op **Niet nodig**, dan **gaat de autopilot vanzelf verder**.
- Wil je toch eerst verder zonder de opdracht, klik dan op **Starten**. De autopilot pauzeert pas weer bij een volgende opdracht waar het werk op wacht.

Andere opdrachten houden de autopilot niet op: die blijven klaarstaan tot jij tijd hebt.

## Wat Coodoo niet uitvoert

Coodoo controleert elke opdracht eerst. Het voert alleen ontwikkelgereedschap uit (zoals npm, npx, pnpm, yarn, pip, python of cargo) en weigert:

- meerdere opdrachten aan elkaar, of tekens als `|`, `;`, `>` en `$`;
- `sudo` en iets buiten je project;
- iets voor je hele computer installeren of instellen (`-g`, `yarn global`, `cargo install`, `go install`);
- publiceren of inloggen (`npm publish`, `npm login`);
- gereedschap dat nog niet in je project staat: `npx` haalt niets los van internet, en `npm init <naam>`, `create`, `dlx` en `go run <module>@<versie>` worden geweigerd;
- een pakket installeren vanaf een webadres, een git-repository of een ander register dan het gewone;
- code die direct op de opdrachtregel staat (`node -e`, `python -c`, `php -r`);
- een server of debugger die andere computers op je netwerk kunnen bereiken (`python -m http.server` zonder `--bind 127.0.0.1`).

Afkortingen tellen mee: `npm pub` is voor Coodoo hetzelfde als `npm publish`.

Wordt een opdracht geweigerd, dan zie je waarom. Er draait niets zonder dat jij klikt, en niet terwijl de autopilot aan het werk is.
