# Suraj Lakshman – India-focused mobile game marketing website

A responsive, static website built with HTML, CSS and a small amount of JavaScript. It is ready for GitHub Pages hosting.

## Files
- `index.html` – homepage, services, process, market focus and About section
- `projects.html` – separate projects and case studies page
- `assets/style.css` – site styling
- `assets/script.js` – mobile navigation and current year

## Publish with GitHub Pages
1. Create or open your GitHub repository.
2. Upload the contents of this folder to the repository root (so `index.html` is at the root).
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. Your site URL will appear in the Pages settings.

For a personal site at `https://YOUR-USERNAME.github.io/`, name the repository `YOUR-USERNAME.github.io`.

## Replace the About portrait placeholder
The About section currently uses a CSS placeholder. When your cut-out portrait is ready:
1. Add the transparent PNG to `assets/` and name it `suraj-cutout.png`.
2. In `index.html`, replace the `<div class="portrait-placeholder" ...> ... </div>` block inside the About section with:

```html
<div class="portrait-image">
  <img src="assets/suraj-cutout.png" alt="Suraj Lakshman">
</div>
```

3. Add this CSS to the end of `assets/style.css`:

```css
.portrait-image {
  min-height: 390px;
  display: flex;
  align-items: end;
  justify-content: center;
  overflow: hidden;
}
.portrait-image img {
  display: block;
  width: 100%;
  max-width: 360px;
  height: auto;
  object-fit: contain;
}
```

## Before publishing
- Confirm the email address and LinkedIn URL.
- Add final research findings and campaign results only when you have verified evidence.
- The project descriptions currently identify the work as independent and in progress; update them as the work develops.
- Google Fonts are loaded from Google Fonts. The site still has system-font fallbacks if they are unavailable.
