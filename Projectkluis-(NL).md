In de projectkluis bewaar je sleutels die Coodoo nodig heeft, zoals een token voor releases, toegangssleutels voor je opslag of een API-sleutel voor een MCP-server. Open het venster **Projectkluis** (rechts).

## Een sleutel bewaren

1. Klik op **Sleutel toevoegen**.
2. Geef een naam en plak de waarde.
3. Klik op **Opslaan in kluis**.

Met **Vervangen** zet je er een nieuwe waarde in, met **Verwijderen** haal je hem weg.

## Hoe veilig is het?

- Sleutels worden **versleuteld** bewaard met de sleutelhanger van je besturingssysteem.
- Je ziet de waarde na het opslaan **nooit meer terug**, ook niet in Coodoo.
- De agents krijgen de waarden nooit. Een sleutel die je aan een MCP-server of aan je app koppelt, krijgt alleen die server of app, bij het starten.
- Waar een waarde toch in tekst zou opduiken (een logboek, een foutmelding), staat `REDACTED`.
- Een commit met een kluiswaarde erin wordt geweigerd; zie [Failsafes](Failsafes-(NL)).

## Waar je de kluis gebruikt

Overal waar Coodoo om een geheime waarde vraagt, kies je **Kies uit de kluis…** of maak je meteen een nieuwe aan met **+ Nieuwe sleutel in de kluis…**:

- bij [Release](Release-(NL)): tokens, opslagsleutels en variabelen voor de build;
- bij [MCP-servers](Plugins-en-MCP-(NL)#mcp-servers): omgevingsvariabelen en headers;
- bij [Instellingen van je app](Instellingen-van-je-app-(NL)): de sleutels uit de `.env`-bestanden van je app, bijvoorbeeld van je database of betaalprovider.
