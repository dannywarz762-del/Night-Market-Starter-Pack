# QA result summary

## Technical export checks

- [x] Six sprite exports present.
- [x] Each sprite is PNG, 512 × 512, RGB (PNG-24), with embedded sRGB profile.
- [x] Four audio exports present as OGG Vorbis.
- [x] Audio exports are 44.1 kHz mono and encoded at Vorbis quality Q6.
- [x] Audio was normalized toward -14 LUFS integrated with a -1 dBTP ceiling.
- [x] Original supplied PNG and WAV files are retained in `source/`.
- [x] Manifest and export profile updated to match the package.

## Audio loudness verification

Measured with FFmpeg loudnorm analysis on the encoded OGG exports:

| File | Integrated loudness | True peak |
|---|---:|---:|
| bubble-pop | -14.05 LUFS | -1.33 dBTP |
| coin-clink | -13.99 LUFS | -6.27 dBTP |
| market-theme | -13.99 LUFS | -5.51 dBTP |
| order-bell | -14.18 LUFS | -1.00 dBTP |

## Limitations

This is a technical format/export check. A human visual review of sprite appearance and a listening review of audio quality are still recommended. Rival-team review is not included because no rival-team files were supplied.
