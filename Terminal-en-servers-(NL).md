Coodoo heeft een echte terminal: op deze computer, en op je eigen servers via SSH. Programma's als `vim`, `htop` en `nano` werken gewoon, met kleuren.

## De terminal

Open het paneel **Terminal**. Met **+** open je een nieuw tabblad:

- **Deze computer**: je eigen shell (zsh, bash of PowerShell), in de map van het project;
- een van je **servers**: Coodoo verbindt meteen, met de sleutel uit de kluis.

Je kunt meerdere tabbladen tegelijk open hebben. Kopiëren doe je met **⌘C** (Windows: **Ctrl+Shift+C**) als je tekst geselecteerd hebt, plakken met **⌘V** (**Ctrl+Shift+V**) en zoeken met **⌘F** (**Ctrl+Shift+F**). Links open je met een klik. Met **−** en **+** rechtsboven maak je de letters kleiner of groter.

Wat je in de terminal typt, doe je zelf, net als in Terminal of iTerm: Coodoo houdt daar niets tegen. De agents krijgen nooit een terminal. Komt er een sleutel uit de kluis voorbij, dan staat er **REDACTED**. Dat geldt ook als de sleutel in twee stukken binnenkomt: tekst die op het begin van een sleutel lijkt, houdt Coodoo een fractie van een seconde vast tot duidelijk is wat het is. Letters als é en emoji komen heel door, ook van een server.

Lukt het openen niet, dan zegt Coodoo in gewone woorden wat er misging: dat de server geen terminal opende, of dat je eigen shell niet wilde starten. De originele melding staat erachter, zonder sleutels.

Sluit je een tabblad terwijl Coodoo nog verbindt, of ga je naar een ander scherm, dan verbreekt Coodoo de verbinding zodra die er is. Dat geldt voor de terminal, **Bestanden**, **Monitor** en de **Assistent**. Er blijft dus geen verbinding of meting op de achtergrond lopen.

