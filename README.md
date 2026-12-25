# Periclase Software Website

The website for [periclasesoftware.com](https://periclasesoftware.com). It's plain HTML and CSS, so there's nothing to install or build.

## Preview it on your Mac

Run this in the project folder, then open <http://localhost:8000>. Press Control-C to stop.

```bash
python3 -m http.server
```

Opening the HTML files directly from Finder mostly works, but links between pages won't.

To see the 404 page, open <http://localhost:8000/404.html>. A wrong address shows the preview server's own plain error page instead. GitHub Pages shows ours.

## What's where

| Path | What it is |
| --- | --- |
| `index.html` | Home page, with the Games and Apps sections |
| `sumi/`, `balloon/` | One page per app |
| `contact/`, `privacy-policy/` | The other pages |
| `apps/` | Sends the previous website's `/apps` address to the home page |
| `404.html` | Shown when an address doesn't exist |
| `css/tokens.css` | Colors, fonts, and sizes |
| `css/base.css` | Defaults for plain HTML elements |
| `css/components.css` | The dock, app grid, screenshots, feature cards, and so on |
| `images/`, `fonts/` | Everything the pages load |
| `_templates/app-page.html` | The full layout for an app's page. Not part of the published site. |
| `CNAME` | Connects the site to periclasesoftware.com. Don't delete it. |
| `_config.yml` | Keeps this README off the published site |

A folder's `index.html` is what shows at that folder's address, so `contact/index.html` is `periclasesoftware.com/contact/`.

## App pages

An app's page has two versions.

- **Coming Soon** has only the icon, the name, and "Coming Soon to the App Store". Use it until the app's information can be public.
- **Full** adds a subtitle, a description, three screenshots, a Features section, the App Store badge, and a contact link. It's saved in `_templates/app-page.html` with placeholder text. Preview it at <http://localhost:8000/_templates/app-page.html>.

This repository is public, including its history. Don't commit an app's real text or screenshots until they can be public, because deleting them later doesn't remove them from the history.

### When an app's information is ready

1. Copy `_templates/app-page.html` over the app's `index.html`, such as `sumi/index.html`.
2. Replace every "App Name" with the app's name, and every `app-name` with its folder name, such as `sumi`.
3. Change both descriptions in the `<head>`. They show in search results and link previews.
4. Change `app-icon-placeholder.png` to the app's icon.
5. Replace the subtitle, the description, and the feature cards. Six cards fill two rows of three on a computer.
6. Add three portrait screenshots to `images/`, such as `sumi-screenshot-1.png`. Change each `src`, and describe what each screenshot shows in its `alt`. If they aren't 1290 × 2796, change `width` and `height` too.
7. Put the app's App Store link in the badge. If the app isn't out yet, use this line in place of the badge and leave out the contact link at the bottom:

   ```html
   <p class="app-header__status">Coming Soon to the App Store</p>
   ```

8. Search the page for "lorem" and "placeholder" to make sure nothing is left.

### Add a new app

1. Add its icon to `images/`, 512 × 512 with rounded corners, named like `sumi-icon.png`.
2. Copy an existing Coming Soon page's folder, then change its name, description, addresses, and icon.
3. In `index.html`, copy an app's `<li>` into the Games or Apps section and change its link, icon, and name.

Keep the `view-transition-name` the same on the home page and the app's page. It's what makes the icon grow into the page, like `matchedGeometryEffect` in SwiftUI.

## Change the header or footer

Every page has its own copy of the header and footer. When you change one, make the same change in every `index.html`, `404.html`, and `_templates/app-page.html`. If the site grows past about ten pages, a tool such as Eleventy can share them instead.

## Publish changes

Push to `main`, and GitHub Pages updates [periclasesoftware.com](https://periclasesoftware.com), usually within a few minutes.

Keep `/privacy-policy` working, because the apps link to it.

## License

© Periclase Software, LLC. All rights reserved. The code is public so it can be published with GitHub Pages, not for reuse.

Two things in this repository belong to others:

- The Archivo font is used under the SIL Open Font License, in `fonts/OFL.txt`.
- The App Store badge is Apple's artwork, used under its [marketing guidelines](https://developer.apple.com/app-store/marketing/guidelines/).
