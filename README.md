# NetWorth Pro

A private, encrypted net worth tracker. It's a static site: no server, no database, no account. Data is encrypted in the browser with a key derived from your master password.

## Deploy to GitHub Pages

1. Create a new repository on GitHub, for example `networth-pro`.
2. Upload every file in this folder to the repository root (drag and drop works). Keep `.nojekyll` and the `.github` folder.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Push to `main` (or open the **Actions** tab and run "Deploy to GitHub Pages"). The site goes live at `https://<your-username>.github.io/<repo-name>/`.

The app uses only relative paths, so it works from a project subpath without changes.

## Files

    index.html             App shell, with a Content Security Policy
    css/style.css          Light, dark and AMOLED themes, layout
    js/theme.js            Applies the theme before first paint
    js/app.js              Vault, encryption, screens, PDF report, price lookups
    sw.js                  Offline cache for the app shell
    manifest.webmanifest   Installable as an app on phones and desktops
    icons/icon.svg         App icon
    .nojekyll              Stops GitHub from processing the files with Jekyll
    .github/workflows/     Automatic deployment on push

## Notes

- **HTTPS:** GitHub Pages serves over HTTPS, which the encryption requires.
- **Security headers:** GitHub Pages can't set HTTP headers, so the Content Security Policy is in a `<meta>` tag. Frame-blocking headers such as `X-Frame-Options` aren't available there.
- **Live prices:** mutual fund NAVs come from mfapi.in automatically. Stock prices need an endpoint you control, set in Settings. Only symbols or scheme codes leave the device.
- **Master password:** if you forget it, the data cannot be recovered. Keep encrypted backups (Settings → Export encrypted backup).
- **Reports:** Settings → Export PDF report uses the browser's print dialog. Choose "Save as PDF."
