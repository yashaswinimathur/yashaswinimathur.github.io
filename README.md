# Academic page (site 1)

One self-contained page, `index.html`, in the "ink" style: black and white, with a few line drawings of your work. It follows the visitor's light or dark setting, and the button in the top corner switches between them.

## Put it online
1. Create a **public** repo named `USERNAME.github.io`. The site will be served at `https://USERNAME.github.io/`.
2. Add everything in this folder (`index.html` and the `assets/` folder).
3. Turn on Pages under Settings → Pages → Deploy from branch → `main` / root.
4. Fill in `og:url` at the top, and uncomment the Scholar / DBLP / ORCID / GitHub / Notebook links once they exist.
5. For visit counts, sign up at goatcounter.com and uncomment the script at the bottom, using your code.

## Updating
- **News:** add an `<li>` at the top; keep about 6–8 items.
- **Papers:** each paper is a `<div class="paper">`. Uncomment its pills (JCSS, Slides, Talk video, Background notes) as they come. Slides and notes live in your `talks` repo, at `USERNAME.github.io/talks/...`.
- **Talks and notes:** a commented-out section is ready for when the first one is online.
- **Manuscripts:** check with co-authors before this section goes public.
- Update "Last updated" in the footer.

## The drawings
Each drawing is a small SVG written inline next to its section. The colour classes `f-ink` (ink fill), `f-bg` (paper fill) and `s-ink` (ink line) are what make them flip in dark mode.

## Adding slides
Slide PDFs live in your separate `docs` repository, named `YEAR-VENUE.pdf`, and open at
`https://yashaswinimathur.github.io/docs/YEAR-VENUE.pdf`.

1. Upload the PDF to the `docs` repository.
2. Here in `index.html`, find that paper's commented Slides link, put in the file name, and delete the `<!--` and `-->` around it.

Animated LaTeX (Beamer + `animate`) decks only play in Adobe Acrobat Reader, so their link has `download` on it (see the convex-packing paper).
To credit someone else for slides, add `<span class="credit">slides by Name</span>` after the link (see the ICC and ICARA papers).

## Folder structure
```
index.html              the page
assets/css/style.css    all styles
assets/js/theme-init.js picks light or dark before the page draws (loaded in <head>)
assets/js/main.js       the light/dark switch button
assets/images/          photo.jpg, favicon.svg
.nojekyll               tells GitHub Pages to serve files as they are
```
