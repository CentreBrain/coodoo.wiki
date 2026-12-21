Gebruik je dezelfde API in meer projecten? Voeg de API-doc dan één keer toe aan Coodoo. Daarna zet je hem per project aan met een schakelaar. De agents zoeken er dan in op welke endpoints en velden er zijn, in plaats van te gokken.

## Een API-doc toevoegen

1. Open het venster **API-docs** (rechts in je project), of ga naar **Instellingen → API-docs**.
2. Klik op **API-doc toevoegen**.
3. Geef een naam en plak de link.
4. Vraagt de API-doc om een sleutel? Kies bij **Sleutel** hoe je hem meestuurt en vul hem in.
5. Klik op **Ophalen en bewaren**. Coodoo haalt de API-doc meteen op en bewaart hem alleen als dat lukt.

Voeg je hem toe vanuit een project, dan staat hij voor dat project meteen aan.

De beste link is die naar het bestand zelf, vaak `openapi.json`, `openapi.yaml` of `swagger.json`. Coodoo leest OpenAPI en Swagger, en ook gewone tekst, Markdown en webpagina's. Een pagina die pas iets toont als er scripts draaien, kan hij niet lezen.

## Aanzetten voor een project

Open het project en zet de schakelaar aan in het venster **API-docs**. Een project krijgt alleen de API-docs die er aan staan. Zet je er een uit, dan haalt Coodoo hem weer uit het project.

Coodoo zet de API-docs in de map `.coodoo/api-docs` van je project. Die map gaat nooit mee in git. De agents krijgen bij elke stap te horen welke er zijn.

## Sleutels

Je kunt een sleutel op vier manieren meesturen:

| Keuze | Wanneer |
|---|---|
| **Token (Bearer)** | De API vraagt om een token of `Authorization: Bearer` |
| **Sleutel in een header** | De API noemt een header, zoals `X-API-Key` |
| **Sleutel in de link** | De link moet eindigen op iets als `?api_key=…` |
| **Gebruikersnaam en wachtwoord** | Je browser vraagt om in te loggen als je de link opent |

- De sleutel staat **versleuteld** in de kluis van Coodoo. Je ziet hem na het bewaren nooit meer terug.
- Zit er een sleutel in de link zelf, dan bewaart Coodoo dat stuk ook in de kluis. In de lijst zie je op die plek `{key1}`.
- Alleen Coodoo haalt de API-doc op. De agents krijgen de tekst, nooit de sleutel.
- De sleutel gaat alleen naar de site waarvoor je hem invulde. Verander je de link naar een andere site, dan vul je de sleutel opnieuw in.

> **Let op:** dit is de sleutel om de API-doc te **lezen**. Heeft je app zelf ook een sleutel nodig om de API te gebruiken, zet die dan bij [Instellingen van je app](Instellingen-van-je-app-(NL)).

## Bijgewerkt blijven

Is een API-doc ouder dan een dag, dan haalt Coodoo hem opnieuw op zodra een agent aan het project begint. Lukt dat niet, dan werken de agents door met de vorige versie en zie je de reden in de lijst. Met het rondje haal je hem meteen op.

## Op al je computers

De lijst en de schakelaars gaan mee naar je andere computers via `coodoo-settings`. De sleutels gaan versleuteld mee als je computers gekoppeld zijn; zie [Projectkluis](Projectkluis-(NL)#op-meer-computers). Zijn ze niet gekoppeld, dan vraagt Coodoo je de sleutel daar één keer in te vullen.
