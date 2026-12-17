Op de pagina **GitHub** (knop links) beheer je alles rond je code op GitHub. De pagina heeft vijf tabbladen: **Overzicht**, **Changes**, **Branches**, **Issues** en **GitHub Pages**. De instellingen voor GitHub open je met het tandwieltje rechtsboven. De tabbladen en knoppen gebruiken de Engelse woorden die je ook op GitHub zelf tegenkomt. Klik op zo'n woord voor uitleg, of zoek het op in de [woordenlijst](Woordenlijst-(NL)). Bij **Uitleg bij GitHub-termen** in de instellingen kies je **Beginner** (een korte regel onder elke knop) of **Gevorderd** (alleen het woord; de uitleg verschijnt als je de muis erop houdt).

## Hoe Coodoo met branches werkt

Een **branch** is een aparte versie van je code. Je hoofdbranch (meestal `main`) is de versie die "af" is. Coodoo laat elk doel werken op een eigen branch, zoals `coodoo/inlogpagina-a1b2c3d4`. Zo blijft `main` schoon tot jij besluit dat het werk erin mag.

- Elke taak wordt gecommit en meteen gepusht, zodat niets verloren gaat.
- Wil je liever dat Coodoo direct op je hoofdbranch werkt, zet dan **Eigen branch per doel** uit in de instellingen (tandwieltje).

## Overzicht

Hier zie je in één keer waar alles staat, en wat je nu kunt doen.

