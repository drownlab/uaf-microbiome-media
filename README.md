# uaf-microbiome-media

Image archive for **Naturally Inspiring**, the UAF student blog formerly hosted at
`https://evolve.community.uaf.edu` (WordPress multisite, site 539).

The university decommissioned that server, so the media referenced by the posts was
mirrored here and the blog was migrated to Blogger. Served via GitHub Pages at:

```
https://drownlab.github.io/uaf-microbiome-media/
```

## Layout

Files keep their original WordPress `YYYY/MM/filename` upload paths, so an old URL

```
https://evolve.community.uaf.edu/wp-content/uploads/sites/539/2015/04/AMorgan.png
```

maps to

```
https://drownlab.github.io/uaf-microbiome-media/2015/04/AMorgan.png
```

## Contents

240 images (129 PNG, 100 JPEG, 4 GIF, ~50 MB) — every image referenced by the 123
published posts. The WordPress media library held 320 items; the 80 not referenced by
any post were not mirrored.

## One naming change

Seven macOS screenshots had **U+202F** (narrow no-break space) before `AM`/`PM` in their
filenames. The origin server only served those percent-encoded as `%E2%80%AF`. Here the
U+202F is replaced with an ASCII hyphen, matching every other file in the archive:

```
Screenshot-2024-11-04-at-1.14.09<U+202F>AM.png  ->  Screenshot-2024-11-04-at-1.14.09-AM.png
```

The migrated post bodies were rewritten to match. See `url-remaps.tsv` in the converter
repo for the exact pairs.

`.nojekyll` is present so GitHub Pages serves these as plain static files.
