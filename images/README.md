# Images

Drop your hero image and product photos in this folder. The site currently
uses CSS placeholder gradients instead of real photos — swap them in
`index.html` once your files are here.

The HTML/CSS comments point at these filenames:

- `images/hero.jpg` — the wide banner image at the top of the page
  (referenced in the `.hero-img` CSS comment; currently a gradient).
- `images/piece-1.jpg` — first shop item's photo (each `.thumb` in the shop
  grid is currently a plain gray placeholder; add `piece-2.jpg`,
  `piece-3.jpg`, etc. for the other pieces and give them matching names).
- `images/share-image.jpg` — the social preview image used in the
  Open Graph, Twitter card, and JSON-LD tags in `<head>` (shown when the
  page link is shared on social media/messaging apps).

None of these are wired up as real `<img>`/`background` URLs yet — the
comments in `index.html` show exactly which line to uncomment/edit once
the corresponding file is in this folder.
