# Smart Band 11

For `band-212x520`, set `"band11Editor": true` in `face.json` if the band shows a smaller outline or an image from another style. Facekit packs thumbnails and outlines at the slot's full size and assigns distinct resource IDs across styles and always-on screens. Identical screens can still share a record. The setting defaults to `false`.

The band draws the history slot and its outline. Check the picker on the band after saving and switching styles.

## AQI image lists

Band 11 face 120917426783 uses flags `0x600` for an AQI list (source `5031`) with a final no-data frame at `2147483647`. Facekit writes those flags for matching lists and `0x200` otherwise, regardless of `band11Editor`.
