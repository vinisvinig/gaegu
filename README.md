# Gaegu

[![][Fontspector]](https://vinisvinig.github.io/gaegu/fontspector/fontspector-report.html)
[![][Universal]](https://vinisvinig.github.io/gaegu/fontspector/fontspector-report.html)

[Fontspector]: https://img.shields.io/endpoint?url=https%3A%2F%2Fvinisvinig.github.io%2Fgaegu%2Fbadges%2Foverall.json
[Universal]: https://img.shields.io/endpoint?url=https%3A%2F%2Fvinisvinig.github.io%2Fgaegu%2Fbadges%2FUniversal.json

[Fontspector report](https://vinisvinig.github.io/gaegu/fontspector/fontspector-report.html) · [Proof sheets](https://vinisvinig.github.io/gaegu/proof/)

## Description

Gaegu is a handwriting-style Korean font family designed by JIKJI SOFT, in Light, Regular and Bold. It is available on [Google Fonts](https://fonts.google.com/specimen/Gaegu).

The version on Google Fonts covers Hangul and basic Latin, but not the accented letters used in Portuguese and other Latin-script languages. This repository adds them:

`À Á Â Ã Ç È É Ê Ì Í Î Ò Ó Ô Õ Ù Ú Û à á â ã ç è é ê ì í î ò ó ô õ ù ú û`, plus the spacing grave, acute and cedilla (`` ` ``, `´`, `¸`) and the fullwidth tilde (`～`).

The new letters were drawn by hand for each weight so they match the existing Latin glyphs. All original Hangul and Latin glyphs are unchanged.

## About the sources

JIKJI SOFT never published source files for Gaegu, and Google Fonts onboarded it from compiled binaries in 2018. The sources here were made by opening those binaries in FontForge, adding the new glyphs, and converting the result to UFO. This repository is meant to serve as the upstream for the update requested in [google/fonts#9900](https://github.com/google/fonts/issues/9900).

Changes compared with the fonts currently on Google Fonts:

- Added the accented Latin glyphs listed above in all three weights.
- `usWinAscent` raised from 762 to 860 so the capital letters with a circumflex (such as Ê) are not clipped on Windows. Line spacing is unchanged: hhea and typo metrics are the same as before, and `USE_TYPO_METRICS` stays on.
- Version bumped to 1.001.

## Building

Fonts are built automatically by GitHub Actions; see the *Actions* tab for the latest build.

To build locally:

```
make build
```

This creates a virtual environment, installs the tools from `requirements.txt`, and writes the fonts to `fonts/`. To check the fonts with Google Fonts' QA tool, run `make test` (needs [fontspector](https://github.com/fonttools/fontspector)). To make proof sheets, run `make proof`.

## Changelog

- **1.001** (2026): Added accented Latin glyphs for Portuguese in Light, Regular and Bold. Raised `usWinAscent` to fit the new accents.
- **1.000** (2018): Original release by JIKJI SOFT on Google Fonts.

## License

This Font Software is licensed under the SIL Open Font License, Version 1.1. This license is available with a FAQ at https://openfontlicense.org

## Repository layout

This font repository follows the [Google Fonts project template](https://github.com/googlefonts/googlefonts-project-template).
