# Prathmesh portfolio

Static portfolio for Prathmesh, a freelance video editor and motion designer. There is no build step: `index.html` and `assets/` publish directly from the repository root. The site uses a cinematic black-and-red aesthetic with personal portraits. The All Work section leads with ADI_02 (showreel), Edit Like MMH and Product Market Fit (short form), and AS_01 (motion graphics), followed by 5 podcast intros and 1 long-form edit. Each card is categorized and filterable by format.

LinkedIn experience: Freelance Video Editor (Oct 2026–present, remote) and Senior Video Editor at WhyMedia — Podcast Production & Creative Studio (Oct 2025–Oct 2026, full-time, Bengaluru).

## Live site and automatic deployment

The site is deployed through GitHub Pages from the `main` branch root. A push to `main` automatically starts a new deployment.

Repository: <https://github.com/parth09max/prathmesh-video-portfolio>

Live site: <https://parth09max.github.io/prathmesh-video-portfolio/>

To publish edits from this local checkout, install GitHub CLI if needed and authenticate it once:

```sh
brew install gh
gh auth login
gh auth setup-git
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

Update project-card labels, links and descriptions in `index.html`; replace `assets/prathmesh-hero.jpeg` to customize the social preview; and replace the Instagram and YouTube / Behance placeholders with your profile URLs. Project videos are embedded responsively with lazy-loaded 16:9 iframes. The hero uses one optimized JPEG portrait at `assets/prathmesh-hero.jpeg`; the About panel uses a red monogram graphic. The email, LinkedIn and telephone links are set to the details provided.
