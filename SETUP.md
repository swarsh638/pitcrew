# PitCrew: home-screen app (no APK)

PitCrew installs from Chrome as a normal app icon. There's no APK file, so Family Safety doesn't block it.

## Part 1: Put it online with GitHub Pages (free, about 5 minutes)
1. On your laptop, go to https://github.com and sign in (swarsh638).
2. Click **+ → New repository**. Name it **`pitcrew`**, select **Public**, and click **Create repository**.
3. Click **"uploading an existing file"**, drag in **all the files from this folder**, then click **Commit changes**.
4. Open the repo's **Settings → Pages**. Under Source choose **Deploy from a branch**, set Branch to **main** and the folder to **/(root)**, then click **Save**.
5. Wait 1–2 minutes. Your app is now live at **https://swarsh638.github.io/pitcrew/**

At this point it runs in **demo mode**, with data only on one phone. Do Part 2 so the team syncs.

## Part 2: Connect the team with Firebase (free, about 10 minutes, one time)
1. Go to https://console.firebase.google.com, click **Add project**, name it `pitcrew` (Analytics can be off), and create it.
2. Click the **Web** icon `</>` to add a web app. Nickname: `pitcrew-web`. Click **Register**.
3. Firebase shows a `firebaseConfig` with `apiKey`, `authDomain`, `projectId` and `appId`. Copy those 4 values into **`firebase-config.js`**, replacing the PASTE_… text. On GitHub you can do this by clicking the file, then the ✏️ pencil, then **Commit**.
4. Go to **Build → Authentication → Get started → Sign-in method → Anonymous → Enable**.
5. In **Authentication → Settings → Authorized domains**, click **Add domain** and enter `swarsh638.github.io`.
6. Go to **Build → Firestore Database → Create database**. Location: **asia-south1 (Mumbai)**. Choose **production mode**.
7. In Firestore, open the **Rules** tab, paste in everything from **`firestore.rules`**, and click **Publish**.

This uses the free Spark plan, so no card is needed. It also uses the same database layout as the Android version, so the APK can join the same team later.

## Part 3: Install on phones
1. Open **https://swarsh638.github.io/pitcrew/** in **Chrome** on the phone.
2. Tap **⋮ → Install app** (or **Add to Home screen**). PitCrew appears with its own icon and opens full screen.
3. **Swarsh:** choose **Create team**. You're the captain. In the Team tab, tap **Copy invite** and send it on WhatsApp.
4. **Teammates:** install the same way, choose **Join team** and enter the code.
5. Tap **Turn on notifications** when the app shows it.

## How notifications work in the home-screen app
- Reminders, the daily "Today's work" alert (7:30 am by default, changeable in the Team tab), new tasks and announcements arrive as **phone notifications while PitCrew is open or recently used**.
- When the app has been closed for a long time, the alerts arrive as soon as you open it.
- Pop-ups while the app is fully closed would need a paid push server, or the APK version, which needs a parent to allow it once.

## Updating the app
Upload changed files to the GitHub repo again. Phones pick up the new version the next time they open the app.
