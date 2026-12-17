# Gorilla Pistol – Quest app package

This folder is the game as an installable web app. Meta's Bubblewrap tool turns it into an APK
that opens straight into VR (no menu, no browser bar).

I could not build the APK for you: it needs the Android SDK, which isn't available where I work.
The steps below take about 15 minutes.

## 1. Put the folder online (HTTPS, at the root of its own address)
The easiest free options are Netlify (drag the folder onto app.netlify.com/drop) or Cloudflare Pages.
Use one that gives you your own address, e.g. https://gorilla-pistol.netlify.app, because
`/.well-known/assetlinks.json` has to be at the root of that address.
(GitHub Pages only works for a "yourname.github.io" site, not for a project path like yourname.github.io/repo.)

Open that address in the Quest Browser once to make sure the game works.

## 2. Build the APK (on a PC with Node.js 18+)
```
npm install --global @meta-quest/bubblewrap-cli
mkdir gorilla-pistol-apk && cd gorilla-pistol-apk
bubblewrap init --manifest=https://YOUR-ADDRESS/manifest.webmanifest --metaquest
```
- When it asks for the app mode, choose **immersive** (this is what launches straight into VR).
- Let it create a signing key and write down the passwords.
- Say **no** to Horizon Billing.
- Meta's guide lists creating an app in the Meta Developer Dashboard as a prerequisite. If init asks
  for an application ID, create one there first.

```
bubblewrap build
```
This produces `app-release-signed.apk`.

## 3. Link the app to your website (required)
The app will not launch VR unless the website confirms it belongs to the app.
1. Get your key's SHA-256 fingerprint:
   `keytool -list -v -keystore android.keystore -alias android` (use the alias you chose)
2. Edit `.well-known/assetlinks.json` in this folder: put in the Android package name
   (shown in `twa-manifest.json`) and that SHA-256 fingerprint.
3. Upload the folder again and check that
   https://YOUR-ADDRESS/.well-known/assetlinks.json opens.

## 4. Install on the Quest
Turn on developer mode for your Quest, connect it to the PC, then:
```
adb install app-release-signed.apk
```
The app shows up under Unknown Sources in your library. Opening it goes straight into VR.

## Notes
- Opening the app icon counts as the tap that browsers require before starting VR.
- In a normal browser the game still shows its start menu.
- If you change the game, bump `C='gorilla-pistol-v1'` in `sw.js` so Quests pick up the new files.
