# Geolocation (GEOINT)

[← Back to Media & Metadata index](./README.md) · [← Document Metadata](./05-document-metadata.md)

## From EXIF

```bash
exiftool -gps:all img.jpg
exiftool -c "%.8f" -GPSLatitude -GPSLongitude img.jpg
```

Paste the coordinates directly into Google Maps to confirm.

## From visual clues (no EXIF)

Work top-down: country → region → city → street.

1. **Language/script**: signage language narrows the country/region immediately.
2. **Driving side, road markings, license plates**: confirm the country or region.
3. **Architecture, vegetation, soil colour, utility poles**: narrow the climate zone.
4. **Business names/chains**: search the exact name plus "branch locator" for a list of real addresses.
5. **Crop and zoom** into every sign, poster, and reflection — reverse-search each crop separately, not just the full image.

## Reverse image search

Google Lens, Yandex Images (often best for places/faces), Bing Visual Search, TinEye — run all, since result sets differ a lot.

## Map confirmation

```text
# No CLI tool for this — use:
# Google Maps / Street View (match the angle exactly)
# Overpass Turbo (overpass-turbo.eu) for structured queries, e.g.:
[out:json];
node["shop"="pharmacy"](around:500, LAT, LON);
out;
```

Overpass Turbo is the fastest way to confirm "business X near feature Y" (e.g. a pharmacy next to a river and a railway line).

Mapillary / KartaView: street-level imagery outside Google's coverage.

SunCalc: input a guessed location and time to check if the shadow direction/length in the photo matches.

## Historical imagery

- Google Earth Pro's time slider to see how a location looked on a specific date.
- Wayback Machine for old versions of a business's website (to confirm a since-closed shop matches the photo).

**Next:** [Decision Tree →](./07-decision-tree.md)
