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

Bij **onderzoek** en **code review** mag Claude hulpagents starten. Een hulpagent krijgt één taak, geeft alleen het antwoord terug, en houdt zo het geheugen van Claude zelf vrij voor het echte werk. Er zijn twee soorten, elk op het model dat bij het werk past. Dit is de standaard:

| Soort | Model | Waarvoor | Wanneer |
|---|---|---|---|
| **Verkenner** | Haiku, het lichtste en goedkoopste | Opzoeken: "waar zit de login-code", "welke bestanden gebruiken dit" | Bij onderzoek en review |
| **Controleur** | Eén stap lichter dan Claude zelf, hooguit Sonnet | Nadenken over één afgebakend stuk: "is deze query veilig", "welke randgevallen mist deze functie" | Alleen bij review |

Claude begint altijd met een verkenner. Een controleur komt alleen in actie voor wat echt nadenken vraagt, of als een verkenner het niet zeker wist. Een hulpagent is nooit zwaarder dan Claude zelf: draait Claude op Sonnet, dan wordt de controleur Haiku.

Hulpagents zijn aan vaste grenzen gebonden:

- Ze **lezen alleen**: ze kunnen geen bestanden aanpassen en geen opdrachten uitvoeren.
- **Verkenners:** hooguit 3 tegelijk en 10 per stap. **Controleurs:** hooguit 1 tegelijk en 3 per stap. Vraagt Claude er meer, dan weigert Coodoo dat en doet Claude het zelf.
- Alleen de twee soorten van Coodoo mogen starten. Een hulpagent kan **zelf geen hulpagents starten**.
- Het **model** van een hulpagent kiest Coodoo (of jij, zie hieronder). Vraagt Claude voor een hulpagent zelf een ander model, dan weigert Coodoo die hulpagent.
- Laat Claude een hulpagent op de achtergrond doorwerken, dan telt die mee voor **tegelijk** tot hij echt klaar is.
- Kan Coodoo de vraag van Claude over een hulpagent niet lezen, dan weigert Coodoo die hulpagent.
- Standaard zijn er bij **ontwikkeling** en **design** geen hulpagents.

Op de agentkaart zie je tijdens een stap welke hulpagents bezig zijn, met hun soort en model, wat ze nu doen, en hoeveel er per soort al gebruikt zijn. In het venster **Run** staan ze ingesprongen onder de agent: wanneer ze startten, wanneer ze klaar waren en hun antwoord. Ook een geweigerde hulpagent staat daar, met de reden.

### Zelf instellen

Bij **Instellingen → Agents → Hulpagents** pas je de standaard aan. Per soort kies je:

- het **model**: **Automatisch** (de regel hierboven), **Haiku**, **Sonnet** of **Opus**. Een zwaarder model geeft betere antwoorden, maar kost meer van je abonnement;
- hoeveel er **tegelijk** mogen lopen (1 tot 5) en hoeveel **per stap** (1 tot 20);
- bij welke **rollen** ze mogen: onderzoek, review, ontwikkeling en design. Zet je alle rollen uit, dan staat die soort uit. Hulpagents lezen alleen, dus ook bij ontwikkeling zitten ze de bouwer niet in de weg.

Met de schakelaar **Hulpagents** zet je ze helemaal uit; Claude doet dan alles zelf. **Standaard herstellen** zet alles terug zoals hierboven.

### Hulpagents bij Codex

Bovenaan het blok kies je **Claude Code** of **Codex**: beide hebben hun eigen instellingen, met dezelfde standaard. Codex heeft vier soorten modellen, van zwaar naar licht: **Astra**, **Sol**, **Terra** en **Luna**. **Automatisch** zet een verkenner op Luna en een controleur één stap lichter dan Codex zelf. Is er van die soort geen model, dan kiest Coodoo een lichter model, nooit een zwaarder dan dat van Codex zelf. Is er geen geschikt model (bijvoorbeeld omdat de lijst met modellen nog niet geladen is), dan staat die soort hulpagent in die stap uit. Zo draait een hulpagent nooit vanzelf op het zware model van Codex.

Codex heeft zelf al hulpagents en zet die standaard aan, op zijn eigen zware model. Coodoo zet ze uit in elke stap waar jij geen hulpagents hebt gekozen. Coodoo schrijft zijn hulpagents als bestanden in de eigen Codex-map van het project en haalt oude bestanden van Coodoo daar weg. Bestanden die niet van Coodoo zijn, blijven staan.

Bij Codex kan Coodoo minder afdwingen dan bij Claude:

- er is geen maximum **per stap**;
- **Tegelijk** geldt voor alle soorten samen;
- een hulpagent heeft dezelfde rechten als de stap. Coodoo vraagt hem alleen te lezen, maar kan het niet tegenhouden als hij toch iets aanpast;
- de ingebouwde hulpagents van Codex kan Coodoo niet weigeren. Codex krijgt de opdracht alleen die van Coodoo te gebruiken.

In het Team-paneel en het venster **Run** zie je ook de hulpagents van Codex, met hun soort, hun antwoord en hun tokens.

## Model en denkkracht

Bij **Instellingen → Agents** kies je per agent:

- **Model**: **Standaard (zoals ingesteld in de CLI)**, een model uit de lijst, of **Aangepast…** met een eigen model-ID.
- **Denkkracht** (effort): **Standaard**, **Minimaal**, **Laag**, **Gemiddeld**, **Hoog**, **Extra hoog**, **Max** of **Ultra**. Meer denkkracht geeft betere oplossingen maar duurt langer en verbruikt meer. Een stipje markeert de standaard van het model. Kan een model een niveau niet aan, dan gebruikt Coodoo het eerstvolgende lagere.

## Abonnementen

Coodoo gebruikt de abonnementen waarmee je bij Claude en Codex bent ingelogd. Hoeveel je daarvan gebruikt, zie je bovenin bij het verbruik; zie [Verbruik van je abonnementen](Statistieken-en-verbruik-(NL)#verbruik-van-je-abonnementen).
