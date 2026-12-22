# Web Development Laboratory — Practical Set C

Solutions for all five practicals in RU-100-01-00002-V2.

## Folder structure
- `practical-1-profile/` — HTML personal profile
- `practical-2-college-fest/` — HTML5 college fest page, gallery, media and schedule
- `practical-3-product-showcase/` — CSS Grid product cards and responsive styling
- `practical-4-marks-calculator/` — JavaScript marks calculator with validation
- `practical-5-portfolio/` — Personal portfolio for GitHub Pages deployment

Each practical is independent. Open its `index.html` in a browser. Replace sample details, images and contact information with your own before submission.

## Upload all practicals to GitHub
1. Create a public repository, for example `web-development-lab`.
2. Extract this ZIP and open a terminal in the extracted folder.
3. Run:

```bash
git init
git add .
git commit -m "Add Web Development Lab practical solutions"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/web-development-lab.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. Share the public repository URL with your teacher.

## Deploy Practical 5 with GitHub Pages
1. Push the repository to GitHub.
2. Open repository **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`, then Save.
5. Since Practical 5 is inside a subfolder, either set the Pages source to a separate repository containing its files, or copy the contents of `practical-5-portfolio/` into the repository root before enabling Pages.
6. Wait for the published URL shown on the Pages settings screen. Open it and test navigation, images and mobile layout.

Alternatively, import the repository into Netlify or Vercel and set the publish/output directory to `practical-5-portfolio`.

## Notes
- The images in Practical 1–3 are remote Unsplash image URLs. Replace them with local images if internet-free viewing is required.
- Practical 2 uses a short embedded audio source hosted online.
- All sample student data is fictional; update it before submission.
