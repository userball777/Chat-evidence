# Chat Evidence Review: iPhone app

This folder is the iPhone version of the app. Put it on a free web host once, then add it to your home screen. After that it opens full-screen from its own icon and works offline. Your chats are never sent anywhere: the app is technically blocked from contacting any server.

## 1. Put it online (free, about 10 minutes, can be done on the iPhone)

These steps use GitHub Pages.

> **Important:** GitHub doesn't unzip files. Upload the seven files *inside* the zip, not the zip itself. If you upload the zip, the site won't work.

1. In the Files app, tap the .zip to unzip it. A folder appears with seven files.
2. Go to github.com in Safari and create a free account.
3. Tap **+** → **New repository**. Name it `chat-evidence`, leave it **Public**, turn on **Add README**, and tap **Create repository**.
4. Tap **Add file → Upload files**, then **choose your files**. In the picker, tap **Select** and pick all seven files from the unzipped folder: `index.html`, `sw.js`, `manifest.webmanifest`, the three `icon-…png` files and this README. Tap **Open**, then **Commit changes**.
5. Check the repository's main page lists `index.html` and the others directly, not inside a folder.
6. Open the repository's **Settings** → **Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, Branch to **main** and the folder to **/(root)**, then tap **Save**.
7. After a few minutes the Pages settings show your address, for example `https://yourname.github.io/chat-evidence/`.

If a button is missing on your phone, tap **aA** in Safari's address bar and choose **Request Desktop Website**.

The repository holds only the app's code. None of your messages ever go there. A public repository is fine for that reason. A more discreet repository name is also fine.

## 2. Install it on the iPhone

1. Open your address in **Safari**. It must be Safari, not Chrome or the GitHub app.
2. Tap **Share** → **Add to Home Screen** → **Add**.
3. Open it once from the new icon while you're online. From then on it works offline, even in flight mode.

## Using it

- Load the `.zip` WhatsApp makes when you export a chat, or the `.txt` file inside it. Export with **Attach Media** to see photos, videos and voice notes in the Full chat view.
- **Download report** opens the iPhone share sheet. Choose *Save to Files*, or send the report straight to your solicitor with Mail.
- Evidence-log notes stay on this phone, inside the app, until you clear them. Deleting the app's icon deletes them too.
- The chat itself isn't stored. Load it again each time you open the app.

## Updating

Upload the new files over the old ones in the same repository: **Add file → Upload files**, choose the same seven files, then **Commit changes**. GitHub replaces files that have the same name. The app picks up the update the next time it's opened online, so you may need to close and reopen it once.
