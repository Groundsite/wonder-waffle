# Wonder Waffle — Website

Official website for **Wonder Waffle**, authentic Belgian waffles, gelato and milkshakes in Durban North.

Built with plain HTML, CSS and JavaScript — no build tools, no frameworks, no monthly hosting fees. Hosted free on GitHub Pages.

---

## Live site

Once GitHub Pages is enabled (see below), the site will be live at:

```
https://groundsite.github.io/wonder-waffle/
```

---

## File structure

```
wonder-waffle/
├── index.html          → the entire site (structure, styling and scripts)
└── images/
    ├── logo.png
    ├── favicon.png
    ├── hero-waffles.jpg
    ├── waffle-almond-caramel.jpg
    ├── waffle-biscoff-banana.jpg
    ├── waffle-lemon-meringue.jpg
    ├── waffle-cookies-cream.jpg
    ├── waffle-brownie.jpg
    ├── waffles-duo.jpg
    ├── milkshake-caramel-rooftop.jpg
    ├── milkshake-chocolate.jpg
    ├── milkshake-lineup.jpg
    └── gelato-tray.jpg
```

Every image is a real file in `images/` — nothing is embedded as base64, so the page stays fast and easy to edit.

---

## Hosting on GitHub Pages

1. Push this repo to GitHub (public repo, or private with GitHub Pro/Team for Pages support)
2. Go to **Settings → Pages**
3. Under "Branch," select `main` (or `master`) and save
4. Your site goes live in a minute or two at the URL shown above

To connect a custom domain instead of the `github.io` address, add it under the same Pages settings and update your domain's DNS records to point to GitHub Pages.

---

## Updating content

Everything lives in `index.html`. A few common edits:

**Menu items & prices**
Search for the item name (e.g. `Classic Waffle`) to find its price block. Prices are wrapped in `<span class="amt">`.

**Trading hours**
Search for `Trading Hours` — each day is its own line, no groupings, easy to update individually.

**Gallery photos**
Search for `wwGalleryTrack` to find the carousel markup, and `wwGalleryPhotos` (near the bottom of the file) for the matching lightbox array. To swap a photo:
1. Add the new image file to `images/`
2. Update both the `<img src="...">` in the gallery section and the matching entry in the `wwGalleryPhotos` array

**Contact details / social links**
Phone, WhatsApp, email and address are all in the "Visit" section. Social icons are in the footer.

**Menu, Shakes & Gelato section images**
Each card has its own `<img src="images/...">` — swap the filename to change the photo.

---

## Tech notes

- No build step — just open `index.html` in a browser to preview locally, or use a simple local server (e.g. VS Code's Live Server extension) to avoid any relative-path quirks.
- Styling uses utility classes (Tailwind-style) plus a small custom stylesheet block for the gallery carousel and lightbox.
- The gallery carousel and lightbox are handled by vanilla JavaScript at the bottom of the file — no external libraries required.

---

Site by [Groundsite](https://groundsite.github.io/skyline-coffee/#)
