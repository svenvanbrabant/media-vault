# Media Vault (hosted)

Static single-page app: scans barcodes, looks up book/movie/game details, saves your catalog to `media-vault.json` in your own Google Drive.

## 1. Publish on GitHub Pages
1. Create a new public repo `media-vault` on your GitHub account.
2. Upload `index.html` to the repo root.
3. Settings → Pages → Deploy from branch → `main` / root.
4. Your app will be at `https://svenvanbrabant.github.io/media-vault/`

## 2. Google Drive sync (one time, ~10 min)
1. console.cloud.google.com → create a project.
2. APIs & Services → Library → enable **Google Drive API**.
3. Google Auth platform → set up: External, add your own Google account as a test user.
4. Clients → Create client → **Web application**. Authorised JavaScript origin: `https://svenvanbrabant.github.io` (no path, no trailing slash).
5. Copy the Client ID, open the app → ⋯ → paste it → **Connect / sync Google Drive**.
The app only requests the `drive.file` scope, so it can only see the file it created. Use the same Client ID on each device.

## 3. Optional API keys (⋯ → Settings)
- Movies: free key from themoviedb.org (Settings → API).
- Games: free key from rawg.io/apidocs.
Books need no key.

## Optional: sync with GitHub instead of Google Drive
1. Create a **private** repo (e.g. `media-vault-data`) with "Add a README" ticked. Keep it separate from the public site repo, otherwise your collection would be public.
2. GitHub → Settings → Developer settings → Fine-grained tokens → generate a token. Repository access: only that repo. Permissions: **Contents → Read and write**.
3. In the app: ⋯ → enter `owner/repo` and the token → **Use GitHub for sync**. Repeat on each device (the token is stored in that browser only).
