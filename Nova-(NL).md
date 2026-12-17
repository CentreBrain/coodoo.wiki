Nova is de spraakassistent van Coodoo. Je praat tegen haar, ze praat terug en doet dingen in je project. Ze is warm maar kort: ze zegt alleen wat nodig is. Zeg je "Start de autopilot", dan antwoordt ze "Gestart." Alles draait op je eigen computer: je stem en je project gaan niet het internet op. Nova is een proefversie.

## Aanzetten

1. Open een project en klik bovenin op het icoon met de geluidsgolf.
2. De eerste keer haalt Coodoo een spraakmodel en een klein taalmodel op, samen ongeveer 2,8 GB. Klik op **Downloaden**.
3. Klik op **Starten**. Een belletje laat horen dat Nova luistert. De eerste keer vraagt je computer of Coodoo de microfoon mag gebruiken.

Nova reageert alleen als je begint met **"Hey Nova"**, bijvoorbeeld "Hey Nova, start de autopilot". Wat je verder zegt, laat ze liggen. Zeg je alleen "Hey Nova", dan klinkt er een belletje en luistert ze acht seconden naar je opdracht. Heeft ze je opdracht gehoord, dan klinkt er een zacht tikje. Klik op **Stoppen** om haar uit te zetten.

## Wat je kunt zeggen

| Je zegt bijvoorbeeld | Nova doet |
|---|---|
| "Hey Nova, hoe staat het ervoor?" | Vertelt of de autopilot draait, waar het team aan werkt, wat er in de wachtrij staat en wat er mislukt is |
| "Zet een doel in de wachtrij: een contactformulier met captcha" | Zet het doel achteraan in de wachtrij |
| "Start de autopilot", "Pauzeer", "Stop" | Start, pauzeert of stopt de autopilot |
| "Waarom is het doel recepten mislukt?" | Vertelt de reden |
| "Probeer het doel recepten opnieuw" | Zet het mislukte doel weer in de wachtrij |

Nova zet per opdracht één doel in de wachtrij. Wil je er meer, noem ze dan een voor een. Bij "probeer opnieuw" moet de naam bij één mislukt doel passen; passen er meer, dan vraagt ze welk doel je bedoelt. Staat de autopilot al stil of al op pauze, dan zegt ze dat.

Wat ze deed, staat met een vinkje onder haar antwoord. Is een doel klaar of mislukt terwijl Nova aan staat, dan zegt ze dat vanzelf.

Mergen, releases, doelen verwijderen en beveiligingsmeldingen overrulen kan Nova niet. Dat doe je zelf op het scherm, zodat een verkeerd verstaan woord niets stuk kan maken.

## Onderbreken

Zonder koptelefoon hoort de microfoon Nova via je speakers. Daarom luistert ze niet terwijl ze praat, en nog even daarna. Wil je haar stil hebben, klik dan op **Stil**.

Met een koptelefoon kun je haar onderbreken door erdoorheen te praten: zet **Onderbreken door erdoorheen te praten** aan in het paneel. Ze stopt dan en luistert.

## Haar stem

Nova heeft een eigen klank. Coodoo neemt de stem van je computer op en geeft die Nova's kleur: iets hoger, helder en een beetje digitaal. Zo klinkt ze herkenbaar als Nova, welke stem je computer ook heeft. Klik in het paneel op **Stem en aanspreekvorm** om in te stellen:

- **Stem**: een van de stemmen op je computer in de taal van Coodoo. Bij **Vanzelf** kiest Nova de beste die er is;
- **Toonhoogte** en **Tempo**;
- **Je naam (voor Nova)**: dan noemt ze je af en toe bij je naam. Leeg mag ook;
- **Nova-klank**: uit, en je hoort de gewone stem van je computer.

Met **Laten horen** hoor je hoe het klinkt, en **Standaard** zet alles terug.

Op een Mac kun je een betere Nederlandse stem downloaden. Ga naar **Systeeminstellingen → Toegankelijkheid → Gesproken materiaal** (op nieuwere versies heet dat **Lezen en spreken**), dan **Systeemstem → Beheer stemmen**, en kies bij Nederlands **Xander (Premium)**. Nova kiest die dan vanzelf.

## Een menselijke stem met ElevenLabs

Wil je dat Nova echt menselijk klinkt, koppel dan **ElevenLabs** bij **Instellingen → ElevenLabs**:

1. Maak een account bij ElevenLabs en log in. Het gratis tegoed is genoeg om het te proberen.
2. Klik links op **Developers**, open het tabblad **API Keys** en klik op **Create API key**.
3. Zet bij de rechten **Text to Speech** op **Access** en **Voices** op **Read**.
4. Kopieer de sleutel en plak hem in Coodoo. Klik op **Koppelen**.
5. Kies een stem. Met **Luisteren** hoor je hem eerst. Coodoo kiest de eerste keer zelf een vrouwenstem.

De sleutel staat versleuteld in Coodoo's kluis en gaat mee naar je andere computers. Je kunt hem niet meer inzien, en in logs staat **REDACTED**. Alleen de tekst die Nova uitspreekt gaat naar ElevenLabs; wat jij zegt en je project blijven op je computer.

Kies bij **Model** tussen **Flash** (het snelst en de helft goedkoper) en **Multilingual** (nog iets natuurlijker). Je betaalt ElevenLabs per teken; een antwoord van Nova is ongeveer 100 tekens. Is je tegoed op of ben je offline, dan praat Nova met de stem van je computer en zegt het paneel waarom.

**Als iets niet lukt**

Lukt ElevenLabs niet, dan blijft Nova nooit stil: ze praat dan met de stem van je computer en het paneel zegt in één zin waarom. Je sleutel staat nooit in die zin.

- **Je tegoed is op:** Nova gebruikt de stem van je computer tot je weer tegoed hebt. Koop tegoed bij ElevenLabs, of zet **Nova gebruikt ElevenLabs** even uit.
- **Je bent offline, of ElevenLabs antwoordt niet:** na 15 seconden zonder antwoord praat Nova met de stem van je computer. Zodra ElevenLabs weer bereikbaar is, klinkt ze weer zoals je gekozen hebt.
- **ElevenLabs accepteert de sleutel niet:** de sleutel is verwijderd of verlopen. Maak bij ElevenLabs een nieuwe (zie de stappen hierboven) en koppel opnieuw. Mist de sleutel een recht, dan zegt de melding welk.
- **De stem bestaat niet meer:** je hebt hem bij ElevenLabs verwijderd. Kies bij **Instellingen → ElevenLabs** een andere stem.
- **ElevenLabs krijgt te veel verzoeken:** wacht even en probeer het opnieuw.

## Goed om te weten

- Nova werkt het best op een Mac met een Apple-chip. Op een Windows-pc zonder goede videokaart denkt ze langzamer na. Op een Mac met een Intel-chip werkt het verstaan niet.
- Voor de download kijkt Coodoo of er genoeg ruimte op je schijf is. Komt er een minuut lang niets binnen, dan stopt de download; klik dan later opnieuw op **Downloaden**. Een halve download wordt weggehaald.
- Het taalmodel neemt geheugen in. Heb je tien minuten niets tegen Nova gezegd, dan maakt Coodoo dat geheugen weer vrij.
- Nova is een klein model. Zeg duidelijk wat je wilt; ze zegt hardop wat ze doet, zodat je haar meteen kunt verbeteren.
