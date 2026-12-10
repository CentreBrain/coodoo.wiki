The project map is a map of your code. It shows which files there are, what's in them, what each part does and how they connect. The agents use it to find the right spot quickly, without reading the whole project every time. That saves time and tokens.

Open the **Project map** page (button on the left).

## Map tab

- Click **Build map** (the first time) or **Rebuild**. Coodoo reads your code; this takes anywhere from a few seconds to a minute.
- The map shows files as dots in layers, with lines between files that use each other. **The core of your project** is in the middle.
- **Search** for a topic, function or file, for example *login*.
- Click a file for the details: **What's inside** (functions, parts), **Uses** (what it depends on) and **Used by**.
- If a goal made a choice about that file, it is under **Why is it like this?**. Click it for the whole decision.
- **Explain** tells you in plain language how to read the map.

The agents get the map as a tool (an MCP server) when **Use the project map** is on in **Autopilot settings**. At the top of the page you can see how often they asked the map something, and what for.

Coodoo keeps the map up to date while you work: when a file changes, it only rereads that file.

## Search by meaning

The agents find code not only by name, but also by what it does. When an agent asks *"where is the email with the new password sent"*, it also finds a function called `mailResetLink`, even though the word *password* isn't in it.

- A small AI model does this, running **on your own computer**. Your code goes nowhere.
- Coodoo downloads the model once, about 160 MB. Then it indexes your code in the background; the map and search by words already work in the meantime.
- The top of the page shows how it's going, for example **Search by meaning: on**.
- The model can't run on a Mac with an Intel chip. There, the agents search by words only.

> **Tip:** like most code, the model mainly knows English. When you search the map yourself, prefer English words, such as *login* or *payment*.

## Flows tab

A flow is a route through your code, like *Sign in* or *Upload a shift*: from where it starts (a screen, an endpoint, a command or a background job) to where it ends (the database, a service outside your code, or the screen again). That way you keep the overview as a programmer, also when the autopilot writes the code.

- Click **Make flows**. An agent reads your code and draws the most important flows, at most eight. That takes a few minutes and one agent run.
- Coodoo checks every block against your real code. A block in a file or function that does not exist is dropped. So nothing made up ends up on your screen.
- The flows are in your project, in `docs/flows/`, and go along with your commits. So they are on all your computers.

You look at a flow in two ways:

- **Flowchart**: the blocks from left to right, with lines. A solid line means *calls*, a dashed line *is handled by*: for example a request from the app that the server code handles. Drag with the mouse; zoom with the buttons or with ⌘ (Windows: Ctrl) and the scroll wheel.
- **Steps**: you walk through the flow step by step, with the code of that block at every step. **Previous** and **Next** take you on.

Click a block for the explanation, the file and the function. A block with an **orange dot** belongs to a decision (see below); there you read why it was built that way.

### Keeping them up to date

A flow remembers which version of your code it belongs to. When the files it goes through change, you see **changed** in the list and a notice above the flow. Click **Update** to have only those flows checked again.

When **Keep flows up to date** is on in [Autopilot settings](Autopilot-settings), Coodoo does that itself after every goal, for the flows whose code the goal changed. The updated flows go along with the goal's last commit.

## Decisions tab

With every goal, the developer writes down the choices that matter while planning: a choice for a library, for where something runs, for the data model or for security. Each choice has:

- **Chosen**: what it chose;
- **Why**: the reason;
- **Not chosen**: the other options, and why not;
- the **files** it concerns, and the **goal** the choice came from.

When the goal is done, Coodoo puts each choice in its own file in your project, in `docs/decisions/`, for example `docs/decisions/0042-upload-via-tauri.md`. It goes along with the goal's last commit. So it is kept, it is on all your computers and others who work on the code can read it too.

- **Search** for a word or a file.
- Click a file to see it on the map, or the file icon to open the decision itself.
- You can edit or add a decision yourself too: it is a plain Markdown file.

A goal without real choices (for example changing a text) gives no decision. Projects you already had have no decisions yet; they come with the next goals.

## Lessons tab

The team learns from mistakes. When the reviewer rejects something, or a step fails, Coodoo writes down a **lesson**. Next time the agents get those lessons, so they don't make the same mistake again.

- Here you see all lessons per project.
- **Add a lesson yourself**: tell the team something it should remember, for example *"Always use Dutch text in the interface"*. Click **Save lesson**.
- **Remove lesson** deletes a lesson that's no longer right.

The map and the lessons are stored in Coodoo's own folder, not in your repository. The decisions, on the other hand, are in your repository, in `docs/decisions/`.
