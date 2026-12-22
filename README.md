# Tiny Tile Parade

Play it on the playtest site at `/play/tilehaven-trails`. This repo is published by GitHub Pages at https://sinbad-studios.github.io/ss-tilehaven-trails/ and runs inside the playtest site's frame; opened directly, it redirects there.

Pushing to `main` publishes the game (GitHub Pages, a minute or two).

The playtest shim (`<script src=".../playtest/shim.js" data-game="tilehaven-trails">`) must stay in `<head>`: it reports level progress with `window.Playtest?.progress(level, label)` and tells the playtest site when the player is active.
