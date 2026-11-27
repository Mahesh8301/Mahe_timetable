# Setting up your Timetable app

This takes about 30 minutes, and everything is free. You'll need a Google account for Firebase and an email address for GitHub. Do the steps on a laptop. You only need your phone at the end.

**What each piece does**
- **Firebase** (by Google) stores your reschedules, cancellations and extra classes, and handles your sign-in.
- **GitHub Pages** hosts the app at a web address like `https://yourname.github.io/timetable/`.
- **Your phone and laptop** install the app from that address.

**The files in the folder**

| File | What it is |
|---|---|
| `index.html` | The timetable itself: same courses, views and design as before |
| `firebase-config.js` | Where you paste your Firebase keys (step 5) |
| `firestore.rules` | The security rules that make sure only you can edit (step 3) |
| `sw.js` | Lets the app work offline |
| `manifest.webmanifest` + 5 `.png` files | The app's name and icon |
| `SETUP.md` | This guide |

Unzip the folder somewhere you can find it, like your Desktop.

---

## Step 1: Create a Firebase project

1. Go to **https://console.firebase.google.com** and sign in with your Google account.
2. Click **Create a project** (or **Add project**).
3. Name it `timetable` and click **Continue**. Accept the terms if Firebase asks.
4. If Firebase offers **Gemini** or **Google Analytics**, turn both off. You don't need them.
5. Click **Create project**, wait for it to finish, then click **Continue**.

You stay on the free **Spark** plan. Don't add a billing account.

## Step 2: Turn on sign-in and create your account

1. In the left menu, open **Build → Authentication** (or **Security → Authentication**), then click **Get started**.
2. On the **Sign-in method** tab, click **Email/Password**. Switch on the **first** toggle only and click **Save**.
3. Go to the **Users** tab and click **Add user**. Enter your email and a password you'll remember, then click **Add user**.
   - This is the only account that can edit. It doesn't send any email, so any address you own is fine.
4. Your new user appears in the list with a **User UID**, a long code like `Xy7Qk2…`. Hover over it, click the copy icon, and keep it handy for step 3.

## Step 3: Create the database and lock it to your account

1. In the left menu, open **Build → Firestore Database** and click **Create database**.
2. If Firebase asks for an edition, pick **Standard**.
3. For **Location**, choose **asia-south1 (Mumbai)**. You can't change this later.
4. Choose **Start in production mode** and click **Create**.
5. When the database opens, go to the **Rules** tab.
6. Open `firestore.rules` from your folder in a plain text editor (Notepad on Windows, or open it in your browser on Mac). Copy everything in it.
7. In Firebase, delete everything in the rules box and paste your copy.
8. In the pasted text, replace `PASTE_YOUR_UID_HERE` with the User UID you copied in step 2. Keep the quote marks around it. The line should look like this:
   ```
   && request.auth.uid == "Xy7Qk2abc123...";
   ```
9. Click **Publish**.

> With these rules, anyone who has your app link can *view* your schedule changes, but only your account can *make* them. To hide them from everyone else too, change `allow read: if true;` to
> `allow read: if request.auth != null && request.auth.uid == "YOUR_UID";` and publish again. You'll then need to sign in on each device before your changes appear.

## Step 4: Get your web keys

1. Click the **gear icon ⚙ → Project settings** (top-left, next to "Project Overview").
2. Under **Your apps**, click the **web icon `</>`**.
3. For the nickname, enter `timetable`. **Don't** tick "Also set up Firebase Hosting". Click **Register app**.
4. Firebase shows some code. Find the block that starts with `const firebaseConfig = {` and ends with `};`. It has six lines: `apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId` and `appId`.
5. Leave this page open. You'll paste these values in step 5. (You can find them again any time under Project settings → Your apps.)

You can ignore the "npm install firebase" instructions. The app already loads Firebase.

## Step 5: Put the app online with GitHub Pages

**Create the site**
1. Go to **https://github.com** and click **Sign up**. Your username becomes part of the app's address, so choose a short one.
2. Once you're signed in, click the **+** (top-right) → **New repository**.
3. For the repository name, enter `timetable`. Set it to **Public** (free GitHub Pages needs a public repository). Click **Create repository**.
4. On the next page, click the **uploading an existing file** link.
5. Open your unzipped folder, select **all the files inside it** (Ctrl+A / Cmd+A), and drag them onto the GitHub page. Drag the files themselves, not the folder.
6. Scroll down and click **Commit changes**.

**Paste your keys**
7. In the file list, click `firebase-config.js`, then click the **pencil icon ✏️** (Edit) at the top right of the file.
8. Replace each `PASTE_…` value with the matching value from step 4. For example:
   ```js
   apiKey: "AIzaSyB3…",
   authDomain: "timetable-1a2b3.firebaseapp.com",
   projectId: "timetable-1a2b3",
   ```
   Keep the quote marks and the commas. Editing on GitHub avoids the "curly quotes" that Mac TextEdit or Word can sneak in, which would break the file.
