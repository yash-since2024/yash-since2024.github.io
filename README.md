# Yash Raj Dogra: portfolio

Plain HTML, CSS and JavaScript. No build step.

## Run locally
Unzip, then run `python3 -m http.server 8000` in this folder and open http://localhost:8000

## Edit
- Text: `index.html`
- Colours: the variables at the top of `styles.css`
- Photo: `assets/images/profile.webp` (keep it square)
- Resume: replace `assets/documents/resume.pdf`
- Project screenshots: put them in `assets/images/projects/`

## Deploy
**GitHub Pages:** create a public repository named `yash-since2024.github.io`, upload the contents of this folder (so `index.html` is at the root), then check Settings > Pages (deploy from branch `main`, root). The site will be at https://yash-since2024.github.io

**Netlify:** go to https://app.netlify.com/drop and drag this folder in.

**Vercel:** push the folder to a GitHub repository, choose Add New > Project in Vercel, import it, preset "Other", then Deploy.
