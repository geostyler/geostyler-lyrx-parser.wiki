Welcome to the geostyler-lyrx-parser wiki!

# Known differences with the legacy lyrx2sld

...and the bridge-style project (https://github.com/camptocamp/lyrx2sld):

## lyrx to Geostyler

- dasharray are now array, and not anymore strings
- wellKnownName with zero values are represented like that `0` and not anymore like that `0.0`
- graphicFillMargin can have rounding differences, like `[118, 44, -109, -36]` can be `[118, 45, -109, -35]` 
