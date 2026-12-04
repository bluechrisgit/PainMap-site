# PainMap-site

Public host for the PainMap Play-listing privacy policy.
Free GitHub Pages site (the main `PainMap` repo is private, which the free plan won't publish Pages from).

- Live URL (use this in Play Console): https://bluechrisgit.github.io/PainMap-site/
- `index.html` is a copy of `docs/index.html` from the private `PainMap` repo, which is rendered from `PRIVACY.md` by `./build_privacy_page.py`.

To update after a policy change:
```
cd ../PainMap
./build_privacy_page.py
cp docs/index.html ../PainMap-site/index.html
```
then commit + push here.
