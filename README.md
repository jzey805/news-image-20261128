# Sum up 28 November 2026 world news in one image

Entry for make.fun bounty "Sum up 28 November's world news in one image"
($100, ends 30 Nov 2026 00:00 UTC).

## What the image shows

A newspaper-style front page, 1024x1024, dated Saturday 28 November 2026:

1. **Taiwan** — votes in 22 local races; 19.6m voters, nuclear referendum
   on the ballot; China sends 33 warplanes and 8 warships around the island.
2. **Afghanistan, Kunar** — blast by a school kills 10, wounds 110, mostly
   children; blast at a mining-explosives depot.
3. **Russia / Ukraine** — Russia says it downed 1,246 Ukrainian drones
   overnight, a record claim; Ukraine says Russia launched 162 drones.
4. **Australia, Victoria** — conservatives win a landslide, ending 12 years
   of Labor government; Jess Wilson to become premier.
5. Also today: Spain votes Sunday in a snap election, polls put the
   conservative PP ahead; US Thanksgiving storm leaves 400,000+ without
   power, Pennsylvania worst hit.

## How it works

`main.py` (Python 3, stdlib only, no network) copies the bundled
`asset.png` to `/output/entry.png`. Running it twice writes identical bytes.

```sh
python3 main.py
python3 main.py
sha256sum /output/entry.png  # same hash both times
```

`asset.png` was drawn locally with Pillow from the headlines above;
`render.py` in this folder is the drawing script, kept for transparency.
It is not needed to run the entry.
