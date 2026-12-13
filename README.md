# Kunchu's homepage

Plain HTML + Bootstrap 4 (CDN), styled after a minimal GitHub Pages homepage. No build step.

## Files
- `index.html` — the homepage
- `projects/*.html` — project write-ups
- `css/styles.css` — styles
- `imgs/profile.jpg` — profile photo (512x512, shown as a circle)
- `pdfs/Venkata_Kuncham_Resume.pdf` — one-page resume without phone number, in the same style as Arun's resume (the "resume" link points to it)

## Put it live on GitHub Pages
1. On GitHub (your account is Variiish06, display name "varish kuncham"; no Variiish06.github.io repo exists yet), create a public repo named exactly `Variiish06.github.io`.
2. Upload everything in this folder (keep `.nojekyll`), or:
   ```
   cd website
   git init && git add . && git commit -m "Homepage"
   git branch -M main
   git remote add origin https://github.com/Variiish06/Variiish06.github.io.git
   git push -u origin main
   ```
3. Repo Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. After a minute it's live at https://variiish06.github.io

## Adding a monthly note
1. Copy `notes/2026-12.html` to a new file named for the month, like `notes/2027-01.html`.
2. Change the title, date and text in it.
3. Add a line for it at the top of the list in `notes/index.html`.
