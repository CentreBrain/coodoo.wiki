Met de chat stel je vragen over je project zonder dat de autopilot iets bouwt. Handig om iets te begrijpen, te brainstormen of een doel uit te werken. Open het venster **Chat** (rechts).

## Wat de chat kan

- **Uitleggen**: *"Hoe is dit project opgebouwd?"*, *"Waar wordt de login afgehandeld?"*
- **Meedenken**: *"Help me bedenken wat de volgende stap voor dit project is"*
- **Controleren**: *"Welke onderdelen hebben nog geen tests?"*
- **Doelen voorstellen**: zie hieronder.

De chat kan je code lezen maar **niets veranderen**. Hij staat op **Alleen lezen**. Wil je iets laten bouwen, vertel het dan: de chat maakt er een doel van.

## Een gesprek

1. Kies bovenin **Claude** of **Codex**.
2. Typ je vraag bij **Vraag iets over je project…** en druk op **Enter** (**Shift + Enter** voor een nieuwe regel).
3. Duurt het te lang? Klik op **Stoppen**.
4. Met **Nieuw gesprek** begin je opnieuw.

Elk project heeft per agent één gesprek. Coodoo onthoudt het, ook na afsluiten.

## Een schermafbeelding laten zien

Lukt het niet om in woorden uit te leggen wat je bedoelt, laat het dan zien.

1. Klik in de chat op het **camera-knopje**, of druk ergens op je computer op de sneltoets (standaard **⌘⇧2** op een Mac, **Ctrl+Shift+2** op Windows).
2. Je scherm bevriest. **Sleep een kader** om wat je wilt laten zien. Of kies bovenin **Heel scherm** (Enter) of **Venster kiezen**. Met **Esc** stop je.
3. In het tekenvenster geef je aan wat je bedoelt:
   - **Pijl**, **Kader** en **Markeerstift** om iets aan te wijzen;
   - **Pen** om vrij te tekenen en **Tekst** voor een korte opmerking;
   - **Nummer** voor genummerde stippen ①②③, zodat je in je bericht kunt zeggen "bij 2 moet de knop blauw";
   - **Vervagen** om een wachtwoord, e-mailadres of andere persoonlijke gegevens onleesbaar te maken voordat de afbeelding naar de AI gaat.
   - **Verplaatsen** (toets V) om iets wat je tekende te verslepen, of groter of kleiner te maken aan de hoekpunten. Wat je net tekende, kun je meteen verslepen. Met **Delete** haal je het weg, en een andere kleur of dikte past het geselecteerde onderdeel aan. **Ongedaan maken** (⌘Z of Ctrl+Z) werkt voor alles.
4. Klik op **Toevoegen aan chat**. De afbeelding staat onder het tekstvak; typ je vraag erbij en verstuur. Claude en Codex zien de afbeelding echt.

Maakt de chat er een doel van, dan gaat de afbeelding mee: de agents zien hem bij elke stap van dat doel. Je kunt hem ook **Kopiëren** of **Opslaan**. De sneltoets kies je bij **Instellingen → Algemeen → Schermafbeelding**.

> **Let op:** de eerste keer vraagt macOS om toestemming voor **Schermopname**. Coodoo legt uit waar je die geeft. Daarna moet Coodoo één keer opnieuw starten.

## Inspreken in plaats van typen

Klik op de **microfoon** naast het tekstvak en praat. Klik nog een keer om te stoppen: je tekst verschijnt in het tekstvak, zodat je hem nog kunt nalezen of aanpassen voordat je hem verstuurt. Met **Esc** gooi je een opname weg.

- Coodoo zet je stem om in tekst met **Whisper**, op je eigen computer. Je opname gaat nergens heen en het werkt ook zonder internet.
- Het werkt in bijna elke taal. Standaard verwacht Coodoo de taal waarin Coodoo zelf staat. Spreek je een andere taal, kies die dan bij **Instellingen → Algemeen → Taal van je stem**. Met **Automatisch** kiest Whisper zelf, maar Nederlands met veel Engelse vakwoorden houdt het dan soms voor Engels.
- De eerste keer haalt Coodoo het spraakmodel op (ongeveer 250 MB). Daarna start het direct.
- Een opname stopt vanzelf na vijf minuten.
- Op een Mac vraagt macOS de eerste keer of Coodoo de microfoon mag gebruiken. Zei je nee, zet het dan aan bij **Systeeminstellingen → Privacy en beveiliging → Microfoon**. Op Windows staat het bij **Instellingen → Privacy en beveiliging → Microfoon**.
- Op een Mac met een Intel-chip werkt de spraakherkenning van Coodoo niet. Gebruik daar het dicteren van macOS: klik in het tekstvak en druk twee keer op de **Fn**-toets.

## Van idee naar doel

Nieuwe doelen maak je altijd hier, in de chat. Vertel wat je wilt of brainstorm erover. Als het idee helder is, stelt de chat een doel voor: een kaart **Voorstel voor een doel** met een titel en een uitgewerkte omschrijving, met eisen en wanneer het klaar is.

Klik op **Als doel toevoegen** en het doel staat in de wachtrij, samen met de schermafbeeldingen die je in de chat stuurde. De kaart toont daarna **Staat in de wachtrij**.

> **Tip:** Vraag gerust: *"Maak hier een doel van"*. Of: *"Splits dit op in drie kleinere doelen"*.

Moet er een opdracht draaien (zoals `npm run db:migrate`), dan zie je een kaart met **Laat Coodoo dit doen**; zie [Opdrachten](Opdrachten-(NL)).
