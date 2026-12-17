Coodoo doet het werk met twee AI-programma's en GitHub. Hieronder staat wat er op je computer moet staan en hoe je alles koppelt. Je hoeft dit maar één keer te doen.

## In het kort

| Wat | Waarvoor | Verplicht? |
|---|---|---|
| **Claude Code** (de CLI) | Een van de twee AI-ontwikkelaars | Minstens één van de twee |
| **Codex** (de CLI) | De andere AI-ontwikkelaar | Minstens één van de twee |
| **Een GitHub-account** | Hier staat je code | Ja |
| **git** | Versiebeheer, gebruikt door Coodoo | Ja |
| **Een account voor Coodoo** | Om de app te gebruiken | Ja |

> **Tip:** Met maar één van de twee agents werkt Coodoo ook. Dan doet die agent alle rollen. Met beide krijg je het meeste: de een bouwt, de ander keurt.

## Stap 1: inloggen

Bij de eerste start log je in met je **account**: je e-mailadres en wachtwoord. Gebruik je tweestapsverificatie, dan vraagt Coodoo daarna de code uit je authenticator-app (of een herstelcode). Je wachtwoord bewaart Coodoo nooit; alleen de inlog zelf staat versleuteld op deze computer, zodat je niet elke keer opnieuw hoeft in te loggen.

Lukt inloggen niet, dan zie je *E-mailadres of wachtwoord klopt niet*. Zolang je niet bent ingelogd, toont Coodoo alleen het inlogscherm. Je account zie je later terug bij **Instellingen → Account**.

### Werken met AI

Na het inloggen laat Coodoo één keer de **AI-disclaimer** zien. Daarin staat dat AI fouten kan maken, dat je zelf controleert wat het team maakt, en dat Coodoo en CentreBrain niet aansprakelijk zijn voor die fouten. Vink aan dat je dit begrijpt en klik op **Akkoord**. Zonder akkoord kan het team niet starten. Je leest de tekst later terug bij **Instellingen → Algemeen → AI**. Verandert de tekst wezenlijk, dan vraagt Coodoo je akkoord nog één keer.

## Stap 2: Claude Code en Codex

Coodoo zoekt de programma's zelf op de gebruikelijke plekken. Op het dashboard zie je meteen of ze gevonden zijn.

- Niet gevonden? Klik op het dashboard op **Installeren**, of bij **Instellingen → Agents** op **Claude Code installeren** of **Codex installeren**. Coodoo gebruikt de officiële installer van Anthropic of OpenAI. Je hebt geen beheerderswachtwoord nodig en hoeft geen terminal te openen. Daarna zoekt Coodoo de agent vanzelf opnieuw.
- Liever zelf? Onder de knop staat de opdracht die je in een terminal kunt plakken. Klik daarna op **Opnieuw zoeken**.
- Staat het programma op een ongewone plek, vul dan bij **Instellingen → Agents → Geavanceerd** het **Pad naar CLI** in.

**Git** zoekt Coodoo ook zelf. Op Windows zet Coodoo het zelf klaar als het ontbreekt: een draagbare Git van Git for Windows, in de eigen map van Coodoo en zonder beheerderswachtwoord. Op een Mac opent Coodoo het venster van Apple; klik daar op **Installeer**. Op Linux installeer je Git met het pakketbeheer, bijvoorbeeld `sudo apt install git`.

**Als iets niet lukt**