Coodoo zet de map van Claude Code, Codex en Git op je eigen Path, zodat `claude`, `codex` en `git` ook in een gewone terminal werken: op Windows in de Path van jouw account, op macOS en Linux met één regel onderaan je profielbestand (zoals `~/.zprofile`). Vindt een nieuwe terminal `claude` toch niet, sluit dan alle terminalvensters en open een nieuwe, of log uit en weer in. Helpt dat niet, kijk dan bij [Claude Code of Codex wordt niet gevonden](Problemen-oplossen-(NL)#claude-code-of-codex-wordt-niet-gevonden).

## Servers

Op de pagina **Servers** beheer je je eigen servers, los van een project. Je opent hem met de knop **Servers** links, of op het startscherm als er geen project open is. Links staat een paneel zoals **Project**: bovenaan kies je **Servers** of **Sleutels**, met **+** voeg je iets toe en met het mapje maak je een map. Dubbelklik op een server om er rechts een terminal op te openen. Klik je hem één keer aan, dan zie je onderaan het paneel zijn gegevens.

### Sleutels

Op het tabblad **Sleutels** maak je SSH-sleutels, los van een server. Zo kun je een sleutel eerst bij bijvoorbeeld Laravel Forge, GitHub of je hostingpartij zetten, en hem daarna bij een server kiezen.

1. Klik op **Sleutel maken** en geef hem een naam, bijvoorbeeld `Forge`.
2. Kies de soort: **Ed25519** (aanbevolen) of **RSA 4096** voor oudere systemen.
3. Kies een passphrase:
   - **Sterke passphrase door Coodoo**: een lange, willekeurige passphrase die Coodoo in de kluis bewaart. Je hoeft hem nooit te typen;
   - **Eigen passphrase**: die kies je zelf, twee keer typen. Onthoud hem als je de sleutel ook buiten Coodoo wilt gebruiken;
   - **Geen**.
4. Klik op **Publieke sleutel kopiëren** en plak hem waar hij nodig is, bijvoorbeeld in Forge bij de SSH-sleutels.

Heb je al een sleutel, dan zet je die in Coodoo met **Sleutel importeren**, met zijn passphrase als hij er een heeft. Een sleutel die een server nog gebruikt, kun je niet verwijderen.

### Een server toevoegen

1. Ga naar het tabblad **Servers** en klik op **Server toevoegen**. Vul het **Adres** in (een IP-adres of naam), de **Gebruiker** (bijvoorbeeld `root`) en kies eventueel een **Map**.
2. Kies hoe je inlogt:
   - **Met een sleutel (aanbevolen)**: kies een van je sleutels, of maak meteen een **Nieuwe sleutel**;
   - **Met een wachtwoord**: werkt ook, maar een sleutel is veiliger.
3. Staat de sleutel nog niet op de server, vul dan één keer het wachtwoord van de server in. Coodoo zet de sleutel erop en vergeet het wachtwoord meteen. Staat hij er al, bijvoorbeeld via Forge, klik dan op **Overslaan**.

Zet **Dit is een live-server** aan bij een server waar je echte gebruikers op zitten. Hij staat dan rood in de lijst en in de terminal, zodat je hem niet met een testserver verwart.

### Bestanden

Kies bij een server **Bestanden** (onderaan het paneel of in het **⋯**-menu). Rechts opent een tabblad met de bestanden op de server, naast je terminals. Ook in het **+**-menu van de terminal staat bij elke server een mapje om de bestanden te openen.

- **Startmap**: standaard open je in je thuismap op de server. Vul bij **Bewerken** een **Startmap voor bestanden** in, zoals `/home/forge/mijnsite.nl`, om meteen daar te beginnen.
- **Bladeren**: dubbelklik op een map. Met de pijl omhoog, of door op een deel van het pad te klikken, ga je terug. Het oogje toont of verbergt verborgen bestanden (die met een punt ervoor, zoals `.env`).
- **Openen en aanpassen**: dubbelklik op een tekstbestand, zoals een configbestand of `.env`. Het opent in de editor van Coodoo; **Opslaan** of **⌘S** zet het terug op de server. Is het bestand op de server veranderd sinds je het opende, dan waarschuwt Coodoo eerst.
- **Uploaden**: sleep bestanden vanuit de Finder of Verkenner op de lijst, of klik op het upload-icoon. Je ziet de voortgang.
- **Downloaden**, **Naam wijzigen**, **Rechten wijzigen** (bijvoorbeeld `644` of `755`) en **Verwijderen** staan in het **⋯**-menu van een bestand. Verwijderen vraagt eerst, met de naam erbij, en kan niet ongedaan worden. Coodoo verwijdert of hernoemt nooit `/`, een map direct onder `/`, je thuismap, de startmap of een map waar die in staan, ook niet via een snelkoppeling (symlink). Verwijder je een snelkoppeling naar een map, dan verdwijnt alleen de snelkoppeling; de map zelf blijft staan.

Bestanden gaan via dezelfde veilige verbinding en sleutel als de terminal. Bij een live-server staat **LIVE** in het tabblad en bij het bewerken.

### Monitor

Zie live hoe het met een server gaat. Kies **Monitor openen** in het **⋯**-menu van de server, of klik op **Monitor** onder de servergegevens. Er hoeft niets op de server geïnstalleerd te worden: Coodoo leest elke paar seconden wat Linux zelf bijhoudt.

- **Tegels** bovenaan: CPU, geheugen, belasting, netwerk en de volste schijf. Oranje betekent dat het druk wordt, rood dat het bijna vol is.
- **Grafieken** van CPU, geheugen, netwerk, schijfactiviteit en belasting. Ga met de muis over een grafiek om de waarden op dat moment te zien. Kies bovenaan 5 minuten, 15 minuten of 1 uur.
- **Per kern**, **Schijven** en **Drukste processen** laten zien waar de drukte vandaan komt.
- Met **Pauzeren** staan de grafieken even stil; het meten gaat door.

De Monitor kijkt alleen en verandert niets. Hij meet zolang de tab openstaat; sluit je hem, dan stopt het meten en is de geschiedenis weg. Hij werkt op Linux-servers (Ubuntu, Debian, Forge en dergelijke).

**Als iets niet lukt**

- **De server antwoordt niet bij het openen:** na 15 seconden stopt Coodoo met wachten en sluit de verbinding. Kijk of de server aan staat en open de Monitor opnieuw.
- **Geen meting op tijd:** elke meting mag 10 seconden duren. Eén trage meting slaat Coodoo over en de grafieken gaan door. Na twee op rij stopt het meten met een melding in de tab, zodat de grafieken nooit stil blijven staan zonder uitleg.
- **De server stuurde te veel gegevens terug:** Coodoo stopt na 8 MB per meting, zodat je computer niet traag wordt.
- **Verbinding gesloten:** de server is herstart of het netwerk viel weg. Sluit de tab en open de Monitor opnieuw.
- **Geen Linux-server:** de Monitor leest bestanden die alleen Linux heeft. Op macOS, Windows of BSD krijg je een melding dat de grafieken alleen op Linux werken.
- **Een streepje (–) in plaats van een getal:** de eerste meting, of de server is net herstart. CPU en snelheden hebben twee metingen nodig; na een paar seconden staan de getallen er weer.

Een melding toont alleen de eerste regel van het antwoord van de server, zonder wachtwoorden of sleutels.

### Assistent

De assistent helpt je je server te begrijpen en te onderhouden. Je stelt een vraag in gewone woorden, bijvoorbeeld "Waarom is de site traag?" of "Hoe vol is de schijf?". De assistent (Claude) stelt dan opdrachten voor, één voor één, en legt uit wat hij vindt.

1. Zet bij **Bewerken** van de server **Agents mogen op deze server** aan. Dat staat standaard uit.
2. Kies bij de server **Assistent** (onderaan het paneel of in het **⋯**-menu). Er opent een tabblad met links een terminal op de server en rechts de chat. Heb je al een terminal op de server open, klik dan rechtsboven op het robotje: de chat komt naast die terminal, zonder nieuwe sessie. Coodoo maakt het scherm dan even leeg; wat erop stond, vind je terug door omhoog te scrollen.
3. Stel je vraag. Elke opdracht die de assistent wil uitvoeren, verschijnt als kaart met:
   - de exacte opdracht en waarom hij die wil;
   - Coodoo's eigen oordeel: **Alleen kijken** (bijvoorbeeld een log of de schijf bekijken) of **Verandert iets** (bijvoorbeeld een dienst herstarten);
   - de knoppen **Uitvoeren** en **Overslaan**.
4. Pas als je op **Uitvoeren** klikt, typt Coodoo de opdracht in de terminal links, zodat je live ziet wat er gebeurt. Die terminal blijft open: een `cd` geldt ook voor de volgende opdracht. Je kunt er ook zelf in typen. Bij een opdracht die iets verandert op een live-server vraagt Coodoo het nog een keer. Antwoord je niet binnen tien minuten, dan wordt hij niet uitgevoerd.

Veilig:

- De assistent heeft geen eigen terminal en kan niets op je computer of server zonder jouw klik.
- Coodoo blokkeert altijd opdrachten die je server onbruikbaar maken, je buitensluiten of massaal wissen: systeemmappen wissen of verplaatsen, bestanden in het hele systeem wissen (`find / -delete`), schijven formatteren of overschrijven, de server herstarten of uitzetten, SSH stoppen, poort 22 of alle binnenkomende verbindingen dichtzetten in de firewall, de rechten van systeemmappen veranderen, de SSH-toegang of gebruikers aanpassen, en een script van internet of code die Coodoo niet kan lezen (zoals `base64 -d | sh`) in een shell of interpreter stoppen. Dat geldt ook als de opdracht verstopt zit in `bash -c`, `eval`, `$(…)` of achter `sudo`, `env`, `nohup` of `xargs`. Ook sudo met een wachtwoord kan niet. Opdrachten die het netwerk van de server uitzetten, zoals `ip link set eth0 down`, `ifdown`, `nmcli networking off` of NetworkManager stoppen, weigert Coodoo ook; voor `lo` en Docker-netwerken als `docker0` mag het wel, na je klik. Een gebruiker aan een gewone groep toevoegen (`usermod -aG docker naam`) mag ook na je klik; aan een beheerdersgroep zoals `sudo` niet.
- Alleen lezen mag gewoon, ook bij gevoelige bestanden: `cat /etc/passwd` of `cat /etc/ssh/sshd_config` telt als **Alleen kijken**.
- Een opdracht die contact maakt met een andere computer dan de server zelf, zoals `curl`, `ping` of `dig` naar een webadres, telt als **Verandert iets**. De assistent zou zo tekst die hij gezien heeft in een webadres naar buiten kunnen sturen. Coodoo zegt op de kaart waarom, en je klikt eerst zelf.
- Wat een opdracht laat zien, gaat ingekort terug naar de assistent, met geheimen (zoals wachtwoorden en sleutels in een `.env`) vervangen door **REDACTED**. Ook een geheim dat in stukken binnenkomt, wordt vervangen. Geeft een opdracht heel veel uitvoer, dan bewaart Coodoo alleen het begin.
- In één terminal loopt steeds één opdracht van de assistent tegelijk; een tweede wacht niet stiekem mee, maar wordt geweigerd.
- Kan de assistent Coodoo niet bereiken, bijvoorbeeld omdat Coodoo gesloten is, dan krijgt hij één korte zin, zoals "Coodoo is not reachable. Is Coodoo still open?". Daar staat geen adres of sleutel in. Er loopt dan niets op de server.
- Sluit je de terminal, of valt de verbinding weg, terwijl een opdracht loopt, dan stopt Coodoo meteen met wachten op het antwoord.
- Letters als é en emoji in de uitvoer blijven heel, ook als ze in twee stukken binnenkomen.
- Met het klokje bovenaan zie je het **logboek** van de server: elke voorgestelde opdracht, wat jij koos en wat eruit kwam. Coodoo bewaart de laatste 2000 regels. Is één regel beschadigd, dan slaat Coodoo die over en zie je de rest gewoon.
- Gaat er iets mis, dan krijg je een melding in gewone taal, zonder geheimen en zonder volledige mappaden. Bij een gebruikslimiet of als Claude niet ingelogd is, zegt Coodoo dat ook; het gesprek blijft dan bewaard. Alleen als Claude het eerdere gesprek echt kwijt is, begint Coodoo één keer een nieuw.
- Het gesprek staat alleen op je eigen computer en alleen jij kunt het lezen. Kan Coodoo het niet lezen, dan bewaart hij het eerst als kopie (`.broken.json`) en begint hij een nieuw gesprek. Lukt die kopie niet, dan laat Coodoo het oude bestand staan. Je ziet dan een melding dat het gesprek niet bewaard wordt.

### Mappen

Houd servers en sleutels overzichtelijk met mappen, bijvoorbeeld per klant. Klik op **Map** naast **Server toevoegen** of **Sleutel maken** en geef hem een naam. Servers en sleutels hebben elk hun eigen mappen.

- **Verplaatsen**: sleep een kaart op een map, of kies in het **⋯**-menu **Naar map …**. Met **Uit de map halen**, of door hem bovenaan neer te zetten, haal je hem er weer uit.
- **Inklappen**: klik op de naam van de map. Coodoo onthoudt welke mappen dicht staan.
- **Mappen in mappen**: kies in het **⋯**-menu van een map **Nieuwe map hierin**. Een map verplaats je net als een server: sleep hem op een andere map, of kies **Naar map …**.
- **Naam wijzigen** en **Map verwijderen** staan in het **⋯**-menu van de map. Verwijderen gooit niets weg: wat erin stond, gaat een niveau omhoog.

### Veilig

- Privésleutels, passphrases en wachtwoorden staan alleen in Coodoo's kluis: versleuteld, en ze gaan mee naar je andere computers. Je kunt ze niet meer inzien en ze komen nooit als bestand op je schijf.
- De eerste keer dat je met een server verbindt, laat Coodoo zijn **vingerafdruk** zien. Klik op **Vertrouwen en verbinden**; Coodoo onthoudt hem.
- Laat een server later een andere vingerafdruk zien, dan verbindt Coodoo niet en legt hij uit waarom. Heb je de server zelf opnieuw geïnstalleerd, dan vertrouw je de nieuwe vingerafdruk in twee bewuste stappen. Zo niet, vraag het dan eerst na bij je hostingpartij: iemand kan zich voor je server uitgeven.
- **Verwijderen** haalt de server uit Coodoo; zijn sleutel blijft bij **Sleutels** staan. Op de server zelf verandert niets.
