# Waterbody Extraction — Chembarambakkam Lake

An end-to-end remote-sensing workflow for mapping surface water around
Chembarambakkam Lake, Tamil Nadu, from Sentinel-2 imagery. The project compares
simple NDWI/MNDWI thresholds with a Random Forest classifier and exports
classified rasters, waterbody polygons, figures, and accuracy summaries.

**Study scene:** Sentinel-2 surface reflectance, 31 October 2025
**Study area:** Chembarambakkam Lake, Tamil Nadu, India
**Project configuration:** [logs/project_config.json](logs/project_config.json)

## Workflow

```mermaid
flowchart LR
    A["Sentinel-2 L2A imagery<br/>Earth Engine"] --> B["Select study area and scene<br/>SCL cloud/shadow masking"]
    B --> C["Export six-band GeoTIFF<br/>B2, B3, B4, B8, B11, B12"]
    C --> D["Inspect raster and calculate<br/>NDWI, MNDWI, NDVI, NDBI, AWEIsh"]
    E["Digitized water / non-water<br/>training polygons"] --> F["Rasterize polygons<br/>sample valid pixels"]
    D --> F
    F --> G["Group split by polygon<br/>train Random Forest"]
    D --> H["NDWI and MNDWI<br/>threshold baselines"]
    G --> I["Evaluate on held-out polygons<br/>accuracy, precision, recall, F1"]
    H --> I
    G --> J["Classify valid image pixels"]
    J --> K["GeoTIFF classification"]
    J --> L["Water polygons and area summaries"]
    I --> M["CSV metrics and comparison figures"]
```

## Architecture

The notebook is the orchestration layer: it acquires or reads imagery, prepares
features and training samples, trains and evaluates the classifier, and writes
the artifacts into the project folders.

```mermaid
flowchart TB
    subgraph Sources["Data sources"]
        S2["Copernicus Sentinel-2<br/>via Google Earth Engine"]
        JRC["JRC Global Surface Water<br/>historical reference"]
        Labels["Manually digitized<br/>water / non-water polygons"]
    end

    subgraph Workflow["Analysis notebook"]
        NB["Waterbody_Extraction_P2.ipynb"]
        Acquire["AOI setup, scene selection,<br/>cloud masking and export"]
        Features["Raster inspection<br/>six bands + five indices"]
        Train["Pixel sampling<br/>polygon-grouped split + Random Forest"]
        Compare["Held-out evaluation<br/>vs NDWI / MNDWI thresholds"]
        Vectorize["Raster classification<br/>and water polygon vectorization"]
        NB --> Acquire --> Features --> Train --> Compare
        Train --> Vectorize
    end

    S2 --> Acquire
    JRC -.->|reference or context| NB
    Labels --> Train

    subgraph Assets["Project artifacts"]
        Raw["data/raw<br/>source Sentinel-2 raster"]
        Samples["data/samples<br/>training polygons"]
        Indices["data/processed<br/>spectral indices and samples"]
        Model["models<br/>trained Random Forest"]
        Results["outputs<br/>classified raster, GeoJSON, CSV"]
        Figures["figures<br/>maps and comparisons"]
        Logs["logs<br/>study-area configuration"]
    end

    Acquire --> Raw
    Train --> Samples
    Features --> Indices
    Train --> Model
    Compare --> Results
    Vectorize --> Results
    Compare --> Figures
    Acquire --> Logs
```

## Method

The notebook uses six Sentinel-2 reflectance bands—B2 (blue), B3 (green),
B4 (red), B8 (near infrared), B11 (SWIR 1), and B12 (SWIR 2)—and derives five
spectral indices:

| Feature | Formula |
| --- | --- |
| NDWI | `(B3 - B8) / (B3 + B8)` |
| MNDWI | `(B3 - B11) / (B3 + B11)` |
| NDVI | `(B8 - B4) / (B8 + B4)` |
| NDBI | `(B11 - B8) / (B11 + B8)` |
| AWEIsh | `B2 + 2.5 × B3 - 1.5 × (B8 + B11) - 0.25 × B12` |

