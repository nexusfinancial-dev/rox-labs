# ROX Labs — Official GitHub Pages & App Distribution Site

## Quick 2-Step Publish to GitHub Pages (100% Free)
1. Create a public GitHub repository named **`rox-labs`** under your GitHub account (`nexusfinancial-dev`):
   - https://github.com/new (Repository name: `rox-labs`, Public, do not initialize with README)
2. Push this folder and enable GitHub Pages:
   ```powershell
   Set-Location 'C:\VideoAgent\rox-labs-site'
   git remote add origin https://github.com/nexusfinancial-dev/rox-labs.git
   git push -u origin main
   ```
   Then open **Settings → Pages → Source: `Deploy from a branch` → Branch: `main` / `(root)` → Save**.

Your live URLs for all app stores will be:
- Landing & Direct APK Downloads: `https://nexusfinancial-dev.github.io/rox-labs/`
- VYPE Privacy Policy: `https://nexusfinancial-dev.github.io/rox-labs/privacy-vype.html`
- VEXE Privacy Policy: `https://nexusfinancial-dev.github.io/rox-labs/privacy-vexe.html`
- VORA Privacy Policy: `https://nexusfinancial-dev.github.io/rox-labs/privacy-vora.html`
