# Home

This repo shows how to add pan & zoom to diagrams, images and any other tag.

!!! Warning

    This is a temporary solution until the extension API for zensical is available.
    
    This page will be updated when the new extension is available.

## Demo

- [Images](./images/largeimage.md)
- [Mermaid](./Mermaid/bigmermaid.md)

## Setup

1. Install [`mkdocs-panzoom-plugin`](https://github.com/PLAYG0N/mkdocs-panzoom) also in the github action see [custom github action](https://github.com/PLAYG0N/zensical-panzoom/blob/main/.github/workflows/docs.yml#L24)
2. Copy [panzoom.min.js](https://github.com/PLAYG0N/mkdocs-panzoom/tree/main/mkdocs_panzoom_plugin/panzoom/panzoom.min.js) and [zoompan.js](https://github.com/PLAYG0N/mkdocs-panzoom/tree/main/mkdocs_panzoom_plugin/custom/zoompan.js) into the javascripts folder.
3. Copy [panzoom.css](https://github.com/PLAYG0N/mkdocs-panzoom/tree/main/mkdocs_panzoom_plugin/custom/panzoom.css) into the stylesheets folder.
4. Update the `zensical.toml` search for `#panzoom` to identify the necessary parts
5. Copy [main.html](https://github.com/PLAYG0N/zensical-panzoom/blob/main/overrides/main.html) to the `overrides` folder
6. Update the values in `main.html` to match the config
7. After working on overrides you need to delete `.cache` and `site` [related issue](https://github.com/zensical/zensical/issues/103)

## Structure

```
|- <top level>
    |- .github
            |- docs.yml
    |- docs
        |- javascripts
            |- LICENCE
            |- panzoom.min.js
            |- zoompan.js
        |- stylesheets
            |- panzoom.css
    |- overrides
        |- main.html
    |- zensical.toml
```