The Random Forest is trained on pixel samples from the digitized polygons. The
notebook limits sampling to 1,000 pixels per polygon and uses a 70:30
`GroupShuffleSplit` by polygon, so pixels from a polygon do not appear in both
the training and test sets. The classifier uses 100 trees, balanced class
weights, and a fixed random seed. It is compared with NDWI and MNDWI
thresholds of 0.1 on the held-out test pixels.

## Headline results

These are the reported values in
[outputs/Final_Project_Results_Summary.csv](outputs/Final_Project_Results_Summary.csv):

| Method | Overall accuracy | Water precision | Water recall | Water F1 | Water coverage |
| --- | ---: | ---: | ---: | ---: | ---: |
| NDWI (0.1) | 93.72% | **99.45%** | 87.26% | 92.96% | 92.39% |
| MNDWI (0.1) | 93.53% | 97.88% | 88.29% | 92.84% | 93.52% |
| Random Forest | **95.42%** | 96.44% | **93.81%** | **95.11%** | **95.76%** |

The Random Forest has the highest overall accuracy, recall, and F1 among the
reported methods; NDWI has the highest water precision. Metrics describe this
scene and its held-out polygon samples, not a guarantee of performance in other
seasons or locations.

![Water extraction comparison](figures/Three_Method_Water_Extraction_Comparison.png)

## Repository contents

```text
Waterbody_Extraction/
├── Waterbody_Extraction_P2.ipynb     # Full acquisition-to-results workflow
├── data/
│   ├── raw/                          # Sentinel-2 source GeoTIFF
│   ├── samples/                      # Water and non-water training polygons
│   └── processed/                    # Spectral indices, training samples, boundaries
├── figures/                          # Extraction and method-comparison figures
├── logs/                             # Study-area configuration
├── models/                           # Trained Random Forest model
└── outputs/                          # Classification, vectors, and CSV summaries
```

Key outputs:

- `outputs/Waterbody_RF_Classification.tif` — classified raster (`0` non-water,
  `1` water, `255` NoData).
- `outputs/vector/Chembarambakkam_RF_Waterbodies.geojson` — vectorized water
  regions.
- `outputs/vector/Chembarambakkam_Lake_RF_Water.geojson` — water polygons
  clipped to the lake boundary.
- `outputs/Final_Project_Results_Summary.csv` and
  `outputs/comparative_accuracy_assessment.csv` — method metrics.
- `outputs/water_polygon_size_analysis.csv` — polygon-size summary.
- `figures/` — final extraction and comparison visualizations.

## Run the notebook

The complete workflow is in
[Waterbody_Extraction_P2.ipynb](Waterbody_Extraction_P2.ipynb). It was prepared
for Google Colab and uses Google Drive and Google Earth Engine in its
acquisition cells.

1. Open the notebook in Google Colab and place the project folder in your
   Google Drive, or edit `PROJECT_DIR` in the first setup cell to point to the
   project location.
2. Run the dependency-installation cell. The notebook installs `geemap`,
   `rasterio`, `geopandas`, and `scikit-learn`; it also uses the standard
   scientific Python stack and `localtileserver` in a later mapping cell.
3. If you need to repeat the Earth Engine acquisition, authenticate an Earth
   Engine account, set `GEE_PROJECT_ID` to a Google Cloud project configured for
   Earth Engine, then run the acquisition/export cells.
4. Run the remaining notebook cells in order. The source Sentinel-2 raster,
   training polygons, trained model, and existing outputs are included in this
   repository. To reuse those assets without fetching new imagery, point
   `PROJECT_DIR` to this project and skip the Earth Engine acquisition cells.

## Scope and limitations

- The saved result represents one Sentinel-2 scene and a local study area;
  cloud conditions, season, and water conditions can affect transferability.
- Training labels are manually digitized polygons, and the reported validation
  is a polygon-level holdout within this study area.
- The lake boundary is marked as provisional in the project configuration.
- Re-running Earth Engine export requires the user's own authenticated account
  and configured Cloud project.
