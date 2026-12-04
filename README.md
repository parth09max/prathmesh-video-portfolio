# Prathmesh portfolio

Static portfolio for GitHub Pages. There is no build step: `index.html` and `assets/` are ready to publish from the repository root. The source uses placeholder project artwork because no project thumbnails or video URLs were supplied yet.

## Publish with GitHub Pages

1. On GitHub, create a **public** empty repository named `prathmesh-video-portfolio`. Leave “Add a README” unchecked.
2. From Terminal, upload this folder:

   ```sh
   cd "/Users/prathmeshkoli/Documents/Codex/2026-12-04/he/outputs"
   git init -b main
   git add .
   git commit -m "Build Prathmesh portfolio"
   git remote add origin https://github.com/YOUR_GITHUB_USERNAME/prathmesh-video-portfolio.git
   git push -u origin main
   ```

3. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
4. GitHub will publish the page at `https://YOUR_GITHUB_USERNAME.github.io/prathmesh-video-portfolio/`. Each push to `main` automatically publishes the changes. Check the repository’s **Actions** tab for deployment status.

## Custom domain and HTTPS

After buying `prathmeshedits.com` (or another domain), open **Settings → Pages → Custom domain**, enter the domain, and save it before changing DNS. At your registrar, set the apex `@` A records to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`. For `www`, add a CNAME pointing to `YOUR_GITHUB_USERNAME.github.io` (without the repository name). DNS propagation can take up to 24 hours. Once GitHub finishes provisioning the certificate, turn on **Enforce HTTPS** under Pages settings.

## Local preview

Open `index.html` directly, or run `python3 -m http.server 8000` from this folder and visit `http://localhost:8000`.

## Replace placeholders

Update the project-card labels, links and descriptions in `index.html`; replace `assets/og-image.svg` if you want a custom social preview; and replace the “link needed” social labels with your profile URLs. The email and telephone links are already set to the details provided.
