Een ervaren ontwikkelaar zegt niet "klaar" zonder de app zelf te openen. Coodoo ook niet. Na elke taak start Coodoo je app, kijkt ernaar en geeft wat hij ziet door aan de ontwikkelaar en de reviewer.

Dit staat standaard aan. Je zet het uit bij **Autopilot-instellingen → App starten en bekijken**.

## Wat Coodoo controleert

### Een website of web-app

Coodoo start je app (bijvoorbeeld met `npm run dev`) en opent de pagina's in een onzichtbare browser. Hij kijkt:

- of de pagina **laadt**;
- of er **fouten** in de console staan;
- of er onderdelen (scripts, stijlen) **niet laden**;
- of de pagina niet **leeg** blijft;
- hoe het eruitziet: hij maakt een **schermafbeelding** per pagina.

Daarnaast vraagt hij de app, zoals een aanvaller zou doen, om bestanden die nooit openbaar mogen zijn: `.env` en `.git`. Zie [Veiligheid](Veiligheid-(NL)#de-draaiende-app).

### Een mobiele app

Is Android in het [Telefoon-paneel](Telefoon-(NL)) geïnstalleerd, dan zet Coodoo de nieuwste versie van je app op een telefoon en loopt erdoorheen. Het gebruikt de virtuele telefoon, of je eigen telefoon als je dat hebt toegestaan. Hij kijkt:

- of de app **opent** en open blijft;
- of hij **crasht**, ook als hij op een tabblad tikt;
- of een scherm niet **leeg** blijft;
- welke **fouten** de app in zijn logboek zet;
- hoe het eruitziet: een **schermafbeelding** van het eerste scherm, na het scrollen, en van elk tabblad onderin.

Coodoo blijft daarbij in je eigen app. Zie [Coodoo kijkt mee op de telefoon](Telefoon-(NL)#coodoo-kijkt-mee-op-de-telefoon).

### Een opdrachtregelprogramma

Coodoo voert het uit met `--help` en kijkt of het netjes antwoordt.

### Een bibliotheek

Een bibliotheek heeft geen scherm. Daar zijn de tests de controle, en wordt deze stap overgeslagen.

## Wat er met de uitkomst gebeurt

- **Werkt de app niet**, dan repareert de ontwikkelaar dat eerst, voordat de review begint.
- De reviewer krijgt het rapport en de schermafbeeldingen erbij en kan de taak afkeuren als het er niet goed uitziet.
- In het logboek zie je bijvoorbeeld *✔ App gestart en bekeken: de pagina laadt zonder fouten*.

Het rapport en de schermafbeeldingen staan in `.coodoo/run-check/` in je project. Open ze via het venster **Project**.

## Veiligheidsgrenzen

Elke stap heeft een tijdslimiet, en de app wordt na de controle altijd weer gestopt. Coodoo opent de pagina's in een aparte, lege browser zonder cookies en zonder toegang tot je camera, microfoon of andere rechten.

## Als het niet lukt

- Start de app niet of geeft hij geen antwoord? Kijk in het venster **App** welke startopdracht Coodoo gebruikt; zie [Je app starten](Je-app-starten-(NL)).
- Heeft je app een database of andere dienst nodig om te starten? Beschrijf dat in een doel, of laat het team het opschrijven in `.coodoo/run.json`.
