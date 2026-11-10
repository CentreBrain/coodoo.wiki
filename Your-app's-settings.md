Many apps need settings that aren't in the code: a port, the address of a database, or a key from your payment provider. They live in an `.env` file. In Coodoo you fill them in without opening files yourself. Open the **Your app's settings** panel (on the right).

## What Coodoo shows

Coodoo looks in your project for `.env` files and their examples, such as `.env.example`. If a folder only has an example, Coodoo creates the `.env` for you as soon as you save.

For each setting you see its name and the explanation the agent put above it. Settings that are still empty get the label **to fill in**. The **App** panel also warns you when your app is still missing something.

## Choose per line

| Choice | When |
|---|---|
| **Enter it yourself** | Plain values without a secret, such as `PORT` or your app's name |
| **From the vault** | Keys and passwords. Pick one from the [Project vault](Project-vault) or create a new one right away |
| **Leave empty** | The app doesn't need it (yet) |

Then click **Save**.

### A key from the vault: two ways

- **Only at start** (safest, the default). The key isn't in any file. Coodoo hands it over when it starts your app, with **Start app** or when the team looks at your app. Agents never get it.
- **Also in the .env file.** Your app then also finds the key when you start it outside Coodoo. Coodoo first makes sure the file stays out of git. Note: the agents can read the file.

If a file is in git (it goes to GitHub), only the first way is possible.

## There's already a key in the file

Coodoo doesn't show a value that looks like a key. You see **Leave as it is**. With **To the vault** the value goes into the vault and Coodoo takes it out of the file; from then on Coodoo only hands it over at start.

## Linking Firebase

If your app uses Firebase, you'll see a Firebase card at the top of the window. Coodoo takes care of the keys; you don't copy or paste anything.

1. **Sign in with Google.** You sign in on Google's own sign-in page. Coodoo keeps the sign-in encrypted on this computer and never sees your password.
2. **Choose a Firebase project.** Pick an existing project or let Coodoo create a new one.
3. Coodoo adds your Android, iOS and web app to Firebase if they aren't there yet, and fetches their configuration:
   - **Keys** (API keys, `google-services.json`, `GoogleService-Info.plist`) go to the [Project vault](Project-vault). Coodoo only hands them over when it starts or builds your app.
   - **Ordinary details** like the project ID and app ID go into `.env` as plain values.
   - If your app has no Firebase settings yet, Coodoo adds the usual names to `.env.example`, so the agents know what they're called.
   - Coodoo only puts `google-services.json` and `GoogleService-Info.plist` in your project while building and removes them afterwards. If your project makes the file itself from an example, Coodoo only hands over the key.
   - The fingerprint (SHA-1) of your test builds is added to the Android app, so Google sign-in works.
4. **Server key** (only if your server or scripts use `firebase-admin`): download the service account file in the Firebase console and choose it in Coodoo. It goes into the vault without you seeing it, and Coodoo offers to move the downloaded file to the Trash. If your app asks for `GOOGLE_APPLICATION_CREDENTIALS`, Coodoo puts the file in its own folder when starting, not in your project. The service account only goes along when you click **Start app** yourself, not when the team looks at your app, runs a command or builds for the phone.

Firebase files are in `.gitignore`. Coodoo stops a commit with a Firebase key or a service account in it, even if the key isn't in the vault yet.

## On more than one computer

Which setting uses which vault key is kept in `.coodoo/env.json` (names only, never values) and goes to GitHub. The vault itself is separate on each computer. On another computer you therefore see which key is missing from the vault, and you add it there.

## New settings

When a new goal needs a key, the agent adds it to `.env.example` with an explanation above it. It then shows up in this panel by itself. Never paste a key into the chat; fill it in here.
