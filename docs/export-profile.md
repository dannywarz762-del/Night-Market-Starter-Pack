# Export profile

| Setting | Sprites | Audio |
|---|---|---|
| Format | PNG-24 | OGG Vorbis |
| Size / sample rate | 512 × 512 px | 44.1 kHz, mono |
| Colour / level | sRGB (embedded profile) | Target -14 LUFS integrated; true peak at or below -1 dBTP |
| Compression | Lossless | Q6 |
| File name | asset_vNN_status_export.png | asset_vNN_status_export.ogg |
| Destination | `exports/` | `exports/` |
| Tool and version | Pillow 11.3.0; LittleCMS sRGB profile | FFmpeg 7.1.5; libvorbis |

## Export notes

- The supplied pack contained the six 1024 × 1024 RGBA PNGs and four 48 kHz mono WAVs in `exports/`; it did not contain separate source assets in `source/`.
- The original supplied PNG and WAV files have been retained in `source/` as `_v01_source` files.
- The approved exports in `exports/` are resized RGB PNG-24 files and OGG Vorbis audio files.
- PNG resizing used Lanczos resampling. PNG exports are lossless and include an embedded sRGB ICC profile.
- Audio was resampled to 44.1 kHz mono, encoded as OGG Vorbis Q6, and loudness-normalized toward -14 LUFS with a -1 dBTP ceiling.
