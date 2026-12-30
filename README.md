# shoreLIM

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

## Requirements

- A Google account with Google Drive
- A [Google Earth Engine](https://earthengine.google.com/) account and project
- Python packages: `earthengine-api`, `geemap`, `geopandas`, `numpy`, `rasterio`, `requests`, `scikit-image`, `shapely`, and GDAL

If Colab reports a missing package, install it in a new cell, for example:

```python
!pip install rasterio geemap
```

## Quick start

1. Open `shoreLIM_code.ipynb` in Google Colab.
2. Run the import cell and mount Google Drive.
3. Sign in to Earth Engine with your own project:

   ```python
   ee.Authenticate()
   ee.Initialize(project='ee-YOURuser')
   ```

4. Set the path to your AOI, a Shapefile or GeoJSON with one or more polygons:

   ```python
   shp_path = r"/content/drive/MyDrive/YOURfolder/YOUR_AOI.geojson"
   ```

   The file must have a defined coordinate system. It is converted to WGS84, and the polygons are numbered 1, 2, 3... in the order of the file.

5. Edit the parameters below and run the remaining cells.

## Parameters

| Parameter | Description | Example |
|---|---|---|
| `FOLDER_TIFF_SAT` | Google Drive folder for the composites and shorelines | `'/content/drive/MyDrive/YOURfolder'` |
| `START_YEAR` | First year | `1987` |
| `END_YEAR` | Last year (included) | `2020` |
| `CLOUD` | Images with this cloud cover (%) or more are excluded | `30` |
| `CALC_INDICES` | Spectral indices to compute | `{'MNDWI': True, 'NDWI': False, ...}` |
| `CLEAN_SHORE` | Contours of this length (m) or shorter are discarded | `1000` |

**Choosing `CLEAN_SHORE`:** about 70% of the beach length is recommended. This removes short contours that are not the shoreline, such as lagoons, pools, or buildings.

## Output

```text
FOLDER_TIFF_SAT/
├── MNDWI_poly1_1987.tif          annual composite, 30 m
├── MNDWI_poly1_1988.tif
├── ...
└── shorelines/
    ├── shorelines_poly1.geojson  all years of polygon 1
    └── shorelines_poly2.geojson
```

Each line in the GeoJSON has these attributes:

| Attribute | Description |
|---|---|
| `poly_id` | Polygon number |
| `year` | Year in which the composite starts |
| `contour_id` | Contour number within the composite |
| `otsu` | Otsu threshold used |
| `source` | Composite file |

Coordinates are in the WGS84 / UTM zone of each polygon.

## Dataset

[`shoreLIM_shoreCAT.pkl`](shoreLIM_shoreCAT.pkl) contains annual shoreline positions along the Catalan coast (NE Spain), measured on cross-shore transects from shorelines extracted with ShoreLIM.

| | |
|---|---|
| **Area** | Catalan coast, approx. 40.53–42.43° N, 0.51–3.29° E |
| **Period** | 1987–2025 (39 annual positions) |
| **Transects** | 2,315, typically about 100 m apart |
| **Coastal segments** | 264 (`SUBTRAM`) |
| **Coordinates** | WGS84 / UTM zone 31N, in metres |
| **Format** | pandas DataFrame (pickle), one row per transect |

| Column | Description |
|---|---|
| `transecto_id` | Transect identifier (`TR_00001` to `TR_02529`; numbering is not continuous) |
| `dist_1987` ... `dist_2025` | Shoreline position each year, as the distance (m) along the transect from its origin |
| `coord` | Reference point of the transect, as an (x, y) tuple |
| `SUBTRAM` | Code of the beach or coastal segment the transect belongs to |

**Missing values.** About 0.5% of the annual positions are empty (`NaN`), mostly before 2004. 2,279 transects have all 39 years, 2 have no positions at all, and 7 have no `coord`.

To load the data:

```python
import pandas as pd

df = pd.read_pickle("shoreLIM_shoreCAT.pkl")

# Long format: one row per transect and year
dist_cols = [c for c in df.columns if c.startswith("dist_")]
long = df.melt(
    id_vars=["transecto_id", "SUBTRAM"],
    value_vars=dist_cols,
    var_name="year",
    value_name="distance_m",
)
long["year"] = long["year"].str.replace("dist_", "").astype(int)
```

The year convention and the lack of tidal correction described below also apply to this dataset.

## Good to know

- **Year convention.** Each composite runs from 1 October to 31 August and is named after the year in which it **starts**: `1987` covers October 1987 to August 1988.
- **Existing files are not downloaded again.** If you change `CLOUD` or the AOI, use a new folder or delete the old composites first.
- **All MNDWI composites in the folder are processed,** including years outside `START_YEAR` and `END_YEAR`.
- **Check the result.** Long contours that are not the shoreline, such as harbours or rivers, can remain and should be removed by hand.
- **No tidal correction** is applied to the shorelines.

## References

- Cipolletti, M. P., Delrieux, C. A., Perillo, G. M., & Piccolo, M. C. (2012). Superresolution border segmentation and measurement in remote sensing images. *Computers & Geosciences*, 40, 87–96.
- Gorelick, N., Hancher, M., Dixon, M., Ilyushchenko, S., Thau, D., & Moore, R. (2017). Google Earth Engine: Planetary-scale geospatial analysis for everyone. *Remote Sensing of Environment*, 202, 18–27.
- Otsu, N. (1979). A threshold selection method from gray-level histograms. *IEEE Transactions on Systems, Man, and Cybernetics*, 9(1), 62–66.
