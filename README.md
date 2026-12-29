# ShoreLIM

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-ready-F9AB00?logo=googlecolab&logoColor=white)
![Google Earth Engine](https://img.shields.io/badge/Google%20Earth%20Engine-Landsat%205%20%7C%207%20%7C%208%20%7C%209-34A853)

**ShoreLIM** is an easy-to-use Python tool for Google Colab that extracts annual shorelines from composite Landsat 5, 7, 8, and 9 imagery.

It processes the imagery over a user-defined area of interest (AOI), computes common spectral indices, and applies the marching squares algorithm to locate the shoreline at sub-pixel resolution.

## Workflow

```mermaid
flowchart TD
    A["Input polygons (AOI)"]
    B["Landsat 5, 7, 8, 9<br/>image selection"]
    C["Cloud, shadow<br/>and snow masking"]
    D["Spectral index<br/>per image"]
    E["Annual mean<br/>composite"]
    F["Otsu threshold"]
    G["Marching squares<br/>shoreline extraction"]
    H["GeoJSON export"]

    A --> B --> C --> D --> E --> F --> G --> H

    classDef io fill:#0b7285,stroke:#095c6b,color:#ffffff
    classDef gee fill:#d0ebff,stroke:#1c7ed6,color:#0b2e4f
    classDef local fill:#fff3bf,stroke:#f08c00,color:#4a2c00

    class A,H io
    class B,C,D,E gee
    class F,G local
```

Blue steps run in Google Earth Engine and yellow steps run in Colab.

## Spectral indices

| Index | Formula |
|---|---|
| NDWI | (Green − NIR) / (Green + NIR) |
| MNDWI | (Green − SWIR1) / (Green + SWIR1) |
| NDVI | (NIR − Red) / (NIR + Red) |
| AWEIsh | Blue + 2.5 Green − 1.5 (NIR + SWIR1) − 0.25 SWIR2 |
| SCoWI | Blue + 2 (Green − NIR) − 0.75 SWIR1 − 0.5 SWIR2 |

Composites can be downloaded for any of these indices. Shorelines are extracted from the **MNDWI** composites.

## Settings

| Variable | Description |
|---|---|
| `fc` | Earth Engine `FeatureCollection` with the AOI polygons, each with a numeric `id` |
| `START_YEAR`, `END_YEAR` | First and last year to process |
| `CLOUD` | Maximum cloud cover per image (%) |
| `CALC_INDICES` | Indices to compute, e.g. `{'MNDWI': True, 'NDWI': False}` |
| `FOLDER_TIFF_SAT` | Output folder in Google Drive |

## Usage

1. Open the notebook in Google Colab.
2. Mount Google Drive and sign in to Earth Engine.
3. Define the AOI polygons and the settings above.
4. Run all cells.

## Output

```text
FOLDER_TIFF_SAT/
├── MNDWI_poly1_1987.tif          annual composite (30 m)
├── MNDWI_poly1_1988.tif
├── ...
└── shorelines/
    └── shorelines_poly1.geojson  all shorelines of polygon 1
```

Each shoreline stores the polygon (`poly_id`), the year (`year`), the contour number (`contour_id`), the Otsu threshold (`otsu`), and the source image (`source`). Coordinates are in the UTM zone of the polygon.

## Notes

- Each composite covers October to August and is named after the year in which it **starts**: `1987` runs from October 1987 to August 1988.
- Contours of 1 km or shorter are discarded.
- Shorelines are not corrected for tide.

## References

- Cipolletti, M. P., Delrieux, C. A., Perillo, G. M., & Piccolo, M. C. (2012). Superresolution border segmentation and measurement in remote sensing images. *Computers & Geosciences*, 40, 87–96.
- Gorelick, N., Hancher, M., Dixon, M., Ilyushchenko, S., Thau, D., & Moore, R. (2017). Google Earth Engine: Planetary-scale geospatial analysis for everyone. *Remote Sensing of Environment*, 202, 18–27.
- Otsu, N. (1979). A threshold selection method from gray-level histograms. *IEEE Transactions on Systems, Man, and Cybernetics*, 9(1), 62–66.
