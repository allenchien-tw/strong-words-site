# strong-words-site

Public support and privacy pages for the **Strong Words** app.

Static HTML only — no build step, no dependencies, no external requests. Both Apple and Google
require a publicly reachable privacy policy URL before an app can be submitted for review; these
pages satisfy that at zero cost via GitHub Pages.

The app's source lives in a separate private repository. Nothing here exposes it.

## One site, both platforms

**These pages serve the App Store and Google Play simultaneously. Do not create a second site for
Android.**

Both platforms ship from the same codebase with identical behaviour — fully offline, no account, no
network requests — so a single privacy policy describes both accurately. Page content is deliberately
platform-neutral: device-specific instructions name iOS *and* Android, and nothing refers to one
store alone.

| Requirement | App Store | Google Play |
| --- | --- | --- |
| Privacy policy URL | required | required |
| Support contact | support URL | support **email** required, website optional |
| Data disclosure form | App Privacy | Data safety |

When adding Android, point the Play Console privacy policy field at the same `privacy.html` /
`privacy-zh.html` URLs. Keep new content platform-neutral, or split it per platform inside the page
the way the text-to-speech FAQ does.

## Pages

| File | Purpose | Used as |
| --- | --- | --- |
| `index.html` | Support page, FAQ, contact | `supportUrl` (both locales) |
| `privacy.html` | Privacy policy, English | `privacyPolicyUrl` for `en-US` |
| `privacy-zh.html` | Privacy policy, Traditional Chinese | `privacyPolicyUrl` for `zh-Hant` |

These URLs are referenced from `store.config.json` in the app repository and pushed to App Store
Connect with `npm run metadata:push`.

## Publishing

This repository **must be public** — GitHub Pages on a private repository requires a paid plan, and
Apple must be able to reach the privacy policy URL without signing in.

1. Create a new **public** repository named `strong-words-site` under the `allenchien-tw` account.
2. From this directory:

   ```bash
   git init
   git add .
   git commit -m "feat: support and privacy pages"
   git branch -M main
   git remote add origin https://github.com/allenchien-tw/strong-words-site.git
   git push -u origin main
   ```

3. In the repository's **Settings → Pages**, set Source to `Deploy from a branch`, branch `main`,
   folder `/ (root)`. Save.
4. Wait for the first deployment, then confirm the pages load in a private browsing window (no
   sign-in) at:

   - <https://allenchien-tw.github.io/strong-words-site/>
   - <https://allenchien-tw.github.io/strong-words-site/privacy.html>
   - <https://allenchien-tw.github.io/strong-words-site/privacy-zh.html>

## Contact address

The public support address shown on all three pages is `mindcraft9988@gmail.com`.

This is deliberately **not** the Apple Developer account address (`allen8823@icloud.com`). Publishing
an Apple ID invites targeted phishing, and Apple does not require the two to match. To change the
public address later, update it in `index.html`, `privacy.html`, and `privacy-zh.html`.

## Accuracy

The privacy policy states that the app collects no data, makes no network requests, and contains no
third-party analytics, advertising, or tracking SDKs. This was verified against the app source: no
`fetch`, `axios`, `XMLHttpRequest`, or `WebSocket` calls, and no analytics or crash-reporting
dependencies.

**If the app ever gains a backend, analytics, or ads, update the policy before that version ships.**
