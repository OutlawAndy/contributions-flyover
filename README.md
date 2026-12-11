# Contributions flyover

A 3D flyover of my GitHub contribution graph, from January 2012 to today.

**Live:** https://outlawandy.github.io/contributions-flyover/

Controls: <kbd>space</kbd> pause · <kbd>←</kbd>/<kbd>→</kbd> speed · <kbd>S</kbd> night/season palette · <kbd>O</kbd> overview · <kbd>R</kbd> restart. Click the timeline to jump.

## Updating the data

A scheduled workflow runs `bin/update` daily, commits `contributions.js` when it changes, and deploys to GitHub Pages. To refresh by hand:

```sh
bin/update            # requires an authenticated gh
```

Open `index.html` directly to preview; it needs network access for Three.js.
