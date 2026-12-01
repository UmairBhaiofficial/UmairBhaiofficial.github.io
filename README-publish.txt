HOW TO PUBLISH THIS WEBSITE (free, GitHub Pages)

1. Replace in every .html file:  vortexexcel@gmail.com  →  your support email
2. app-ads.txt: replace pub-0000000000000000 with YOUR publisher id
   (AdMob → Settings → Account information → Publisher ID). Keep the rest of the line.
3. github.com → sign up / log in → "+" → New repository
   Repository name MUST be:   YOUR-GITHUB-USERNAME.github.io   (Public)
   (This makes app-ads.txt sit at the root, which AdMob requires.)
4. "uploading an existing file" → drag ALL files from this folder → Commit changes.
5. Settings → Pages → Source: Deploy from a branch → Branch: main / (root) → Save.
6. After 1–2 minutes your site is live:
     Home     https://YOUR-GITHUB-USERNAME.github.io/
     Privacy  https://YOUR-GITHUB-USERNAME.github.io/privacy.html
     Terms    https://YOUR-GITHUB-USERNAME.github.io/terms.html
     Help     https://YOUR-GITHUB-USERNAME.github.io/support.html
     Ads      https://YOUR-GITHUB-USERNAME.github.io/app-ads.txt
7. Use these links:
     Play Console → App content → Privacy policy      = privacy link
     Play Console → Store settings → Website           = home link (needed for app-ads.txt)
     lib/core/app_config.dart → privacyPolicyUrl       = privacy link
     AdMob → Apps → app-ads.txt → "Check for updates"  (after the app is live)
