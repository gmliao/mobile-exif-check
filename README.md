# Mobile EXIF GPS Checker

A single-page tool to find out whether your mobile browser preserves EXIF GPS data when uploading photos via HTML `<input type="file">`.

**Live**: https://gmliao.github.io/mobile-exif-check/

## Why

Browsers — especially iOS Safari — sometimes strip GPS coordinates from photos at upload time. The behavior differs between:

- **Fresh camera capture** via `<input type="file" capture="environment">`
- **Picking from gallery** via `<input type="file">` (no capture attribute)

If you're building a location-aware web app (check-in, geo-tagged uploads, mapping), you need to know which path preserves EXIF on your target devices.

## Usage

1. Open the page on the mobile browser you want to test.
2. Tap **Take new photo** to test the camera-capture path.
3. Tap **Choose from gallery** to test the gallery-picker path.
4. Read the result:
   - ✅ **GPS PRESENT** — browser preserved EXIF coords.
   - ⚠️ **EXIF present but GPS stripped** — partial strip (other EXIF intact).
   - ❌ **No EXIF at all** — full strip.

## Privacy

100% client-side. The photo is parsed in the browser; nothing is sent to any server. No tracking, no analytics, no cookies.

## Stack

- Vanilla HTML / CSS / JS
- [`exifr`](https://github.com/MikeKovarik/exifr) for EXIF parsing (via jsDelivr CDN)
- Hosted on GitHub Pages

## License

MIT