9. Click **Commit changes…** → **Commit changes**.

**Switch on hosting**
10. Go to the repository's **Settings** tab → **Pages** (in the left menu).
11. Under **Build and deployment → Source**, choose **Deploy from a branch**. Under **Branch**, choose **main** and **/ (root)**, then click **Save**.
12. Wait 1–2 minutes and refresh the page. A link appears at the top: **`https://YOUR-USERNAME.github.io/timetable/`**. That's your app.

Open the link on your laptop. Under "Schedule changes" you should see **"Synced across your devices · Sign in to edit"**.
- If it says **"cloud sync isn't set up yet"**, there's a mistake in `firebase-config.js`. Check the quotes and commas, then refresh after a minute.

> Your Firebase keys are visible in a public repository. That's normal: Firebase web keys are designed to be public. Your Firestore rules from step 3 are what stop anyone else from editing.

## Step 6: Install the app

Open your app link **while you're online**. This is also when the app saves itself for offline use.

**Android (Chrome)**
1. Open the link in Chrome.
2. Tap **Install app** at the top of the page, or open the **⋮** menu → **Add to Home screen** → **Install**.
3. The timetable icon appears on your home screen and in your app drawer.

**iPhone (Safari)**
1. Open the link in **Safari**. Other browsers can't install apps on iPhone.
2. Tap the **Share** button (the square with an arrow; on newer iOS it may be under the **⋯** menu).
3. Scroll down and tap **Add to Home Screen**. If you see **Open as Web App**, keep it switched on. Then tap **Add**.

**Laptop (Chrome or Edge)**
1. Open the link.
2. Click **Install app** at the top-right of the timetable page, or click the **install icon** at the right end of the address bar.
   - In Chrome, you can also use **⋮ → Cast, save and share → Install page as app**.
   - In Edge, you can also use **… → Apps → Install this site as an app**.
3. The app opens in its own window and shows up in your Start menu, Dock or Launchpad.

Each installed app opens in its own window with your icon and no browser address bar.

## Step 7: Sign in once on each device

1. Open the installed app.
2. Tap **Sign in to edit** (next to "Schedule changes"). You can also tap any class or **+ Add class**.
3. Enter the email and password from step 2.

You stay signed in after that. On iPhone, the home-screen app keeps its own storage separate from Safari, so sign in **inside the installed app**.

**Check that sync works:** cancel a class on your laptop. Within a few seconds it should show as cancelled on your phone. Then tap **Undo**.

---

## Everyday use

- **Offline:** the timetable, course details and your latest changes all work without internet. If you're signed in, you can even make changes offline. They show as "Offline. Your changes will sync when you're back online" and upload automatically when you reconnect.
- **Signing out:** use **Sign out** next to "Schedule changes". The app then shows your schedule read-only.
- **Changes from the old timetable page:** these don't carry over automatically. Re-enter any you made there, using **Reschedule**, **Cancel** or **+ Add class**.

## If you change the app later

1. On GitHub, open the file, click the pencil icon ✏️, make your edit and commit. You can also use **Add file → Upload files** to replace a file.
2. **Also** edit `sw.js` and change `const VERSION = "tt-v1";` to `"tt-v2"`, then `"tt-v3"` the next time, and so on. This tells every device to fetch the new version.
3. Open the app once and close it. The update shows up the next time you open it.

## Troubleshooting

| What you see | What to do |
|---|---|
| "Cloud sync isn't set up yet" | `firebase-config.js` still has `PASTE_…` values or a typo. Check that every value is in straight quotes `"like this"` and every line except the last ends with a comma. |
| "Email/Password sign-in isn't turned on" | Redo step 2.2. |
| "That email or password isn't right" | Use the account from step 2. If you forgot the password, open Firebase → Authentication → Users → **⋮** next to your user → **Reset password**, or delete the user and add it again. If you add it again, it gets a **new UID**, so update your rules (step 3.8). |
| "Couldn't save: this account isn't allowed to edit" | The UID in your Firestore rules doesn't match your user. Copy it again from Authentication → Users, paste it into the Rules tab, and click **Publish**. |
| GitHub link shows "404" | Wait a few minutes after step 5.11. Check that `index.html` sits at the top level of the repository, not inside a folder. |
| No "Install" option | Make sure you're on the `https://…github.io` link, not a file opened from your computer. On iPhone, use Safari. |
| Phone still shows the old version | Close the app fully and open it again. If that doesn't work, check that you changed `VERSION` in `sw.js`. |
