De meest voorkomende vragen en problemen, met wat je eraan kunt doen.

## Claude Code of Codex wordt niet gevonden

1. Kijk of het programma geïnstalleerd is. Open een terminal en typ `claude --version` of `codex --version`.
2. Klik bij **Instellingen → Agents** op **Opnieuw zoeken**.
3. Werkt dat niet, vul dan bij **Geavanceerd** het **Pad naar CLI** in.

Met één agent werkt Coodoo ook; die doet dan alle rollen.

## De afspeelknop doet niets

De autopilot start alleen als er een doel in de wachtrij staat. Maak een doel in de [Chat](Chat-(NL)), of zet **Doorlopend werken** aan zodat het team zelf een doel bedenkt.

## Een doel is mislukt

1. Open **Doelen → Geschiedenis** en lees de reden.
2. Kijk in het **Run**-venster wat er gebeurde. Filter op **Problemen** voor alleen de fouten.
3. Klik op **Opnieuw proberen**. Afgeronde taken blijven klaar.
   Staat er **Gestopt: lijkt een sleutel te bevatten**, kijk dan naar de regels in het gele blok. Is het geen sleutel, klik dan op **Toch doorgaan**.
4. Mislukt het weer, maak het doel dan kleiner of duidelijker. Zie [Goede doelen schrijven](Doelen-(NL)#goede-doelen-schrijven).

## Een agent zit aan zijn limiet

Je ziet het bovenin bij het verbruik. Coodoo wacht dan, of laat de andere agent het overnemen als **Terugvallen** aan staat. Klik op het verbruik om te zien wanneer de reset is. Zie [Verbruik van je abonnementen](Statistieken-en-verbruik-(NL)#verbruik-van-je-abonnementen).

## Het filter van Codex houdt een stap tegen

OpenAI en Anthropic controleren automatisch wat er naar hun modellen gaat. Zo'n filter vergist zich soms, bijvoorbeeld bij een review van code voor inloggen of beveiliging. Er is dan niets mis met je project.

- Had de review zijn oordeel al opgeschreven, dan gebruikt Coodoo dat.
- Anders probeert Coodoo het opnieuw in een nieuw gesprek.
- Weigert het filter twee keer, dan neemt de andere agent de stap over, als je dat bij [Autopilot-instellingen](Autopilot-instellingen-(NL)) toestaat.

## Een stap duurt heel lang

Bij grote taken kan een stap een half uur of langer duren. Na de **Time-out per stap** (standaard 45 minuten) breekt Coodoo hem af en probeert het opnieuw. Wil je ingrijpen, gebruik dan **Pauzeren**.

## De app start niet bij App starten en bekijken

- Kijk in het venster **App** welke startopdracht Coodoo gebruikt. Klopt die niet, klik op **Laat Claude het uitzoeken** of vul zelf de **Startopdracht** in.
- Ontbreekt er een programma? Kijk bij [Benodigdheden](Benodigdheden-(NL)).
- Heeft je app een database of sleutels nodig? Zet die in een `.env`-bestand, of beschrijf in een doel dat de app ook zonder moet kunnen starten.

## Pushen naar GitHub lukt niet

- Klik bij **GitHub → Instellingen → Rechten op GitHub** op **Controleren**. Ontbreekt een recht, maak dan een nieuw token met **Token aanmaken** bij **Accounts**.
- Is het token verlopen? Vervang het bij **Accounts → Token vervangen**. De melding zegt welk token het is: je eigen token, of dat van een organisatie (dat vervang je bij **Accounts → GitHub → Organisaties**).
- Is de branch beschermd? Bij een merge opent Coodoo dan zelf een pull request.

## GitHub vraagt even te wachten

Doet Coodoo in korte tijd veel verzoeken, dan laat GitHub hem even wachten. Bij lezen wacht Coodoo zelf hoogstens een minuut en probeert het dan nog één keer. Duurt het langer, of ging het om iets wat Coodoo op GitHub zet (een pull request, een merge, een release), dan zie je **GitHub vraagt Coodoo even te wachten (te veel verzoeken)** met het aantal minuten. Coodoo herhaalt zo'n schrijfactie nooit vanzelf, zodat er niets dubbel ontstaat. Wacht die minuten en probeer het opnieuw.

## Pull lukt niet

- **De autopilot staat op pauze.** Klik op **Stop** en doe dan opnieuw **Pull**. Een gepauzeerde autopilot kan vanzelf verdergaan en zou midden in het samenvoegen committen.
- **GitHub weigert je login.** Je token ontbreekt, is verlopen of is ingetrokken. Log opnieuw in bij **Accounts**.
- **Geen verbinding met GitHub.** Controleer je internet en probeer het opnieuw.
- **Er is nog een samenvoeging bezig.** In de map staat een merge, rebase of cherry-pick die niet is afgerond, of bestanden met botsende regels. Rond die eerst af.
- **Een bestand kan niet samengevoegd worden** (een afbeelding, of een eigen bestand dat git negeert, zoals `.env`). De melding noemt het bestand en er is niets veranderd. Zie [Pull](GitHub-pull,-merge-en-flow-(NL)#pull).
- **Samenvoegen mislukte.** Je werk staat zoals na het bewaren, ook op de reservebranch `coodoo-reserve/…`. Wat er tijdens het samenvoegen nog veranderde, staat bij [Bewaarde wijzigingen](GitHub-pull,-merge-en-flow-(NL)#bewaarde-wijzigingen).
- **Samengevoegd, maar niet gepusht.** Het werk staat hier; de melding zegt waarom het pushen niet lukte. Zie [Pushen naar GitHub lukt niet](Problemen-oplossen-(NL)#pushen-naar-github-lukt-niet).

## Merge wil niet starten

- Is de autopilot gepauzeerd? Wacht tot hij klaar is of stop hem.
- Staat er een kritiek beveiligingsprobleem open? Laat het oplossen, of vink bewust **Ik begrijp het risico en wil het toch mergen** aan.

## Je wijzigingen zijn opzij gezet

Bij overschakelen, een merge of de start van een doel zet Coodoo niet-gecommitte wijzigingen opzij. Na een merge zet hij ze vanzelf terug, behalve als ze bestanden raken die de merge ook veranderde: dan laat hij ze staan, zodat er niets half of met botsende regels terugkomt. Het log zegt van welke branch ze kwamen en waar je ze vindt. Er is niets weg.

1. Open **GitHub → Branches → Branches**. Onder de lijst met branches staat de kaart **Bewaarde wijzigingen**.
2. Klik op **Terugzetten**. Komen ze van een andere branch, klik dan op **Naar {branch} en terugzetten**; wat je op dat moment open had, zet Coodoo eerst opzij.
3. Botst het, dan raakt Coodoo niets aan en noemt hij de bestanden. Klik op **Samenvoegen met de Chat**: de Chat stelt een doel voor dat ze met de hand verwerkt.

Zie [Bewaarde wijzigingen](GitHub-pull,-merge-en-flow-(NL)#bewaarde-wijzigingen).

## Een failsafe greep in

Lees de melding en kijk bij **Instellingen → Failsafes → Tegengehouden acties** wat er gebeurde. Meestal probeerde een agent iets wat niet veilig kan; hij zoekt dan zelf een andere weg. Gebeurt het steeds, kijk dan of het doel iets vraagt wat niet mag. Zie [Failsafes](Failsafes-(NL)).

## De autopilot stond stil toen ik terugkwam

Ging je computer in slaapstand, dan pauzeert de autopilot en gaat hij vanzelf verder als de computer wakker wordt. Pauzeerde jij hem zelf, klik dan op **Hervatten**.

## De Verkenner werkt niet vanzelf bij

De Verkenner volgt de wijzigingen in je projectmap. Houdt git of een ander programma de map even vast, bijvoorbeeld tijdens het wisselen van branch, dan stopt dat volgen zonder melding. Open het project opnieuw: de lijst wordt ververst en Coodoo volgt de map weer. Mappen als `.git` en `node_modules` toont de Verkenner nooit, en snelkoppelingen naar andere mappen ook niet.

## Engels of Nederlands

Wissel van taal bij **Instellingen → Algemeen → Taal**. Coodoo laadt het scherm opnieuw in de nieuwe taal.

## Nog steeds vast?

Zoek in deze documentatie met het zoekveld linksboven, of vraag het in de [Chat](Chat-(NL)): *"Waarom faalt de build?"*. De chat kan je code en de logboeken van het team lezen.
