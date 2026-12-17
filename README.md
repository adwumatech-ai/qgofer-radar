# qgofer-radar

Read-only dashboard of what Ghana's radio says about a set of target brands: profiles, hits (with verbatim
quotes, station and time) and draft outreach messages per social platform.

This repo holds only the static site. It contains no data and no secrets. The page loads public JSON from an S3
bucket, which is updated from Claude Code by `publish.py` in the private qgofer-command repo.

- Open the site via GitHub Pages for this repo.
- Deep links: `#<brand-slug>/<tab>`, for example `#ato-forson/twitter`.
- Radio transcripts are produced automatically and can contain errors. Quotes are shown as transcribed.

`index.html` is generated. Do not edit it here.
