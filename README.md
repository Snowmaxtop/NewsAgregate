# Dispatch

A personal market watch for video games: news, upcoming releases and Twitch trends in one app. It installs on a phone or a computer, and GitHub runs everything, so there is no server to rent or maintain.

- **News:** 14 French and English media, refreshed about every 20 minutes. Favorites, search, archive and optional notifications.
- **Releases:** a calendar of games with an announced date, picked from Steam's top 1,500 wishlists and the most followed games on IGDB. Like a game to track its players and reviews after launch.
- **Twitch:** the most-watched games now, yesterday, and over 7 or 30 days.

## Install your own copy

You need a free [GitHub](https://github.com) account and [Git](https://git-scm.com/downloads). Allow about 30 minutes.

### 1. Copy the project

On Windows, run these commands in **Git Bash**, which comes with Git.

```bash
git clone --depth 1 https://github.com/Snowmaxtop/NewsAgregate.git dispatch
cd dispatch
```

### 2. Start with empty data

This repository also holds its owner's favorites, followed games and history. Remove them, along with the old Git history:

```bash
rm -rf .git archive
rm -f dispatch-state.json push-state.json tracker.json articles.json releases.json
rm -f wishlists.json wishlist-history.json twitch.json twitch-history.json
```

The app creates these files again when it needs them.

### 3. Create your repository

1. On GitHub, [create a new repository](https://github.com/new) named `dispatch`. Make it **public** and leave it empty (no README).
2. Send your copy to it, with your own username in the address:

```bash
git init -b main
git add .
git commit -m "My Dispatch"
git remote add origin https://github.com/YOUR-USERNAME/dispatch.git
git push -u origin main
```

> **Your repository is public, so your favorites and followed games are too.** Don't save anything there that you want to keep private. GitHub's free plan needs a public repository to host the app, and gives public repositories free automatic updates.

### 4. Add your Twitch keys

The Releases and Twitch tabs need them. The news works without them.

1. Open the [Twitch developer console](https://dev.twitch.tv/console/apps). Your Twitch account needs two-factor authentication.
2. Choose **Register Your Application**. Use any name, `http://localhost` as the redirect URL, any category and the **Confidential** client type.
3. Open the application, copy its **Client ID** and create a **New Secret**.
4. In your GitHub repository, go to **Settings → Secrets and variables → Actions → New repository secret** and add both:

| Name | Value |
|---|---|
| `TWITCH_CLIENT_ID` | your Client ID |
| `TWITCH_CLIENT_SECRET` | your secret |

Never put these values in a file of the repository.

### 5. Fill the app for the first time

In the **Actions** tab, open each of these workflows and click **Run workflow**:

1. **Refresh Dispatch articles**
2. **Refresh Dispatch releases** (needs the Twitch keys)
3. **Refresh Dispatch Twitch** (needs the Twitch keys)

They then run on their own. GitHub can start scheduled runs late when it is busy.

### 6. Put the app online

1. Go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
3. After a few minutes, your app is at `https://YOUR-USERNAME.github.io/dispatch/`.

To install it, open that address on your phone and choose **Add to Home Screen** in the browser menu.

### 7. Save your favorites

Without this step, favorites stay on one device only.

1. Create a [fine-grained token](https://github.com/settings/personal-access-tokens/new). Limit it to your `dispatch` repository, with one permission: **Contents: Read and write**.
2. In Dispatch, open the settings (top right). Enter your GitHub username, `dispatch` and the token, then choose **Save & connect**.
3. Do the same on each device.

The token stays in your browser and is only sent to GitHub. When you change something, press 💾 to save it online.

### 8. Notifications (optional)

1. In the settings, choose **Turn on for this device**.
2. Copy the private key it shows and add it as a repository secret named `VAPID_PRIVATE_KEY`, as in step 4.
3. To check it, run the **Test Dispatch notification** workflow.

You get at most one notification an hour, and none between 23:00 and 07:00, Paris time.

## Make it yours

| To change | Edit |
|---|---|
| News sources | `SOURCES` in both `scripts/fetch-articles.mjs` (feed address) and `app.js` (name), with the same `id` |
| Number of Steam wishlists followed | `WISHLIST_TOP` in `scripts/fetch-releases.mjs` |
| Notification hours | `QUIET_START_H` and `QUIET_END_H` in `scripts/send-push.mjs` |
| Refresh times | the `cron` lines in `.github/workflows/` |

## Run it on your computer

You need [Node.js](https://nodejs.org) 24.

```bash
npm ci --ignore-scripts
node scripts/fetch-articles.mjs
npx serve .
```

Then open the address shown in the terminal.

This creates a `node_modules` folder. Don't add it to your repository.

## If something doesn't work

- **"No articles found":** run **Refresh Dispatch articles** in the Actions tab, wait for the green tick, then refresh the app.
- **Releases or Twitch is empty:** check the names of the two Twitch secrets, then run those workflows again.
- **Favorites don't save:** check the username, the repository name, and that the token has **Contents: Read and write**.
- **A workflow can't push:** in **Settings → Actions → General → Workflow permissions**, choose **Read and write permissions**.

## Credits

Built by [Xanthin Paris](https://www.linkedin.com/in/xanthin-paris) with the help of AI. Articles, images and game data belong to their respective media, Steam, Twitch and IGDB.
