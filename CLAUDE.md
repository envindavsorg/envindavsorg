# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A GitHub profile repository: `README.md` is rendered at the top of https://github.com/envindavsorg. There is no application code or CI, and nothing to build, lint or test. A change is live as soon as it lands on `main`.

`README.md` is entirely hand-written, in all-lowercase English. Older history contains hundreds of `github-actions[bot]` commits from a WakaTime stats block that has since been removed.

## Header image

`assets/header-light.svg` and `assets/header-dark.svg` are the same drawing (orbits, avatar, name) with different colours, swapped by the `<picture>` element in `README.md`: change both together.

- The root `<svg>` has `width="100%"`, a fixed height and deliberately **no `viewBox`**. Orbits and avatar are centred with nested `<svg x="50%">`, so on a phone the orbits are cropped instead of everything shrinking. Only the name has its own nested `viewBox`, so it scales down when the column is narrower than 350px (GitHub leaves 308px on a 390px phone).
- GitHub loads no external files or fonts in SVGs: the name is Geist Pixel Square converted to paths, and the avatar is a base64 288px JPEG in the `<image>` tag. It does not follow GitHub avatar changes; replace the base64 in both files.
- GitHub cannot put a background behind README text, which is why the orbits stop at the header.

GitHub's standalone Markdown API (`gh api markdown`) wraps the `<img>` inside `<picture>` in a link, which makes the dark variant look broken in local previews. Real repository pages do not do this.
