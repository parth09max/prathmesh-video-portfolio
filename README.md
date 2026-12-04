# Prathmesh portfolio

Static portfolio for a freelance video editor and motion designer. There is no build step: `index.html` and `assets/` publish directly from the repository root. Project artwork and video URLs are placeholders until project links and thumbnails are supplied.

## Live site and automatic deployment

The site is deployed through GitHub Pages from the `main` branch root. A push to `main` automatically starts a new deployment.

Repository: <https://github.com/parth09max/prathmesh-video-portfolio>

Live site: <https://parth09max.github.io/prathmesh-video-portfolio/>

To publish edits from this local checkout, authenticate GitHub CLI once, then run:

```sh
gh auth login
gh auth setup-git
git branch --set-upstream-to=origin/main main
```

For each update:

```sh
git add .
git commit -m "Update portfolio"
git push
```

To get another local copy:

```sh
git clone https://github.com/parth09max/prathmesh-video-portfolio.git
cd prathmesh-video-portfolio
```

## Custom domain and HTTPS

1. In the repository, open **Settings → Pages → Custom domain**, enter `prathmeshedits.com`, and save it before changing DNS.
2. At the domain registrar, set the apex (`@`) A records to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`.
3. To support `www.prathmeshedits.com`, add a CNAME record for `www` pointing to `parth09max.github.io` (without the repository name).
4. Allow DNS time to propagate. When GitHub finishes provisioning the certificate, enable **Enforce HTTPS** in **Settings → Pages**.

## Local preview

Open `index.html` directly, or run `python3 -m http.server 8000` from this folder and visit `http://localhost:8000`.

## Replace placeholders

Update the project-card labels, links and descriptions in `index.html`; replace `assets/og-image.svg` to customize the social preview; and replace the “link needed” social labels with your profile URLs. The email and telephone links are set to the details provided.
