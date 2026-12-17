Met remote control heb je Coodoo op je telefoon, waar je ook bent, in dezelfde stijl als Coodoo zelf. Je ziet wat de autopilot doet en kijkt live mee, je bedient de autopilot, beheert je doelen, reageert als Coodoo je nodig heeft en stelt vragen in de chat. Als je wilt, krijg je een melding op je telefoon.

## Aanzetten

1. Ga naar **Instellingen → Remote control**.
2. Kies het **Adres**:
   - **Snel adres (trycloudflare.com)**: werkt zonder account, maar bij elke start krijg je een nieuw adres, dus je scant dan opnieuw;
   - **Eigen adres op je domein**: kies een subdomein, zoals `coodoo`, en een van je domeinen. Je telefoon opent Coodoo dan op bijvoorbeeld `https://coodoo.jouwdomein.nl`. Coodoo maakt de tunnel en het DNS-record zelf. Het record verdwijnt als je remote control uitzet, en komt bij de volgende start terug met hetzelfde adres. Het adres en de QR-code blijven dus altijd hetzelfde. Is dat adres op je domein al in gebruik, dan raakt Coodoo het niet aan en kies je een ander subdomein. Kies je later een ander subdomein, dan haalt Coodoo het oude adres weg; lukt dat even niet (bijvoorbeeld zonder internet), dan gebeurt het bij de volgende keer. Hiervoor koppel je eerst je Cloudflare-account bij [Instellingen → Cloudflare](App-instellingen-(NL));
   - **een vaste tunnel** uit [Instellingen → Cloudflare](App-instellingen-(NL)): het adres en de QR-code blijven dan hetzelfde.
3. Klik op **Aanzetten**. Na een paar seconden staat remote control aan, en bovenin Coodoo staat **Remote**.

**Als iets niet lukt**

- **De vaste tunnel heeft geen sleutel of is in gebruik:** remote control gaat niet aan en Coodoo zegt waarom. Je vorige keuze blijft bewaard; een keuze die niet werkt, onthoudt Coodoo niet.
- **Poort al in gebruik:** een ander programma gebruikt de poort van de vaste tunnel. Sluit dat programma, of kies het snelle adres.
- **Geen verbinding binnen een minuut:** Cloudflare antwoordde niet op tijd. Controleer je internet of firewall en zet remote control opnieuw aan.
- **De tunnel stopte:** de reden staat erbij. Zet remote control opnieuw aan.
- **Het bestand met de token kon niet worden gelezen:** klik op **Nieuwe token**. Coodoo bewaart het oude bestand als kopie; daarna scan je opnieuw en keur je je telefoon opnieuw goed.
- **Je telefoon toont "Dat lukte niet":** er ging op de computer iets mis. Kijk in Coodoo bij **Op afstand gedaan**: daar staat wat er misging. Je telefoon krijgt nooit mappen, sleutels of technische details te zien.

## Verbinden met je telefoon

1. Klik op **QR-code tonen**.
2. Scan de QR-code met de camera van je telefoon en open de link.
3. Je telefoon toont **Wacht op goedkeuring** met een code, zoals `K7P-2QX`. In Coodoo verschijnt tegelijk een melding met het apparaat en dezelfde code.
4. Klopt de code? Klik in Coodoo op **Goedkeuren**. Je telefoon is dan verbonden. Is het niet jouw apparaat, klik dan op **Weigeren**: dat apparaat kan het een half uur niet opnieuw vragen, en vanaf hetzelfde internetadres kan in die tijd ook geen ander apparaat om verbinding vragen. Apparaten die je al goedkeurde, blijven gewoon werken.
5. Zet Coodoo eventueel op je beginscherm (zie hieronder), dan heb je hem altijd bij de hand.

Een goedgekeurd apparaat onthoudt Coodoo. Bij een volgende keer ben je meteen verbonden.

## Op je telefoon

**Het startscherm** toont, net als in Coodoo:

- een gele melding als **Coodoo je nodig heeft**;
- je projecten met hun status, het huidige doel en wat de agents nu doen;
- je **verbruik** van Claude en Codex, met de streep van het gelijkmatige tempo en wanneer het vol is;
- de **gezondheid van je repositories**: de gemiddelde score, de vier niveaus en je repositories per categorie.

Tik op een project. Onderin kies je een tabblad:

- **Overzicht**: de knoppen **Autopilot starten**, **Pauzeren** en **Stoppen**, de taken van het huidige doel en wat elke agent doet. Laat een afgerond doel een opdracht voor je achter, dan staat die bovenaan. Met **Uitvoeren op je computer** voert Coodoo hem uit op je computer, net als de knop in Coodoo. Met **Niet nodig** sla je hem over. Alleen zo'n opdracht kan vanaf je telefoon, nooit een andere.
- **Doelen**: **Nieuw doel**, de wachtrij met pijltjes om de volgorde te veranderen, en per doel **Aanpassen** en **Verwijderen**. Een mislukt doel zet je met **Opnieuw proberen** terug in de wachtrij.
- **Live**: wat de agents schrijven en doen, terwijl het gebeurt, net als de console in Coodoo. Met **Agents** of **Problemen** filter je.
- **Chat**: een vraag stellen aan Claude of Codex. De agent leest mee, maar verandert niets.
- **Statistieken**: stappen, werktijd, tokens en kosten over 7 of 30 dagen of alles, per dag, per agent en per rol.

