# davidmdinh.com

Personal site. Plain static HTML/CSS in `site/`, with no build step.

## Where things live

| What | Where |
| --- | --- |
| Site source | `site/` (`index.html`, `styles.css`, `404.html`, résumé PDF) |
| Hosting | Firebase Hosting, project `my-portfolio-e7b7a` (set in `.firebaserc`) |
| Hosting config | `firebase.json` (serves the `site/` folder) |
| Domain registrar | Squarespace Domains (formerly Google Domains). **Renews every January 21; keep auto-renew on.** |
| DNS | Google Cloud DNS nameservers (`ns-cloud-c*.googledomains.com`) |

## Editing content

Everything is in `site/index.html`; styles are in `site/styles.css`.
To update the résumé, replace `site/David_Dinh_Resume.pdf` with the new file under the same name.

## Preview locally

Run from the repo root:

    python3 -m http.server -d site 8000

Open http://localhost:8000 and press Ctrl+C to stop the server.

## Deploy

### One-time setup (new machine, or if commands fail)

1. Use Node 20 or newer; the Firebase CLI exits with an error on older versions. With nvm, run `nvm install` and then `nvm use` in the repo (`.nvmrc` pins Node 22). nvm keeps global packages per Node version, so repeat step 2 after switching.
2. Install the Firebase CLI:

       npm i -g firebase-tools

3. Log in with the Google account that owns the Firebase project:

       firebase login            # or `firebase login --reauth` if the saved login expired

4. Optional: confirm this project serves the domain:

       firebase hosting:sites:list

### Every deploy

Run from the repo root (`~/repos/portfolio`):

1. Optional: deploy to a temporary preview URL and check it:

       firebase hosting:channel:deploy preview

2. Publish to davidmdinh.com:

       firebase deploy --only hosting

3. Load https://davidmdinh.com and hard-refresh (Cmd+Shift+R) to confirm. HTML is cached for 5 minutes and CSS for 1 day; see `firebase.json`.

### Rolling back

In the Firebase console, open Hosting → Release history. Pick an earlier release, open its ⋮ menu, and choose **Rollback**.

## Legacy

`config.toml`, `content/`, `themes/`, `archetypes/`, `resources/`, and `public/` are the old 2018 Hugo site. They are no longer used and can be deleted.
