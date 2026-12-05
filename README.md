# Tia Jones author website

The official site for *Champion of Thorns* is served by GitHub Pages from the root of `main` at [tiajonesbooks.com](https://tiajonesbooks.com/).

## Preview

Run `python3 -m http.server 8000 --bind 127.0.0.1` from the repository root and open [the local site](http://127.0.0.1:8000/). The pages use static HTML, CSS, locally hosted fonts, and a small script for the field guide.

## Site content

- `index.html` contains the interactive claiming mark, temporary cover, book and publication details, Averen field guide, and author profile.
- `reviews/index.html` serves the reader room at the existing `/reviews/` address. Add a book-specific review link when its listing can be verified.
- `assets/claiming-mark-bookmarks.pdf` is a US Letter sheet with two 2 × 6 inch bookmarks. The two WebP previews come from the print file.
- `assets/tressa-wrist.webp` and its smaller version show the resting mark. The seven-point artwork in `assets/claiming-light.svg` aligns with the ink in both crops.
- `assets/field-guide.js` adds keyboard-operable tabs and entry-specific links. The HTML also exposes each entry as a standalone section.
- `assets/fonts/` contains Cormorant Garamond and DM Sans with their open font licenses.

The claiming mark and the two manuscript quotations follow the author-supplied chapter four description. The synopsis follows Tia’s corrected description. The publication date is tentative, and the ISBN comes from her November update. [Author’s publication notes](https://www.goodreads.com/topic/show/24884495-new-book-champion-of-thorns-by-tia-jones)

Image briefs are recorded in [ASSET-PROMPTS.md](ASSET-PROMPTS.md).
