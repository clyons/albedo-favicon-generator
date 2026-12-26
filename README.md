# Albedo.sh Favicon Generator

A pixel-art favicon generator for [albedo.sh](https://albedo.sh). Point the light at the globe, check the icon at real tab size on light and dark tabs, then download a 16 px PNG, a 32 px PNG, or a ready-to-use `favicon.ico`.

**[Open the generator](https://clyons.github.io/albedo-favicon-generator/)**

[![The generator: a light pad on the left, and the Outlined and Framed globes at 16 and 32 px with tab previews](outputs/preview.png)](https://clyons.github.io/albedo-favicon-generator/)

## Palette study

The favicon started with a study of the original Albedo globe. Compare colour reductions and resolutions from 256 to 32 px on black and white, with actual-size previews. [Open the interactive study](https://clyons.github.io/albedo-favicon-generator/studies/palette/)

## Two versions

- **Outlined:** a full-bleed globe with a 1 px night ring, so it holds its shape on any tab colour.
- **Framed:** a 12 px globe on a tile of night sky, the way the albedo.sh homepage shows it.

## How it works

Every pixel of the globe is a point on a sphere. For each one, the generator works out how much light hits it from your direction and maps that to a tone between the darkest and brightest colour in the albedo.sh palette (`#1B151D`, `#3A2B42`, `#8B63B0`, `#DDB3FF`, `#F6EFF8`). It then dithers with a Bayer matrix, 4×4 at 16 px and 8×8 at 32 px, so each pixel lands on exactly one of the five colours.

Circles are drawn row by row so their outlines stay smooth at both sizes. The output is exact pixels with nothing blurred. The ICO holds both the 16 px and the 32 px image, so browsers can pick the right one for the screen.

The light position is saved in the URL, so a link reproduces the same icon.

## Run locally

`index.html` is the whole app, with no build step or dependencies. Open it in a browser, or serve the folder with any static HTTP server. Hanken Grotesk loads from Google Fonts. Paper Mono is included in `fonts/`.

## Attribution

Not affiliated with albedo, just a fan. albedo and the albedo.sh design belong to their authors. The palette and the dithered-globe look come from the albedo.sh homepage.

[Paper Mono](https://github.com/paper-design/paper-mono) is © The Paper-Mono Project Authors, under the [SIL Open Font License 1.1](fonts/OFL.txt). [Hanken Grotesk](https://fonts.google.com/specimen/Hanken+Grotesk) is served by Google Fonts under the same license.
