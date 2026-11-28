PATHFINDER - CAREER HUB  |  PLAY STORE PACKAGE v1 (first release)
Fix for: Misleading Claims policy - "Missing Source Link for Government Information"

WHAT IS IN v1
- Official source link (full web address) at the top of every government job page
- "Not a government app" notice + official links on every screen
- New page: Official sources and disclaimer (Home > "Official sources and disclaimer")
- Store description rewritten with sources + disclaimer (store-listing.txt)

FILES
Web app (upload together, same folder, to your web host)
  index.html, manifest.webmanifest, sw.js, icons/
  (If you already have your own icons/manifest/sw.js, keep yours.)
Play Console
  privacy-policy.html          host online, paste its URL in Play Console
  store-listing.txt            title, short + full description, checklist
  play-assets/app-icon-512.png
  play-assets/feature-graphic-1024x500.png
Screenshots: not included. Take 4-8 from the running app on your phone.
NOT INCLUDED: the .aab file. Build it with PWABuilder (or the tool you used before).

STEPS
1. HOST: upload the web app files + privacy-policy.html to GitHub Pages/Netlify.
   Open the app URL in Chrome and test: Home > Official sources opens without error.
2. BUILD AAB: pwabuilder.com > enter app URL > Package for stores > Android.
   Package ID e.g. com.harish.pathfinder. Version code 1 for the first release (raise it by 1 for every later update).
   Choose Google Play (.aab). Keep the signing key file + password safe (needed for every later update).
   Use the same package ID and signing key for all later updates, or Play will reject them.
3. STORE LISTING: Grow > Store presence > Main store listing.
   Paste text from store-listing.txt. Replace <PASTE YOUR HOSTED PRIVACY POLICY URL HERE>.
   Upload icon, feature graphic, screenshots.
4. APP CONTENT: Privacy policy = hosted URL (a web page, not PDF/doc).
   Government apps = "not a government app".
5. RELEASE: Production > Create new release > upload .aab > release notes
   ("Added official source links and a not-a-government-app disclaimer") > send for review.
6. APPEAL: Policy status > the issue > Submit an appeal. Mention the in-app source links,
   store description sources and disclaimer. Waiting time shown: 5-8 days.

BEFORE YOU SUBMIT - CHECKLIST
[ ] Official sources page opens (Home pill and footer link)
[ ] A government job page shows the Official source box at the top
[ ] Store description contains the disclaimer and the source URLs
[ ] Privacy policy URL works in a browser and is pasted in Play Console + listing
[ ] Version code is 1 (first release)
[ ] Screenshots show the new disclaimer/sources (recommended)

NOTES
- Salaries, dates and rules in the app are approximate. Re-check them against official sites
  before each update.
- Contact email used in the app and policy: hb07021998@gmail.com
