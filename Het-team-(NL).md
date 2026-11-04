Coodoo werkt met twee AI-ontwikkelaars: **Claude Code** (van Anthropic) en **Codex** (van OpenAI). Ze vullen samen vier rollen. In het venster **Team** (rechts) bepaal je wie wat doet.

## De rollen

| Rol | Wat hij doet | Standaard |
|---|---|---|
| **Ontwikkeling** (primair) | Techniek, plan en code | Claude |
| **Research** (secundair) | Onderzoekt de codebase en het web | Codex |
| **Design** | Alleen UI/UX en iconen, geen techniek | Claude |
| **Code review** | Keurt elke taak goed of af | Codex |

Klik per rol op Claude of Codex. Met **Primair en secundair wisselen** draai je ontwikkelaar en onderzoeker om.

> **Tip:** Laat de ontwikkelaar en de reviewer verschillende agents zijn. Twee verschillende AI's zien meer fouten dan één die zijn eigen werk nakijkt. Coodoo waarschuwt als je dezelfde kiest.

De rollen liggen vast zolang de autopilot draait.

## Agentkaarten

Per agent zie je:

- **Status**: wat hij nu doet (denken, lezen, bewerken, opdrachten uitvoeren, zoeken, compacteren);
- **Versie**, en een melding als er een nieuwere versie is; zie [Updates](App-instellingen-(NL)#updates);
- **Invoer** en **Uitvoer**: de tokens van dit project;
- **Kosten**: wat het werk ongeveer kostte; zie [Statistieken](Statistieken-en-verbruik-(NL));
- **Context**: hoe vol het geheugen van de agent was bij de laatste stap;
- **Hulpagents**: de tokens van zijn hulpagents, apart van die van hemzelf (alleen als hij ze gebruikte).

### Context en compacteren

Een AI kan maar een beperkte hoeveelheid tekst tegelijk overzien: het **contextvenster**. Als dat vol raakt, vat de agent zijn gesprek samen (**compacteren**) zodat hij verder kan. De kaart toont hoe vaak dat gebeurde en wanneer voor het laatst. Hoe groot het venster is en wanneer er gecompacteerd wordt, stel je in bij [Instellingen → Context](App-instellingen-(NL)#context).

## Hulpagents

Bij **onderzoek** en **code review** mag Claude hulpagents starten. Een hulpagent krijgt één vraag, bijvoorbeeld "waar zit de login-code", zoekt het antwoord op en geeft alleen dat antwoord terug. Zo blijft het geheugen van Claude zelf leeg voor het echte werk, en kan hij een paar dingen tegelijk laten uitzoeken.

Hulpagents zijn aan vaste grenzen gebonden:

- Ze **lezen alleen**: ze kunnen geen bestanden aanpassen en geen opdrachten uitvoeren.
- Ze werken op een **lichter model**, zodat ze weinig van je abonnement gebruiken.
- **Hooguit 3 tegelijk en 10 per stap.** Vraagt Claude er meer, dan weigert Coodoo dat en doet Claude het zelf.
- Een hulpagent kan **zelf geen hulpagents starten**.
- Bij **ontwikkeling** en **design** zijn er geen hulpagents: twee agents die tegelijk dezelfde bestanden aanpassen, zitten elkaar in de weg. Codex gebruikt geen hulpagents.

Op de agentkaart zie je tijdens een stap welke hulpagents bezig zijn, wat ze nu doen en hoeveel er van de 10 al gebruikt zijn. In het venster **Run** staan ze ingesprongen onder de agent: wanneer ze startten, wanneer ze klaar waren en hun antwoord. Ook een geweigerde hulpagent staat daar, met de reden.

Wil je geen hulpagents, zet ze dan uit bij **Instellingen → Agents → Hulpagents**.

## Model en denkkracht

Bij **Instellingen → Agents** kies je per agent:

- **Model**: **Standaard (zoals ingesteld in de CLI)**, een model uit de lijst, of **Aangepast…** met een eigen model-ID.
- **Denkkracht** (effort): **Standaard**, **Minimaal**, **Laag**, **Gemiddeld**, **Hoog**, **Extra hoog**, **Max** of **Ultra**. Meer denkkracht geeft betere oplossingen maar duurt langer en verbruikt meer. Een stipje markeert de standaard van het model. Kan een model een niveau niet aan, dan gebruikt Coodoo het eerstvolgende lagere.

## Abonnementen

Coodoo gebruikt de abonnementen waarmee je bij Claude en Codex bent ingelogd. Hoeveel je daarvan gebruikt, zie je bovenin bij het verbruik; zie [Verbruik van je abonnementen](Statistieken-en-verbruik-(NL)#verbruik-van-je-abonnementen).