- **Geen internet of GitHub geeft geen antwoord:** controleer je verbinding en klik later opnieuw op **Installeren**. Er is dan niets geïnstalleerd.
- **GitHub meldt dat de limiet bereikt is:** GitHub beantwoordt per uur maar een beperkt aantal vragen. De melding zegt hoe lang je moet wachten.
- **De download van Git klopt niet:** Coodoo vergelijkt elke download met het controlegetal van Git for Windows. Klopt dat niet, dan wist Coodoo de download en installeert het niets. Is er geen controlegetal, dan downloadt Coodoo niets. Je oude Git blijft staan. Probeer het later opnieuw.
- **De installatie duurde te lang:** na 10 minuten stopt Coodoo de installer, en alles wat die gestart had. Probeer het opnieuw, liefst met een snellere verbinding.
- **Curl ontbreekt (Mac en Linux):** de installer van de agents heeft het programma curl nodig, en Claude Code ook bash. Installeer die met het pakketbeheer en klik opnieuw op **Installeren**.
- **PowerShell start niet (Windows):** Coodoo kan de installer dan niet draaien. Plak de opdracht onder de knop zelf in een terminal en klik daarna op **Opnieuw zoeken**.
- **Wat zei de installer?** Bij een agent staan de laatste regels onder **Wat de installer zei**. Bij Git staat de melding op het welkomstscherm: houd de muis op de regel Git. Tokens en wachtwoorden haalt Coodoo eruit, en je thuismap staat er als `~`, zodat je de tekst veilig kunt delen.
- Twee keer klikken start geen tweede installatie: Coodoo wacht op de installatie die al loopt.

## Stap 3: inloggen bij de agents

Klik rechtsboven op het poppetje (**Accounts**).

1. Klik bij Claude op **Inloggen**. Je browser opent; log in met je Claude-abonnement.
2. Krijg je een code te zien, plak die dan bij **Plak hier de code uit de browser**.
3. Doe hetzelfde voor Codex met je ChatGPT-account.

Afmelden kan op dezelfde plek met **Afmelden**.

## Stap 4: GitHub koppelen

Coodoo werkt met een **fine-grained token** van GitHub: een sleutel die alleen mag wat Coodoo nodig heeft.

1. Ga naar **Accounts** en klik bij GitHub op **Token aanmaken**. GitHub opent met de juiste rechten al ingevuld.
2. Kies voor welke repositories het token geldt en maak het aan.
3. Kopieer het token, plak het bij **Plak het token hier** en klik op **Verbinden**.

Het token wordt bewaard in de sleutelhanger van je besturingssysteem, niet in een bestand. De agents kunnen er nooit bij. Verloopt het token binnenkort, dan krijg je twee weken van tevoren een melding; je vervangt het met **Token vervangen**.

> **Over Administration:** het token krijgt ook **Administration (lezen en schrijven)**. Coodoo gebruikt dat alleen om de regels van je [flow](GitHub-pull,-merge-en-flow-(NL)) op GitHub te zetten en om [Dependabot aan te zetten](Dashboard-(NL)); de [failsafes](Failsafes-(NL)) laten niets anders toe. Het token zelf kan daarmee wel een repository verwijderen, dus deel het nooit. Coodoo bewaart het versleuteld en de agents kunnen er niet bij. Gebruik je geen flow en zet je Dependabot zelf aan op GitHub, dan mag je deze permissie weglaten.

> **Over Pages:** met **Pages (lezen en schrijven)** zet Coodoo je project als website op [GitHub Pages](GitHub-pull,-merge-en-flow-(NL)#github-pages) en werkt het hem bij. Gebruik je dat niet, dan mag je deze permissie weglaten.

### Organisaties

Een fine-grained token geldt voor één eigenaar: je eigen account óf één organisatie. Werk je ook aan repositories van een organisatie (zoals een bedrijf), geef die organisatie dan een eigen token:

1. Ga naar **Accounts**. Klik onder GitHub, bij **Organisaties**, op **Organisatie toevoegen**.
2. Vul de naam van de organisatie in en klik op **Token aanmaken**. GitHub opent met de organisatie als *Resource owner* en de rechten al ingevuld. Kies **All repositories**.
3. Plak het token en klik op **Opslaan**. Coodoo controleert of het token bij de repositories van die organisatie kan.

Daarna kiest Coodoo per repository zelf het juiste token: voor klonen, pushen, pull requests, het dashboard en releases. Ook deze tokens staan versleuteld op je computer en verschijnen nergens in logs.

## Controleren of alles werkt

Open een project en ga naar de **GitHub**-pagina, tab **Instellingen**. Bij **Rechten op GitHub** klik je op **Controleren**. Coodoo test of het je repository kan lezen, kan pushen, pull requests en issues kan gebruiken en Dependabot kan lezen. Zie je overal een vinkje, dan ben je klaar.

## Daarna

Ga verder met [Je eerste project](Je-eerste-project-(NL)).
