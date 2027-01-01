# Smart Band 11

For `band-212x520`, set `"band11Editor": true` in `face.json` if the band shows a smaller outline or an image from another style. Facekit packs thumbnails and outlines at the slot's full size and assigns distinct resource IDs across styles and always-on screens. Identical screens can still share a record. The setting defaults to `false`.

## Device checks

Tested on Xiaomi Smart Band 11. The firmware version was not recorded.

- The history slot from Band 10 face 120917353508 (o66cn v3.1.33) showed existing steps and heart rate data on Band 11.
- A two-style face installed after the styles were given separate slot IDs. The final resource numbering and outline placement still need a device check after saving and switching styles.

## AQI image lists

Band 11 face 120917426783 uses flags `0x600` for an AQI list (source `5031`) with a final no-data frame at `2147483647`. Facekit writes those flags for matching lists and `0x200` otherwise, regardless of `band11Editor`.
