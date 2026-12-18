# Designing for Public AI Literacy in Informal Learning Settings · CHI 2027 workshop site

Static site for GitHub Pages. No build step, no packages.

Live address (once published from the `design-ailiteracy.github.io` repository): https://design-ailiteracy.github.io/

## Files

- `index.html`: the whole site (text, styles, and scripts)
- `assets/favicon.svg`, `assets/link-preview.png`: browser tab icon and the image shown when the link is shared
- `assets/organizers/`: organizer headshots
- `assets/logos/`: institution and funder logos
- `assets/papers/`: accepted position papers (PDFs)
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Workshop paper

The site links to the paper by its DOI only (https://doi.org/10.1145/3856832.3871960); no PDF is hosted here.

## Everyday edits (all near the top of `index.html`, under "SITE SETTINGS")

On GitHub, open `index.html`, click the pencil icon, edit, then "Commit changes". The site updates in a minute or two.

- **Submission link:** paste it between the quotes in `const SUBMISSION_URL = "";` (must start with `https://`). The "Submit" box becomes a button.
- **Updates:** add a line to `UPDATES`. Posted updates go in date order, oldest first, with `confirmed: true`. Upcoming items use `confirmed: false` and are shown dashed at the end. The newest posted update also appears under the title as "Latest".
- **Organizer links:** fill in `link: ""` for each person in `ORGANIZERS`.
- **Accepted papers:** add entries to `ACCEPTED_PAPERS` and upload the PDFs to `assets/papers/`. The section and its menu link appear automatically once the list has one paper.

## Images (upload straight into the folders on GitHub; no code changes needed)

Open the folder on GitHub, then "Add file" > "Upload files". Use exactly these file names (lowercase).

**Headshots** in `assets/organizers/`: square crop, at least 400 × 400 px, JPG.
`gupta.jpg`, `roberts.jpg`, `long.jpg`, `belghith.jpg`, `darabipourshiraz.jpg`, `ma.jpg`.
Until a photo is uploaded, the person's initials are shown.

**Logos** in `assets/logos/`: SVG preferred, transparent background. Shown 36 px tall in the footer.
`exploratorium.svg`, `georgia-tech.svg`, `northwestern.svg`, `imls.svg`.
The logo row stays hidden until at least one logo is uploaded.

**CHI 2027 logo** in `assets/logos/`: `chi2027.svg` (or `chi2027.png`). It appears above the title, linked to the CHI 2027 website, and stays hidden until uploaded. Use the official file from the conference. If you only have PNG files, change the matching `.svg` to `.png` in the footer of `index.html`.

Check each institution's and IMLS's logo-use guidelines before posting.

## Publishing for the first time

1. In the `design-ailiteracy` GitHub organization, create a public repository named `design-ailiteracy.github.io`.
2. "Add file" > "Upload files": drag in the **contents** of this folder (`index.html`, `README.md`, `.nojekyll`, and the `assets` folder), not the zip itself. Commit.
3. Settings > Pages > Build and deployment: "Deploy from a branch", branch `main`, folder `/ (root)`. Save.

Note: `.nojekyll` starts with a dot, so your computer may hide it. It is optional for this site; the site works without it.
