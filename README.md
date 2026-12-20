# Lina — the deployed app, byte for byte

Baseline captured from https://lina-qaema.surge.sh/ on 20 December 2026, exactly
as served: the shell (`index.html`), the stylesheet, the five scripts that hold
the app and its data (`lina.js`, `vendors-data.js`, `journey-data.js`,
`deed-data.js`, `checklist-data.js`), the service worker and the manifest, plus
the icons it installs.

The deployed site is the source of truth. There is no build step: these files
are what ships. Every change is a normal diff on these files, one concern at a
time, with a byte-identical copy of `index.html` and `sw.js` kept outside the
working tree before each change. The old repository `lina-qaema` holds an older
single-file bundle (417 KB inline) that is no longer what the site serves; it is
left untouched.
