# tokyo-night-tm

Tokyo Night Tm

A small dependency-free palette book with **20 entries** — one page each, plus a
searchable index.

## Contents

- [Midnight](entries/01-midnight.html)
- [Nord](entries/02-nord.html)
- [Dracula](entries/03-dracula.html)
- [Gruvbox](entries/04-gruvbox.html)
- [Tokyo Night](entries/05-tokyo-night.html)
- [Catppuccin](entries/06-catppuccin.html)
- [Solarized](entries/07-solarized.html)
- [One Dark](entries/08-one-dark.html)
- [Monokai](entries/09-monokai.html)
- [Rose Pine](entries/10-rose-pine.html)
- [Everforest](entries/11-everforest.html)
- [Ayu Mirage](entries/12-ayu-mirage.html)
- [Material](entries/13-material.html)
- [Night Owl](entries/14-night-owl.html)
- [Synthwave](entries/15-synthwave.html)
- [Oceanic](entries/16-oceanic.html)
- [Palenight](entries/17-palenight.html)
- [Spacegray](entries/18-spacegray.html)
- [Brooklyn](entries/19-brooklyn.html)
- [Laserwave](entries/20-laserwave.html)

## Run it

```
open index.html        # no build step, no server
```

Or serve it: `python3 -m http.server 8000`

## Layout

```
index.html          index with live search
entries/            one page per entry
data/entries.json   the data behind the pages
assets/style.css    dark theme
assets/app.js       search filter
tests/              smoke checks
```

## License

MIT — see [LICENSE](LICENSE).
