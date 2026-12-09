# Portfolio

Static portfolio site for Mohd Altaf, built as a single HTML page.

## Live portfolio

https://updated-portfolio-beryl-ten.vercel.app

## Edit the portfolio

- Update page content, styles, and links in `index.html`.
- Replace `assets/profile.jpeg` to update the hero profile photo.
- Case study content is in the `caseStudies` object near the bottom of the file.
- Add verified project details, working links, and approved testimonials. Do not publish private information or unverified outcome claims.
- Add the GitHub profile and resume only after their public URLs or files are ready.

## Preview locally

Open `index.html` in a browser, or run a local static server from the repository root:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy with Vercel

1. Import this GitHub repository from the Vercel dashboard.
2. Select the repository root as the project root. This is a static HTML site; no build command is required.
3. Deploy, then use the generated public URL in your LinkedIn post or messages to recruiters.