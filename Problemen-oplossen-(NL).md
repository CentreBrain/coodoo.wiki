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

## Een stap duurt heel lang

Bij grote taken kan een stap een half uur of langer duren. Na de **Time-out per stap** (standaard 45 minuten) breekt Coodoo hem af en probeert het opnieuw. Wil je ingrijpen, gebruik dan **Pauzeren**.

## De app start niet bij App starten en bekijken

- Kijk in het venster **App** welke startopdracht Coodoo gebruikt. Klopt die niet, klik op **Laat Claude het uitzoeken** of vul zelf de **Startopdracht** in.
- Ontbreekt er een programma? Kijk bij [Benodigdheden](Benodigdheden-(NL)).
- Heeft je app een database of sleutels nodig? Zet die in een `.env`-bestand, of beschrijf in een doel dat de app ook zonder moet kunnen starten.

## Pushen naar GitHub lukt niet

- Klik bij **GitHub → Instellingen → Rechten op GitHub** op **Controleren**. Ontbreekt een recht, maak dan een nieuw token met **Token aanmaken** bij **Accounts**.
- Is het token verlopen? Vervang het bij **Accounts → Token vervangen**.
- Is de branch beschermd? Bij een merge opent Coodoo dan zelf een pull request.

## Merge wil niet starten

- Is de autopilot gepauzeerd? Wacht tot hij klaar is of stop hem.
- Staat er een kritiek beveiligingsprobleem open? Laat het oplossen, of vink bewust **Ik begrijp het risico en wil het toch mergen** aan.

## Een failsafe greep in

Lees de melding en kijk bij **Instellingen → Failsafes → Tegengehouden acties** wat er gebeurde. Meestal probeerde een agent iets wat niet veilig kan; hij zoekt dan zelf een andere weg. Gebeurt het steeds, kijk dan of het doel iets vraagt wat niet mag. Zie [Failsafes](Failsafes-(NL)).

## De autopilot stond stil toen ik terugkwam

Ging je computer in slaapstand, dan pauzeert de autopilot en gaat hij vanzelf verder als de computer wakker wordt. Pauzeerde jij hem zelf, klik dan op **Hervatten**.

## Engels of Nederlands

Wissel van taal bij **Instellingen → Algemeen → Taal**. Coodoo laadt het scherm opnieuw in de nieuwe taal.

## Nog steeds vast?

Zoek in deze documentatie met het zoekveld linksboven, of vraag het in de [Chat](Chat-(NL)): *"Waarom faalt de build?"*. De chat kan je code en de logboeken van het team lezen.
