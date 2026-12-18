POCKETBOOK - your money tracking app
====================================

What's in this folder
  index.html             the app
  sw.js                  lets the app open offline
  manifest.webmanifest   app name, colours and icon for the home screen
  icons/                 home-screen icons
  vendor/xlsx.full.min.js  reads Money Manager Excel exports

Put it online (free, one time, about 10 minutes) with GitHub Pages
  1. Sign in at github.com (create a free account if needed).
  2. Click + (top right) > New repository. Name it "pocketbook", set it to Public, click Create.
  3. On the new repo page, click "uploading an existing file". Drag in EVERYTHING inside this
     folder (index.html, sw.js, manifest.webmanifest, README.txt and the icons and vendor folders). Click Commit changes.
  4. Go to Settings > Pages. Under "Branch", choose "main" and "/ (root)", then Save.
  5. After a minute or two the page shows your link, like https://YOURNAME.github.io/pocketbook/

Install it on your iPhone
  1. Open that link in Safari (it must be Safari).
  2. Tap Share > Add to Home Screen > Add.
  3. Open Pocketbook from the home-screen icon, and ONLY add data there.
     (Safari and the home-screen app keep separate storage on iPhone.)

Your data
  - Everything stays on your phone. Nothing is sent to GitHub or anywhere else.
    The repo only holds the app's code, never your transactions.
  - Back up from Settings > Back up now, and save the file to Files, iCloud or Google Drive.
  - Deleting the home-screen icon deletes the app's data, so back up first.

Updating the app later
  Upload the new files to the same repo, replacing the old ones, and change VERSION at the
  top of sw.js (e.g. pocketbook-v2). Your data on the phone is not affected.
