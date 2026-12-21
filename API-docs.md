Do you use the same API in several projects? Add the API doc to Coodoo once. Then switch it on per project. The agents look up which endpoints and fields there are, instead of guessing.

## Adding an API doc

1. Open the **API docs** panel (on the right in your project), or go to **Settings → API docs**.
2. Click **Add API doc**.
3. Give it a name and paste the link.
4. Does the API doc ask for a key? Choose under **Key** how to send it along and enter it.
5. Click **Fetch and save**. Coodoo fetches the API doc right away and only saves it when that works.

If you add it from a project, it is switched on for that project right away.

The best link is the one to the file itself, often `openapi.json`, `openapi.yaml` or `swagger.json`. Coodoo reads OpenAPI and Swagger, and also plain text, Markdown and web pages. It can't read a page that only shows something once its scripts run.

## Switching it on for a project

Open the project and turn on the switch in the **API docs** panel. A project only gets the API docs that are on for it. Switch one off and Coodoo takes it out of the project again.

Coodoo puts the API docs in the `.coodoo/api-docs` folder of your project. That folder never goes into git. The agents are told at every step which ones there are.

## Keys

There are four ways to send a key along:

| Choice | When |
|---|---|
| **Token (Bearer)** | The API asks for a token or `Authorization: Bearer` |
| **Key in a header** | The API names a header, such as `X-API-Key` |
| **Key in the link** | The link has to end in something like `?api_key=…` |
| **Username and password** | Your browser asks you to log in when you open the link |

- The key is kept **encrypted** in Coodoo's vault. You never see it again after saving.
- If there is a key in the link itself, Coodoo keeps that part in the vault too. The list shows `{key1}` in its place.
- Only Coodoo fetches the API doc. The agents get the text, never the key.
- The key only goes to the site you entered it for. If you change the link to another site, you enter the key again.

> **Note:** this is the key to **read** the API doc. If your app needs a key of its own to use the API, put that in [App settings](Your-app's-settings).

## Staying up to date

When an API doc is more than a day old, Coodoo fetches it again as soon as an agent starts on the project. If that fails, the agents carry on with the previous version and the list shows the reason. The round arrow fetches it right away.

## On all your computers

The list and the switches go along to your other computers through `coodoo-settings`. The keys go along encrypted when your computers are linked; see [Project vault](Project-vault#on-more-computers). If they aren't linked, Coodoo asks you to enter the key there once.
