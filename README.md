# Researcher homepage

A simple, fast academic homepage for GitHub Pages. Plain HTML and CSS, with no build step.

## Files

| File | What it is |
|---|---|
| `index.html` | The page itself. Search for `EDIT` to find the parts to change. |
| `style.css` | Colors, fonts and layout. The color variables at the top restyle the whole site (`--navy` for the sidebar, `--marigold` for the highlight). |
| `images/profile.svg` | Placeholder photo. Add your own (e.g. `images/profile.jpg`) and update the `src` in `index.html`. |
| `research/*.html` | One page per research theme, linked from the picture tiles on the home page. |
| `images/research/` | Pictures for the research themes. `name.jpg` is the home-page tile (4:3, 1600×1200). `name-banner.jpg` is the banner on that theme's page: it sits on the right at full banner height, so any shape works. Both are cropped from your figures and recoloured to the site palette. |
| `images/contours.svg` | The topographic line pattern on the sidebar. It draws itself in once when the page loads. |

Fonts are Bricolage Grotesque (name and headings) and Newsreader (text), loaded free from Google Fonts.
| `.nojekyll` | Tells GitHub to serve the files as they are (faster deploys). Keep it. |

## Things to add yourself

- `cv.pdf`: your CV, in the top folder of the repo.
- `papers/`: PDFs of your papers, if you want to host them. The publication links point here.

## Publishing

1. Upload all of these files to the top level of your `yourusername.github.io` repo
   (on github.com: **Add file → Upload files**, then drag them in, keeping the `images` folder).
2. Commit. The site appears at `https://yourusername.github.io` within a minute or two.

## Adding a publication

Copy one `<li class="pub"> … </li>` block in `index.html`, paste it at the top of the right year,
and edit it. Remove any link buttons you don't need.

## Adding or removing a research theme

1. Copy one of the files in `research/` and rename it, e.g. `research/multigrid.html`.
2. Edit its title, banner picture and text.
3. On the home page, copy one `<a class="tile">` block and point its `href` and picture at the new page.
4. Update the "Other research" tiles at the bottom of each theme page to match.
