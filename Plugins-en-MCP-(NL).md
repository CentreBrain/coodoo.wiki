Je kunt de agents extra vaardigheden en gereedschap geven. Dat kan op twee manieren: **plugins** en **MCP-servers**.

## Plugins

Een plugin is een pakketje met vaardigheden, opdrachten of gereedschap voor een agent. Bijvoorbeeld een plugin die de agent leert een browser te besturen, of een vaste werkwijze voor code reviews.

Open het venster **Plugins** (rechts).

- Plugins gelden **per project** en **per agent**. Kies bovenin Claude of Codex.
- **In dit project** toont wat aan staat.
- Zoek bij **Zoek een plugin, bijv. playwright of review** en klik op **Aanzetten voor dit project**. **Uitzetten voor dit project** zet hem weer uit.
- **Catalogus verversen** haalt de nieuwste lijst op.
- Met **Marketplace toevoegen** voeg je een eigen bron met plugins toe, als `eigenaar/repository` of een git-adres.

Moet een marketplace bij het installeren een programma uitvoeren, dan vraagt Coodoo eerst toestemming met **Toestaan en installeren**. Zonder jouw toestemming wordt dat programma nooit uitgevoerd. Verandert het programma daarna, dan vraagt Coodoo het opnieuw.

Een marketplace-adres mag geen spaties bevatten en niet met een streepje (`-`) beginnen.

Codex kent geen plugins per project. Coodoo zet een plugin die het voor een project installeert uit in je eigen Codex-instellingen (`config.toml`) en aan voor alleen dat project. Staat die plugin in `config.toml` op een manier die Coodoo niet veilig kan aanpassen, dan verandert Coodoo niets en zie je een melding. Pas het bestand dan zelf aan.

## MCP-servers

**MCP** (Model Context Protocol) is een standaard waarmee je een agent aansluit op extra gereedschap: een browser, een database, documentatie. Een MCP-server levert dat gereedschap.

Open het venster **MCP** (rechts).

### Standaard aanwezig

| Server | Wat het doet |
|---|---|
| **defluff** | Helpt de agents heldere teksten te schrijven, zonder wollige AI-taal. Gebruikt uv; ontbreekt uv, dan zie je **uv installeren** |
| **Context7** | Geeft de agents actuele documentatie van bibliotheken en frameworks, zodat ze niet werken met verouderde kennis. Een eigen `CONTEXT7_API_KEY` is optioneel |

Verwijder je een standaardserver, dan blijft hij weg.

### Een server toevoegen

Kies een kant-en-klare (**Playwright** om een browser te besturen, **Supabase** voor je database, **n8n** voor je workflows) of **Eigen MCP-server**. Vul in:

- **Soort**: **Programma op deze computer** of **Online (adres)**;
- bij een programma: **Programma** en **Argumenten**;
- bij online: het **Adres**;
- **Omgevingsvariabelen** of **Headers**: geheime waarden kies je uit de [Projectkluis](Projectkluis-(NL));
- **Beschikbaar voor**: Claude, Codex of beide.

Klik op **Testen** om te zien of de server werkt en welk gereedschap hij biedt.

> **Tip:** De [Projectkaart](Projectkaart-(NL)) is ook een MCP-server, die Coodoo zelf aan de agents geeft. Die hoef je niet toe te voegen.

### n8n koppelen

Met **n8n** kunnen de agents in je n8n workflows zoeken, bouwen, testen en aanpassen. Je hebt n8n 2.13 of nieuwer nodig, in de cloud of op je eigen server.

1. Open in n8n **Settings → Instance-level MCP** en zet **Enable MCP access** aan.
2. Klik **Connect a client** en kopieer de **Server URL**. Plak die in Coodoo bij **Adres**. Alleen het adres van je n8n (bijvoorbeeld `https://n8n.jouwsite.nl`) mag ook: Coodoo maakt er zelf het juiste adres van.
3. Kopieer het **Access Token** en maak er bij **Authorization** een nieuwe sleutel in de [Projectkluis](Projectkluis-(NL)) van. Alleen het token is genoeg.
4. Zet in n8n bij elke workflow die de agents mogen gebruiken **Available in MCP** aan. Andere workflows zien ze niet.
5. Klik **Testen**.

Workflows archiveren, verwijderen en live zetten of stoppen kunnen de agents niet: dat blijft bij jou (zie [Failsafes](Failsafes-(NL))).

## Plugin of MCP?

Een plugin kan ook een MCP-server bevatten. Zet je bijvoorbeeld een Context7-plugin aan, dan heb je de losse MCP-server niet ook nodig. Gebruik wat het makkelijkst is; dubbel is niet nodig.