Alles ververst zich vanzelf. Taal en thema (licht of donker) volgen Coodoo.

## Op je beginscherm

Open op je telefoon het tandwiel rechtsboven en tik bij **Op je beginscherm** op **Hoe?**. Volg de stappen: op een iPhone tik je in Safari op **Deel** en kies je **Zet op beginscherm**. Op Android kies je in het menu **Toevoegen aan startscherm**. Open Coodoo daarna vanaf je beginscherm: je bent meteen verbonden, als hetzelfde goedgekeurde apparaat.

> **Tip:** gebruik voor remote control een eigen adres op je domein of een vaste tunnel. Het snelle adres verandert bij elke start, en dan werkt Coodoo op je beginscherm niet meer.

## Meldingen

Zet in het tandwiel **Meldingen** aan. Je krijgt dan een melding als Coodoo je nodig heeft, als een doel klaar of mislukt is, en als de autopilot pauzeert omdat Claude of Codex aan zijn limiet zit. Tik op de melding om het project te openen.

- Op een **iPhone** werken meldingen alleen als Coodoo op je beginscherm staat (iOS 16.4 of nieuwer). Zet hem daar eerst neer en open hem van daaruit.
- Meldingen komen alleen terwijl remote control aanstaat.
- Elke melding is versleuteld voor jouw telefoon: de dienst die hem bezorgt (Apple of Google) kan hem niet lezen.
- Alleen goedgekeurde apparaten krijgen meldingen. Trek je de toegang van een apparaat in, dan vergeet Coodoo ook zijn meldingen.
- Een geheim dat Coodoo kent (een token, wachtwoord of sleutel) staat nooit in een melding: het wordt vervangen voordat de melding vertrekt.
- Een lange melding wordt ingekort met **…**, want een melding mag maar ongeveer 4000 tekens groot zijn. Open het project voor de hele tekst.
- Een tik op een melding opent altijd Coodoo zelf, nooit een andere website.
- Heb je de app van je telefoon gehaald of meldingen in de instellingen van je telefoon uitgezet, dan stopt Coodoo vanzelf met meldingen naar dat apparaat zodra de dienst van Apple of Google zegt dat het abonnement weg is.
- Na **Nieuwe token** moet je **Meldingen** op je telefoon opnieuw aanzetten. Dat geldt ook als de sleutel voor meldingen op deze computer kapot is gegaan: Coodoo maakt dan een nieuwe en zet in de activiteit dat je meldingen opnieuw moet aanzetten.

## Veilig

- **De token** is 256 bits willekeurig en staat versleuteld op deze computer. Je ziet hem alleen in Coodoo. Hij gaat niet mee naar je andere computers.
- **De token zit achter een `#`** in de link van de QR-code. Dat deel stuurt een browser nooit naar een server, dus de token komt in geen enkel logboek terecht, ook niet bij Cloudflare. Je telefoon bewaart hem en stuurt hem bij elke vraag mee.
- **Wie alleen het adres kent, ziet niets**: de pagina bevat zonder token geen gegevens. Na vijf verkeerde pogingen blokkeert Coodoo dat internetadres een kwartier. Bij IPv6 geldt de blokkade voor het hele netwerkblok van die aansluiting, zodat een ander adres uit hetzelfde blok niet helpt. Per adres staat er hooguit één aanvraag in de wachtlijst. Coodoo telt de verkeerde pogingen, zodat je het ziet als iemand het probeert.
- **De webserver luistert alleen op deze computer.** Van buitenaf kom je er alleen via de beveiligde tunnel (https).
- **Sleutels, kluiswaarden en certificaten** gaan nooit naar je telefoon.
- **De app op je telefoon** bevat zelf geen gegevens: alles komt pas binnen met de token en jouw goedkeuring.
- **De token alleen is niet genoeg.** Elk nieuw apparaat moet je eerst in Coodoo goedkeuren. Wie de QR-code of de link toch in handen krijgt, komt zonder jouw goedkeuring niet binnen.
- Onder **Verbonden apparaten** zie je de goedgekeurde apparaten, met hun code. Met **Intrekken** verliest een apparaat direct zijn toegang. Onder **Op afstand gedaan** zie je wat er vanaf afstand is gedaan.
- **Nieuwe token** maakt alle verbindingen en goedkeuringen ongeldig: elk apparaat moet opnieuw scannen en opnieuw goedgekeurd worden.
- **Uitzetten** stopt de webserver en de tunnel meteen. Remote control stopt ook als je Coodoo afsluit, en staat bij de volgende start uit.

> **Let op:** met de token kan iemand ook werk laten starten: de autopilot, een doel of een vraag in de chat. Laat de QR-code en de link dus niemand anders zien.
