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
- **Context**: hoe vol het geheugen van de agent was bij de laatste stap.

### Context en compacteren

Een AI kan maar een beperkte hoeveelheid tekst tegelijk overzien: het **contextvenster**. Als dat vol raakt, vat de agent zijn gesprek samen (**compacteren**) zodat hij verder kan. De kaart toont hoe vaak dat gebeurde en wanneer voor het laatst. Hoe groot het venster is en wanneer er gecompacteerd wordt, stel je in bij [Instellingen → Context](App-instellingen-(NL)#context).

## Model en denkkracht

Bij **Instellingen → Agents** kies je per agent:

- **Model**: **Standaard (zoals ingesteld in de CLI)**, een model uit de lijst, of **Aangepast…** met een eigen model-ID.
- **Denkkracht** (effort): **Standaard**, **Minimaal**, **Laag**, **Gemiddeld**, **Hoog**, **Extra hoog**, **Max** of **Ultra**. Meer denkkracht geeft betere oplossingen maar duurt langer en verbruikt meer. Een stipje markeert de standaard van het model. Kan een model een niveau niet aan, dan gebruikt Coodoo het eerstvolgende lagere.

## Abonnementen

Coodoo gebruikt de abonnementen waarmee je bij Claude en Codex bent ingelogd. Hoeveel je daarvan gebruikt, zie je bovenin bij het verbruik; zie [Verbruik van je abonnementen](Statistieken-en-verbruik-(NL)#verbruik-van-je-abonnementen).
