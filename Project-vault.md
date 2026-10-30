The project vault holds keys that Coodoo needs, like a token for releases, access keys for your storage or an API key for an MCP server. Open the **Project vault** panel (on the right).

## Storing a key

1. Click **Add key**.
2. Give it a name and paste the value.
3. Click **Save in vault**.

**Replace** puts in a new value, and **Remove** deletes it.

## How safe is it?

- Keys are stored **encrypted** using your operating system's keychain.
- Once saved, you **never see the value again**, not even in Coodoo.
- The agents never get the values. A key you link to an MCP server or to your app goes only to that server or app, when it starts.
- If a value would still show up in text (a log, an error message), you see `REDACTED` instead.
- A commit that contains a vault value is refused; see [Failsafes](Failsafes).

## Where you use the vault

Anywhere Coodoo asks for a secret value, choose **Pick from the vault…** or create a new one right away with **+ New key in the vault…**:

- in [Release](Release): tokens, storage keys and variables for the build;
- in [MCP servers](Plugins-and-MCP#mcp-servers): environment variables and headers;
- in [Your app's settings](Your-app's-settings): the keys from your app's `.env` files, for example for your database or payment provider.