- **De flowbalk** bovenaan: deze computer, en daarna elke branch van je [flow](GitHub-pull,-merge-en-flow-(NL)#flow), zoals development en main. Per stap zie je de stand: **Bij**, **3 commits wachten**, een open pull request, of werk dat buiten de flow om ging. De branch waar je projectmap op staat, heeft een blauwe rand.
- **Volgende stap**: het belangrijkste wat er te doen is, met één knop. Bijvoorbeeld **Pull** als GitHub nieuwer werk heeft, **Commit & push** voor je eigen wijzigingen, of **Promote naar main** als er werk klaarstaat. Is er niets te doen, dan staat er **Alles is bij**.
- **Recente commits**: de laatste commits met hun volledige omschrijving. Merges zijn standaard verborgen; zet **Merges tonen** aan om ze te zien. Klik op een commit om te zien wat er veranderde.

## Changes

Alles tussen deze computer en GitHub.

- **Uncommitted changes**: bestanden die gewijzigd maar nog niet gecommit zijn. Klik op een bestand om het verschil te zien. De autopilot commit zijn eigen werk zelf; hier staat wat jij zelf veranderde.
Namen met accenten, spaties of aanhalingstekens staan in die lijst precies zoals in je projectmap, bijvoorbeeld `café.txt`. Een hernoemd bestand staat er één keer, met de nieuwe naam; wijs het aan om `oude naam → nieuwe naam` te zien. Bij een nieuw bestand zie je de hele inhoud als toegevoegd.

### Commit & push

Heb je zelf iets veranderd, bijvoorbeeld met `npm update` in de [terminal](Terminal-en-servers-(NL))? Dan staat onder **Uncommitted changes** het blok **Commit & push**. Coodoo stelt een omschrijving voor (zoals *chore: packages bijgewerkt*); pas die aan als je wilt en klik op **Commit & push**. Coodoo controleert eerst of er geen sleutels in staan, net als bij zijn eigen commits.

- Sta je op de eerste branch van je [flow](GitHub-pull,-merge-en-flow-(NL)#flow) (of heb je geen flow), dan komt de commit op die branch.
- Sta je op een latere branch, zoals main? Daar mag in je flow niets direct op. Coodoo zet je wijzigingen dan op de eerste branch (bijvoorbeeld development) en zet je projectmap daarop. Breng ze daarna met **Promote** op het tabblad **Branches** verder; daarbij maakt Coodoo zo nodig de pull request.
- Passen je wijzigingen niet op die branch, omdat daar hetzelfde stuk ook veranderd is? Dan verandert er niets, en zegt Coodoo wat je kunt doen.

### Pull

Werk je op meer computers, bijvoorbeeld een pc thuis en een laptop? Dan haal je met **Pull** het werk van je andere computer binnen, zonder dat je werk op deze computer wordt overschreven. Ook de melding *achter* bovenaan de pagina en de **Volgende stap** op **Overzicht** brengen je hier.

1. **Wat is er nieuw.** Coodoo kijkt op GitHub en zet naast elkaar wat er nieuw is op GitHub en wat er alleen op deze computer staat. Is in hetzelfde bestand op beide computers gewerkt, dan zie je dat meteen.
2. **Agent kijkt het na.** Een agent leest beide kanten en vertelt in gewone taal wat er binnenkomt, wat er alleen hier staat en of dat botst: **Veilig**, **Kleine kans op botsing** of **Let op**. Hij verandert niets.
3. **Pull.** Coodoo bewaart eerst je werk op deze computer en zet het op een reservebranch (`coodoo-reserve/…`, alleen op deze computer). Daarna komt de nieuwste versie erbij. Is in dezelfde regels gewerkt, dan voegt een agent beide versies samen. Vink **Daarna ook naar GitHub pushen** aan, dan krijgt je andere computer jouw werk van hier ook.

Coodoo gooit nooit werk weg: geen overschrijven, geen forceren. Lukt het samenvoegen niet, dan zet hij alles terug zoals het was na het bewaren, en de reservebranch blijft staan. Veranderde er tijdens het samenvoegen nog iets in de map, dan staat dat apart bij [Bewaarde wijzigingen](GitHub-pull,-merge-en-flow-(NL)#bewaarde-wijzigingen).

Wat Coodoo niet zelf samenvoegt:

- **Een afbeelding of ander bestand dat geen tekst is**, veranderd op beide computers. Dan stopt Coodoo met een melding die het bestand noemt, en is er niets veranderd. Kies zelf welke versie blijft: zet die in de map, commit hem en doe daarna opnieuw **Pull**. De versie van je andere computer haal je van GitHub, je eigen versie staat ook op de reservebranch.
- **Een bestand dat op de ene computer is verwijderd en op de andere veranderd.** Dan blijft de veranderde versie staan, zodat er geen werk verdwijnt. Na de pull zie je welke bestanden dat zijn. Wil je ze toch kwijt, verwijder ze dan zelf.
- **Een bestand dat git hier negeert** (bijvoorbeeld een eigen `.env` met sleutels) terwijl GitHub nu ook zo'n bestand heeft. Git zou je eigen versie dan zonder vragen overschrijven, dus Coodoo stopt en noemt het bestand. Zet je eigen versie ergens anders neer en probeer het opnieuw.

Lukt het samenvoegen wel maar het pushen niet (je token mag niet pushen, de branch is beschermd, of GitHub kreeg intussen iets nieuws), dan blijft het samengevoegde werk hier staan. Je ziet waarom het pushen niet lukte; push daarna opnieuw.

Pull start niet zolang de autopilot werkt of op pauze staat: een gepauzeerde autopilot kan vanzelf verdergaan (na de slaapstand, of als de opdrachten waar hij op wachtte klaar zijn) en zou dan midden in het samenvoegen committen. Klik eerst op **Stop**. Zolang Coodoo de nieuwste versie ophaalt, wachten ook de autopilot, van branch wisselen, eigen wijzigingen committen, mergen en een release.

> **Tip:** begin op een computer altijd met **Pull**, en sluit af met **Push**. Dan werk je nooit op een oude versie.

## Branches

Je flow, werk verplaatsen tussen branches, en het beheer van je branches. Bovenaan kies je een van drie pagina's: **Merge** (werk naar een branch brengen), **Flow** (de weg naar je live versie) en **Branches** (je branches beheren). Coodoo onthoudt per project welke je het laatst open had.

### Flow

Een flow is de weg die werk aflegt naar je live versie, bijvoorbeeld `development → staging → main`. Zo komt er niets op `main` dat niet eerst op `staging` stond.

#### Een flow kiezen

Open het tabblad **Branches**, kies bovenaan **Flow** en kies een sjabloon:

| Sjabloon | Rij |
|---|---|
| **Eenvoudig** | alles direct op `main` (zonder flow) |
| **Met testbranch** | `development → main` |
| **Drie stappen** | `development → staging → main` |

Of kies **Eigen flow maken** en zet zelf branches in volgorde. Klik op **Flow opslaan**. Branches die nog niet op GitHub staan, maakt Coodoo aan vanaf de branch verderop (meestal `main`).

#### Wat er dan verandert

- De autopilot werkt altijd op de **eerste** branch.
- Werk komt op de volgende branch met **Promote naar …**. Je ziet eerst welke commits wachten. Een stap overslaan kan niet.
- **Merge** en **Pull** bieden alleen de eerste branch aan.
- Staat er werk op een latere branch dat nog niet op de branch ervoor staat (bijvoorbeeld rechtstreeks op `main` gezet)? Haal het terug met **Back-merge van …** bij die eerdere branch.
- Een vaste [failsafe](Failsafes-(NL)) zorgt dat Coodoo nooit buiten de flow om naar een latere branch pusht.

#### De regels van GitHub

Per branch zie je de regels die op GitHub gelden, in gewone taal: alleen via een pull request, goedkeuringen, checks die moeten slagen, en meer. Coodoo houdt er bij Promote en Back-merge rekening mee:

- Is het een gewone stap vooruit en vraagt GitHub niets extra, dan zet Coodoo het werk direct door.
- Anders opent Coodoo een pull request vanaf de branch ervoor en merget die zodra GitHub het toestaat.
- Moet iemand anders goedkeuren, dan blijft de pull request open en zie je waarop hij wacht. Klik daarna opnieuw op **Promote**.
- Hebben beide branches dezelfde regels veranderd, dan zegt Coodoo dat en verandert niets. Los zo'n conflict bij een Back-merge niet op in de pull request op GitHub: dan komt werk van de eerdere branch op de latere. Vraag de agent om hulp.
- Heeft de volgende branch commits die de branch ervoor niet heeft (een hotfix rechtstreeks op `main`), dan zet Promote daar niets overheen. Je ziet hoeveel het er zijn; doe eerst een **Back-merge** en klik daarna opnieuw op **Promote**.
- Klik je op **Stop**, dan zet Coodoo daarna niets meer op GitHub. Staat er al een pull request open, dan blijft die open en geeft de melding de link.
- Coodoo gebruikt alleen een pull request vanaf een branch van je eigen repository. Een pull request uit een fork van iemand anders, met dezelfde branchnaam, merget hij nooit.

Mag je token de regels van een branch niet lezen, dan staat er **Coodoo kan de regels van deze branch niet lezen met je token**. Dat betekent niet dat er geen regels zijn: Coodoo weet het alleen niet.

#### Flow op GitHub

Bij **Flow opslaan** zet Coodoo de flow ook als regels op GitHub. Latere branches veranderen dan alleen via een pull request, en geen branch van de flow kan verwijderd of geforceerd overschreven worden. Dat geldt ook voor wie buiten Coodoo werkt.

Daarvoor heeft je token de permissie **Administration (lezen en schrijven)** nodig; een nieuw token van Coodoo heeft die al. Mist hij, dan werkt de flow gewoon in Coodoo en zie je **Nog niet op GitHub**. Pas je token dan één keer aan op GitHub en klik op **Regels op GitHub zetten**.

#### Op meer computers

De flow staat op GitHub, zodat al je computers dezelfde flow hebben. Bij **Opslaan** zet Coodoo hem als `.coodoo/flow.json` op de eerste branch, en als regels in de instellingen van de repository. Open je het project op een andere computer, dan leest Coodoo de flow van GitHub: uit de regels, en de volgorde uit het bestand. Heb je de flow ergens anders veranderd, dan neemt Coodoo die nieuwe flow vanzelf over. Is de flow op GitHub kapot of staat er een ongeldige branchnaam in, dan houdt Coodoo de flow van deze computer.

### Merge

Hier zet je klaar werk in een branch naar keuze, meestal `main`. Drie stappen:

#### 1. Waar naartoe

Kies **Naar welke branch moet het werk?** Je standaardbranch staat al geselecteerd.

#### 2. Welk werk

Je ziet de afgeronde doelen die nog niet in die branch staan. Vink aan wat mee moet.

- Bouwt een doel voort op een ander doel, dan gaat dat andere doel automatisch mee (*Bouwt voort op …; die gaan mee*). Vink je een fundament uit, dan gaan de doelen die erop bouwen ook uit.
- Staat er in het gekozen werk nog een **kritiek beveiligingsprobleem** open, dan zie je een waarschuwing. Het beste is om dat eerst te laten oplossen. Wil je toch door, vink dan **Ik begrijp het risico en wil het toch mergen** aan.

#### 3. Mergen

Klik op **Merge in main**. Coodoo:

1. **Mergen**: voegt de branches samen in je projectmap, op een losse kopie van de nieuwste versie van de branch. Je eigen branches veranderen daarbij niet. Niet-gecommitte wijzigingen zet Coodoo eerst opzij. Botsen er wijzigingen, dan lost de ontwikkelaar dat op. Is een bestand aan de ene kant verwijderd en aan de andere kant veranderd, dan blijft de veranderde versie en zie je dat in het log. Is een afbeelding of ander binair bestand aan beide kanten veranderd, dan stopt het mergen: kies dan zelf welke versie blijft. Lukt het samenvoegen niet, dan verandert er niets en staat het werk nog op zijn branch.
2. **Testen en nakijken**: laat de beveiligingsscanners lopen. Moesten er conflicten opgelost worden, of staat **Opnieuw testen bij mergen** aan, dan bouwt en test hij ook het geheel en start hij de app. Is er iets kapot, dan wordt het gerepareerd. Moest er iets opgelost of gerepareerd worden, dan volgt een review van het geheel.
3. **Naar GitHub**: werkt de versienummers bij en pusht. Is de branch beschermd op GitHub, dan opent Coodoo een pull request en merget die zelf. Hij wacht alleen op controles die GitHub verplicht stelt, tenzij **GitHub-workflows bij mergen** aan staat.
4. **Opruimen**: zet de versielabels (tags) en verwijdert de branches van de samengevoegde doelen.

Na afloop staat je projectmap altijd weer op een branch. Is het werk op GitHub gekomen, dan staat hij op de branch waar het werk naartoe ging, met dat werk erin. Mislukte het of stopte je, dan staat hij weer op de branch waar je stond. Je niet-gecommitte wijzigingen komen terug in de map. Zou dat botsen met het samengevoegde werk, dan laat Coodoo ze opzij staan en zegt het log: *Je niet-gecommitte wijzigingen van … staan bij GitHub → Branches → Bewaarde wijzigingen (…)*. Daar zet je ze terug met één klik, zie [Bewaarde wijzigingen](GitHub-pull,-merge-en-flow-(NL)#bewaarde-wijzigingen) en [Je wijzigingen zijn opzij gezet](Problemen-oplossen-(NL)#je-wijzigingen-zijn-opzij-gezet).

Stond je projectmap los op een commit die op geen enkele branch staat, dan begint de merge niet: die commit zou anders kwijtraken. Zet hem eerst op een branch.

Het log zegt alleen dat de branch op GitHub niet veranderd is als dat ook zo is. Ging er pas na het pushen iets mis, bijvoorbeeld bij het opruimen, dan zie je *Het werk staat in … op GitHub, maar daarna ging iets mis*. Blijft een pull request open omdat je stopte of omdat er iets misging, dan staat de link in het log.

Een merge kan niet starten terwijl de autopilot gepauzeerd is: wacht tot hij klaar is of stop hem.

> **Tip:** Oude werkbranches die al volledig ergens in zitten, ruim je op met **Opruimen**.

### Branches beheren

- **Nieuwe branch**: kies **Vanaf** welke branch, geef een naam en klik op **Aanmaken op GitHub**.
- **Overschakelen**: zet je projectmap op een andere branch. Niet-gecommitte wijzigingen worden eerst opzij gezet, zie [Bewaarde wijzigingen](GitHub-pull,-merge-en-flow-(NL)#bewaarde-wijzigingen).
- **Maak standaard**: de branch waar Coodoo het werk vanaf start en naartoe brengt.
- **Verwijderen van GitHub**: verwijdert een branch. Coodoo kijkt eerst of er commits zijn die alleen op die branch staan en verloren zouden gaan, en laat ze zien. Je moet dan bewust kiezen voor **Toch verwijderen**.

**Toch verwijderen** geldt alleen voor precies de commits die je zag. Heeft iemand intussen iets nieuws op die branch gezet, dan verwijdert Coodoo niets en vraagt je de lijst te verversen. De kopie op deze computer blijft staan.

Deze branches kun je nooit verwijderen, ook niet als je de naam met andere hoofdletters schrijft (`Main`, `Coodoo/…`):

- `main` en `master`
- de standaardbranch van je repository en die van Coodoo
- de branch waar je projectmap op staat
- de branch waar releases vanaf komen
- een branch waar een doel in de wachtrij of aan het werk op bouwt
- branches van doelen (`coodoo/…`): die ruimt Coodoo zelf op als al het werk in de doelbranch staat
- `coodoo-vault`, de branch van de gedeelde kluis

Bij **Nieuwe branch** weigert Coodoo deze namen:

- een lege naam
- een naam die met `coodoo/` begint, of `coodoo-vault`
- een naam die met `-` begint, `HEAD`, of een naam met spaties
- een naam die git niet toestaat, zoals met `..`, `~`, `^`, `:`, `?` of `*`, of die eindigt op `/` of `.lock`
- een naam die al bestaat, ook als alleen de hoofdletters verschillen: op Windows en Mac botsen `Test` en `test` in je projectmap

### Bewaarde wijzigingen

Coodoo zet niet-gecommitte wijzigingen opzij als je overschakelt naar een andere branch, als je merget en ze daarna niet zonder botsing terug kunnen, als de autopilot een doel start, en als Pull mislukt. In git heet dat git stash. Je vindt ze onder de lijst met branches, op de kaart **Bewaarde wijzigingen** (tabblad **Branches**, pagina **Branches**). Staat er iets, dan zie je het aantal ook op de knop **Branches** bovenaan.

Per bewaarde wijziging zie je:

- waarom ze opzij is gezet: bij overschakelen naar een branch, tijdens een merge, toen de autopilot een doel startte, toen ophalen van GitHub mislukte, of **Zelf bewaard**
- wanneer, bijvoorbeeld *vandaag 14:32 · 3 uur geleden*
- van welke branch ze komt, en of dat je huidige branch is
- welke bestanden erin zitten; bestanden die nog niet in git stonden, hebben het label **nieuw**
- wat er in een bestand veranderd is: klik op het bestand om het open te klappen. Groen is toegevoegd, rood is verwijderd. Afbeeldingen en heel grote bestanden toont Coodoo niet; dan staat er een korte zin. Een lang verschil wordt ingekort.
- per bestand **al verwerkt** of **nog niet verwerkt**: of dat bestand nu al zo in je huidige branch staat

**Al verwerkt**: staat dit label bij een bewaarde wijziging, dan staat alles eruit al in je huidige branch, bijvoorbeeld nadat de Chat ze verwerkt heeft. Terugzetten is dan niet nodig; in plaats van de knoppen staat er een zin die dat zegt. Coodoo gooit ze niet weg: ze blijven in de lijst staan en je kunt de bestanden nog steeds openklappen. Kan Coodoo het niet zeker zien, dan staat er geen label.

Terugzetten:

- **Terugzetten** zet de wijzigingen terug in je projectmap. Coodoo kijkt eerst of een van de bestanden nu open staat of sinds toen op de branch veranderde. Is dat zo, dan raakt hij niets aan (zie hieronder).
- **Naar {branch} en terugzetten** zie je als de wijzigingen van een andere branch komen. Coodoo zet je projectmap eerst op die branch en zet ze daarna terug. Wat je op dat moment open had, zet hij eerst opzij; dat verschijnt als nieuwe regel in de lijst.
- **Hier terugzetten** zet ze terug op de branch waar je nu staat. Bestaat de oude branch niet meer, dan is dit de enige knop.

Botst het, dan zie je een geel blok met de bestanden die intussen ook veranderd zijn. Er is dan niets aangeraakt. Met **Samenvoegen met de Chat** zet Coodoo een vraag klaar in de [Chat](Chat-(NL)), die een doel voorstelt om de wijzigingen met de hand in de huidige versie te verwerken. Jij verstuurt die vraag zelf.

Coodoo gooit bewaarde wijzigingen nooit weg. Een regel verdwijnt alleen als het terugzetten helemaal gelukt is. Mislukt het halverwege, dan blijven de bewaarde wijzigingen staan en blijven er geen bestanden met botsende regels achter in je projectmap. Terugzetten kan niet terwijl de autopilot werkt of Coodoo de nieuwste versie ophaalt.

## Issues

Op het tabblad **Issues** staan de open issues van je repository op GitHub, bijvoorbeeld meldingen van je testers. Klik bij een issue op **Bespreken**: de chat leest het issue met de reacties en bedenkt samen met jou een aanpak. Daarna maakt de chat er een doel van. Dezelfde lijst staat ook in het paneel **Doelen**. Zie [Doelen](Doelen-(NL)#issues-van-github).

Neemt Coodoo issues zelf als doel over, dan doet hij dat zonder label alleen voor issues van de eigenaar, organisatieleden en uitgenodigde medewerkers. Met een label bij **Issues tonen** doet elk issue met dat label mee. Kies een label dat in geen issue-sjabloon staat. Zie [Welke issues Coodoo zelf als doel overneemt](Doelen-(NL)#welke-issues-coodoo-zelf-als-doel-overneemt).

## GitHub Pages

Op het tabblad **GitHub Pages** zet je je project gratis online als website. De website komt altijd van de laatste branch van je [flow](GitHub-pull,-merge-en-flow-(NL)#flow), je live versie.

### Kan mijn project een website worden?

Coodoo kijkt naar je project en zegt het in gewone taal. GitHub Pages toont alleen vaste bestanden: HTML, CSS, JavaScript en afbeeldingen. Er draait geen server en geen database.

| Kan wel | Kan niet |
|---|---|
| Losse HTML-bestanden (in de hoofdmap of in `docs/`) | Laravel en andere PHP-projecten |
| Jekyll | Express en andere Node-servers |
| Vite, Astro, SvelteKit met de statische adapter | Next.js met server-onderdelen |
| Next.js met `output: 'export'` | Alles met een database |

Twijfelt Coodoo, dan zet hij niets online:

- **package.json is leeg, kapot of niet te lezen:** Coodoo weet dan niet hoe het project gebouwd wordt. Laat de agent package.json herstellen.
- **Vite, Astro of Next.js zonder build-script in package.json:** GitHub kan de site dan niet bouwen, en de bestanden zoals ze zijn, zijn alleen broncode.
- **Een index.html in de hoofdmap én in `docs/`:** de hoofdmap gaat online; `docs/` niet apart.

Een instelling die in commentaar staat (zoals `// output: 'export'`) telt niet mee.

Kan het niet, dan staat erbij waarom, en met **Vraag het de agent** vraag je wat ervoor nodig zou zijn.

### GitHub Pages aanzetten

Klik op **GitHub Pages aanzetten**. Coodoo zet GitHub Pages aan voor je repository.

- **Losse bestanden en Jekyll:** GitHub zet de bestanden van je live branch meteen online.
- **Een project met een bouwstap** (zoals Vite): Coodoo zet een bouwbestand op de eerste branch van je flow (`.github/workflows/coodoo-pages.yml`). Zet het daarna door naar je live branch met **Promote** op het tabblad **Branches**; dan bouwt GitHub de site en komt hij online. Heb je geen flow, dan gebeurt dat meteen.

Het bouwbestand controleert de gebouwde bestanden op sleutels. Vindt het iets dat op een sleutel lijkt, dan publiceert GitHub de site niet.

> **Let op:** alles op de website is openbaar, ook als je repository privé is. Een website van een privé-repository kan alleen met GitHub Pro, Team of Enterprise.

### Bijwerken

Komt er iets nieuws op je live branch, dan wordt de website vanzelf bijgewerkt. Met **Website bijwerken** laat je hem opnieuw bouwen zonder dat er iets veranderd is. Wordt hij al gebouwd, dan start Coodoo geen tweede bouw en zie je de bouw die al loopt. Je ziet het adres van de site, of hij **Online** is of **Wordt gebouwd**, en wanneer hij voor het laatst bijgewerkt is.

Mislukt het bouwen, dan zie je welke stap misging. Met **Laat de agent dit oplossen** krijgt de agent in de chat de foutmelding en het einde van het log.

Pages uitzetten of een eigen domein instellen doe je op GitHub zelf, bij **Settings → Pages**. Coodoo doet dat nooit.

## Instellingen

Klik rechtsboven op het **tandwieltje** voor de instellingen voor GitHub.

### GitHub

- **Eigen branch per doel**: aan (standaard) of uit; zie hierboven.
- **Issues tonen**: een label om alleen bepaalde issues te tonen in **Doelen**, bijvoorbeeld `coodoo`. Leeg betekent alle open issues; Coodoo neemt dan zelf alleen issues van jou, je organisatie en uitgenodigde medewerkers als doel over. Zie [Doelen](Doelen-(NL)#issues-van-github).

### Rechten op GitHub

Klik op **Controleren** om te zien of je token alles mag wat Coodoo nodig heeft: lezen, pushen, pull requests, issues en Dependabot. Zie [Wat je nodig hebt](Wat-je-nodig-hebt-(NL)#stap-4-github-koppelen).

## Het venster Wijzigingen

Onderin staat het venster **Wijzigingen** met de bestanden die nu anders zijn dan de laatste commit: **Nieuw**, **Gewijzigd**, **Verwijderd** of **Hernoemd**. Klik erop voor het verschil.

## Iets van GitHub binnenhalen

Heb je zelf (of iemand anders) iets op GitHub veranderd? Open op de pagina **GitHub** het tabblad **Changes** en gebruik **Pull**. Zie [Pull](GitHub-pull,-merge-en-flow-(NL)#pull).
