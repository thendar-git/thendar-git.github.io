# thendar-git.github.io

Games by Thendar Games (contact: thendar-games@gmail.com), served by GitHub Pages at https://thendar-git.github.io.

- `index.html`: the splash page, with a button to the games page.
- `games/`: the list of games, one card each. It and the splash use `assets/home.css`, which loads after `style.css`.
- `word-jungle/`: Word Jungle's page, its images (`img/`) and its privacy policy (`privacy/`, linked from Play Console and from the app). It is hidden from the games page for now; its tile is commented out in `games/index.html`.
- `Space_Jargon/`: Space Jargon's page and its images (`img/`). Its theme is `assets/space-jargon.css`, which loads after `style.css`. Its privacy policy is in `privacy/`, a copy of the one on the Google Sites page. Its terms of service are in `terms/`.
- `space-jargon-jr/`: Space Jargon Jr's page, its images (`img/`) its privacy policy (`privacy/`) and its terms of service (`terms/`). Its bright theme is `assets/space-jargon-jr.css`, which loads after `style.css`.
- `chalkline-pool/`: Chalkline Pool's page, its images (`img/`), its privacy policy (`privacy/`) and its terms of service (`terms/`). Its theme is `assets/chalkline-pool.css`, which loads after `style.css`. The game is not on Google Play yet, so the page and tile say "Coming soon".
- `privacy/`: forwards to `/word-jungle/privacy/`, the policy's first address.
- `app-ads.txt`: AdMob's authorized-seller file for every game. It must stay at the site root.
- `assets/`: the shared stylesheet and site icons.

## Adding a game

1. Make a folder named after the game (e.g. `my-game/`) with its `index.html`, `img/` and `privacy/index.html`. Copying `word-jungle/` is the quickest start.
2. Add a tile for it in `games/index.html`: copy an existing `<li>` and change the link, images and text. The feature image is 1024×500.
3. If the game shows AdMob ads under a different publisher ID, add its line to `app-ads.txt`.

Plain HTML and CSS with no build step. Edit a file, push to `main`, and Pages republishes in about a minute.

Browsers keep `assets/style.css` for up to 10 minutes. After changing it, bump the `?v=` number in every page's stylesheet link so visitors get the new version at once.
