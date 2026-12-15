# Aira Wildcraft — catalogue storefront

Static catalogue for the Aira Wildcraft guidebook series, published by PutraWorks.Com on Google Play Books.

- **Live:** https://putraworkstrader.github.io/AiraWildcraft-Catalog/
- **Series:** Zoorassic World (76), Pet Guides (105), Insectopedia (60), PaleoInsectopedia (95) — 336 titles
- **Pages:** `index.html`, one page per series, one page per title under `books/`
- **Discovery:** `sitemap.xml` (341 URLs), `robots.txt`, IndexNow key file

## Regenerating

```
python3 zwpub/build_site.py    # index + series pages
python3 zwpub/build_books.py   # per-title pages + full sitemap
```

Both read `zwpub/site_data.json`: `{series: [{n, title, gg}]}`, where `gg` is the Google Play Books volume key.

Every title page carries schema.org `Book` JSON-LD and links straight to its Play Store listing.
