# Data Science Portfolio

A responsive, dark, minimalist static portfolio site with sections for profile, experience,
projects, skills, education and contact. It is designed to be hosted on GitHub Pages, with
separate Streamlit applications linked from the Interactive Lab section.

## Preview locally
Open `index.html` in a browser. For a local web server:
```bash
python -m http.server 8000
```
Then visit http://localhost:8000.

## Deploy the portfolio on GitHub Pages
1. Create a GitHub repository (for example `data-science-portfolio`).
2. Upload `index.html` and `styles.css` to the repository root.
3. In repository Settings → Pages, select deploy from the `main` branch and `/ (root)`.
4. Your site will be published at the GitHub Pages URL shown there.

## Connect your Streamlit apps
1. Deploy each Streamlit app separately (for example on Streamlit Community Cloud).
2. In `index.html`, find the `<!-- INTERACTIVE LAB -->` section (id `apps`).
3. Replace each placeholder `href="#"` with the corresponding app URL and edit the app title/description.
4. You can use Streamlit's embed option or simply link to each app. The current cards open the app in the same tab.

## Personal details to verify
- The display name is intentionally left as `Full name`, matching the selection supplied.
- Contact email and professional history were taken from the supplied CV.
- The CV identifies the PhD as 2019–2024 and the later pasted CV text says “PhD (Drop-out)”; the site uses “PhD studies (not completed)” to avoid implying a completed doctorate.
- GitHub and LinkedIn links were not present in the CV, so they have not been invented.
- Project cards summarize work described in the CV; add public demos/repositories only where you have permission to share them.
