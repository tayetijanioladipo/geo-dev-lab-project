# Data Notes — GRID3 Nigeria Datasets

**Prepared:** 7th  November 2026.  
**Purpose:** Initial data inspection notes for the GRID3 Schools, Operational LGA, State and Operational Ward boundaries datasets.

---

## 1. GRID3 Nigeria Schools

**Source:** [GRID3 NGA – Schools](https://data.grid3.org/datasets/8aef208577664f859c44a18f61238a90_0/explore?location=9.078175%2C8.689679%2C5)  
**Underlying service:** [Schools in Nigeria](https://services3.arcgis.com/BU6Aadhn6tbBEdyk/ArcGIS/rest/services/Schools_in_Nigeria/FeatureServer/0)  
**Description:** Nigeria-wide locations and names of primary, secondary, tertiary, private, public and religious schools.  
**Geometry:** Point.  
**Coordinate reference system:** WGS 84 (EPSG:4326).

### 1.1 Column names and types

| Column | Type | Null records | Notes |
|---|---|---:|---|
| `globalid` | Text | 0 | Global identifier |
| `uniq_id` | Integer | 0 | Unique identifier |
| `timestamp` | Date | 0 | Record timestamp |
| `editor` | Text | 0 | Editor |
| `wardname` | Text | 0 | Ward name |
| `wardcode` | Text | 0 | Ward code |
| `lganame` | Text | 0 | LGA name |
| `lgacode` | Text | 0 | LGA code |
| `statename` | Text | 0 | State name |
| `statecode` | Text | 0 | State code |
| `secondary_` | Text | **107,670** | Entire field is null |
| `student_ct` | Text | **99,670** | Student count stored as text |
| `teacher_ct` | Text | **99,431** | Teacher count stored as text |
| `poi_type` | Text | 0 | Point-of-interest type |
| `education` | Text | 0 | Education attribute |
| `management` | Text | 0 | Management attribute |
| `subtype` | Text | 0 | School subtype |
| `category` | Text | 0 | School category |
| `name` | Text | 0 | School name |
| `source` | Text | 0 | Data source |

### 1.2 Are there nulls?

**Yes.** Three fields contain null values:

- `secondary_`: 107,670 nulls (100%).
- `student_ct`: 99,670 nulls (approximately 92.57%).
- `teacher_ct`: 99,431 nulls (approximately 92.34%).

The remaining listed attribute fields have no null records. The `name` field has **zero nulls**, so every school record has a populated school-name value in this file.

### 1.3 Geometry type

The dataset contains **Point** features. Each mapped feature represents a school location.

### 1.4 Does the coverage look complete?

The point layer contains 107,670 mapped school locations across Nigeria. Its national distribution is uneven: there are dense clusters in some areas and visibly fewer mapped points in others. This means the dataset has broad national coverage, but the map alone cannot establish that every school has been captured. Apparent gaps may represent missing data, lower school density, or both.

---

## 2. GRID3 Nigeria Operational LGA Boundaries
**Source:** [GRID3 NGA – Operational LGA Boundaries](https://data.grid3.org/datasets/2bb616a49ee84f409427cc2143787113_0/explore?location=8.871775%2C-2.323011%2C6)  
**Metadata:** [GRID3 Operational LGA metadata](https://www.arcgis.com/sharing/rest/content/items/2bb616a49ee84f409427cc2143787113/info/metadata/metadata.xml?format=default&output=html)  
**Coordinate reference system:** WGS 84 (EPSG:4326).  
**Description:** Nigeria-wide operational Local Government Area boundaries (administrative level 2); released in March 2021.   
**Feature count:** 774  
**Geometry:** MultiPolygon 
**CRS:** WGS 84 (EPSG:4326)

### 2.1 Column names and types

| Column | Type | Null records | Notes |
|---|---|---:|---|
| `FID` | Integer | 0 | GeoPackage feature identifier / primary key |
| `globalid` | Text | 0 | Global identifier |
| `uniq_id` | Integer | 0 | Unique identifier |
| `timestamp` | Date/DateTime | 0 | Record timestamp |
| `editor` | Text | 0 | Editor |
| `lganame` | Text | 0 | LGA name |
| `lgacode` | Text | 0 | LGA code |
| `statename` | Text | 0 | State name |
| `statecode` | Text | 0 | State code |
| `source` | Text | 0 | Data source |
| `amapcode` | Text | 0 nulls; 10 blank values | Alternative map code field |

`SHAPE` is the GeoPackage geometry column, not an ordinary attribute field.

### 2.2 Are there nulls?

There are **no database NULL values** in the attribute fields. However, `amapcode` contains **10 blank text values**. Blank text is different from a database NULL, so these should be recorded separately.

### 2.3 Geometry type

The layer contains **MultiPolygon** features. Each feature represents an operational LGA boundary; multipart geometry allows an LGA feature to consist of more than one polygon part.

### 2.4 Does the coverage look complete?

The file contains 774 LGA features. At national scale, the mapped boundaries form a broad continuous coverage of Nigeria, with no obvious large missing area in the visual inspection.

---

## 3. GRID3 Nigeria Operational State Boundaries

**Source:** [GRID3 NGA – Operational State Boundaries](https://data.grid3.org/datasets/c41532b720504f4799fe20438b7e3b7f_0/explore?location=10.636584%2C10.959460%2C5)  
**Underlying service:** [NGA State Boundaries V2](https://services3.arcgis.com/BU6Aadhn6tbBEdyk/ArcGIS/rest/services/NGA_State_Boundaries_V2/FeatureServer/0)  
**Description:** Nigeria-wide operational state boundaries (administrative level 1), released in September 2020.   
**Coordinate reference system:** WGS 84 (EPSG:4326).  
**Feature count:** 37  
**Geometry:** MultiPolygon  
**CRS:** WGS 84 (EPSG:4326)

### 3.1 Column names and types

| Column | Type | Null records | Notes |
|---|---|---:|---|
| `FID` | Integer | 0 | GeoPackage feature identifier / primary key |
| `globalid` | Text | 0 | Global identifier |
| `uniq_id` | Integer | 0 | Unique identifier |
| `timestamp` | Date/DateTime | 0 | Record timestamp |
| `editor` | Text | 0 | Editor |
| `statename` | Text | 0 | State name |
| `statecode` | Text | 0 | State code |
| `capcity` | Text | 0 | Capital-city field; spelling retained exactly as supplied |
| `source` | Text | 0 | Data source |
| `geozone` | Text | 0 | Geopolitical zone |

`SHAPE` is the GeoPackage geometry column, not an ordinary attribute field.

### 3.2 Are there nulls?

There are **no null values** in the attribute fields in the supplied file.

### 3.3 Geometry type

The layer contains **MultiPolygon** features. The 37 records represent Nigeria's 36 states and the Federal Capital Territory.

### 3.4 Does the coverage look complete?

The 37 state/FCT polygon features form a broad national coverage in the visual inspection. No obvious large gaps are apparent at national scale.

---

## 4. GRID3 Nigeria Operational Wards v4.0

**Source:** [GRID3 NGA – Operational Wards v4.0](https://data.grid3.org/datasets/GRID3::grid3-nga-operational-wards-v4-0/explore?location=9.077872%2C8.671232%2C5)  
**Published version:** v4.0 (October 2026, as listed in GRID3's Nigeria geospatial catalogue).  
**Geometry:** Ward boundaries are polygon features.  
**Description:** Operational ward boundary dataset.  
**Feature count:** 9,335  
**Geometry:** Polygon; the records include single-part and multipart polygon geometries.  
**CRS:** WGS 84 (EPSG:4326)

### 4.1 Column names and types

| Column | Type | Null records | Notes |
|---|---|---:|---|
| `country` | Text | 0 | Country |
| `iso3` | Text | 0 | ISO3 country code |
| `state` | Text | 0 | State name |
| `statecode` | Text | 0 | State code |
| `lga` | Text | 0 | LGA name |
| `lga_alt_na` | Text | 7,307 | Alternative LGA name |
| `ward` | Text | 0 | Ward name |
| `ward_alt_n` | Text | 4,569 | Alternative ward name |
| `ward_v1_gr` | Text | 7,577 | Ward name/reference from an earlier GRID3 version |
| `ward_in_gr` | Decimal / Floating point | 0 | Numeric field retained as supplied |
| `multipart_` | Decimal / Floating point | 0 | Numeric field retained as supplied |
| `source` | Text | 1 | Data source |
| `date` | Text | 0 | Date stored as text |
| `area_sqkm` | Decimal / Floating point | 0 | Area in square kilometres |

The geometry is stored separately and is not an attribute column.

### 4.2 Are there nulls?

**Yes.** The attribute fields with null records are:

- `lga_alt_na`: 7,307 nulls.
- `ward_alt_n`: 4,569 nulls.
- `ward_v1_gr`: 7,577 nulls.
- `source`: 1 null.

The other listed attribute fields have no nulls.

In addition, **28 of the 9,335 records have missing geometry**. Therefore, 9,307 records have non-null geometry. This is a geometry-data issue rather than a null in an ordinary attribute column.

### 4.3 Geometry type

The Shapefile geometry type is **Polygon**. Some records contain multipart polygon geometry, which is supported by the Shapefile Polygon geometry model. The inspection found 9,024 single Polygon geometries and 283 MultiPolygon geometries among the non-null geometries.

### 4.4 Does the coverage look complete?

The ward polygons provide broad national coverage and appear spatially distributed across the country. However, the 28 records with missing geometry mean that the file is not fully spatially complete as supplied. The visual inspection does not show a single obvious large national gap, but missing ward geometries may create local gaps that need to be checked at state and LGA scale.

**Assessment:** The dataset is useful for ward-level mapping, but the 28 missing geometries should be investigated before spatial analysis.

---

## 5. Comparative data-quality summary

| Dataset | Features | Geometry | Attribute nulls | Geometry issues | Coverage assessment |
|---|---:|---|---|---|---|
| Schools | 107,670 | Point | Yes: `secondary_`, `student_ct`, `teacher_ct` | None found | Broad but uneven point distribution; completeness not established |
| Operational LGA | 774 | MultiPolygon | None | None found | Appears broadly continuous nationally |
| Operational State | 37 | MultiPolygon | None | None found | Appears broadly continuous nationally |
| Operational Wards v4.0 | 9,335 | Polygon / multipart | Yes: alternative names and one `source` | 28 missing geometries | Broad coverage, but local gaps may result from missing geometries |

### Key observations

1. **Schools:** The name and administrative-reference fields are populated, but student and teacher counts are missing for most records. The `secondary_` field is completely empty and should not be used analytically without clarification from the data provider.
2. **LGA:** All 774 records have valid, non-empty MultiPolygon geometry and populated attribute values, although 10 `amapcode` entries are blank.
3. **State:** All 37 records have valid, non-empty MultiPolygon geometry and no null attribute values.
4. **Wards:** The 9,335-row table includes 28 records without geometry. Several alternative-name fields have high null counts; the primary ward-name field is populated throughout.

---

## 6. Recommended checks before analysis

- For the **Schools** layer, inspect the study-area subset and check for duplicate school locations or duplicate school names. Do not use `student_ct` or `teacher_ct` for quantitative analysis without addressing their high missingness and text data type.
- For the **LGA** and **State** layers, check that state/LGA names and codes agree when joining the administrative layers.
- For the **Wards** layer, select or filter records with NULL geometry and identify the affected wards and LGAs. Do not run spatial operations on those 28 records until their geometry has been repaired or obtained from the data provider.
- Reproject layers from EPSG:4326 to an appropriate projected CRS, such as WGS 84 / UTM Zone 32N (EPSG:32632), before calculating distances or areas in metres/square metres for the relevant study area.
- Preserve the original downloaded datasets. Carry out cleaning, reprojection and geometry repair on working copies.

---

## 7. Data sources

- GRID3 Nigeria Schools: https://data.grid3.org/datasets/8aef208577664f859c44a18f61238a90_0/explore?location=9.078175%2C8.689679%2C5
- GRID3 Operational LGA Boundaries: https://data.grid3.org/datasets/GRID3::grid3-nga-operational-lga-boundaries/explore?location=9.077959%2C8.685290%2C5
- GRID3 Operational State Boundaries: https://data.grid3.org/datasets/GRID3::grid3-nga-operational-state-boundaries-/explore?location=9.077959%2C8.685290%2C5
- GRID3 Operational Wards v4.0: https://data.grid3.org/datasets/GRID3::grid3-nga-operational-wards-v4-0/explore?location=9.077872%2C8.671232%2C5

**Note on attribution:** Consult each dataset's About page for its formal attribution statement, licence and recommended citation before publishing maps or redistributing the data. These notes describe the supplied files and do not replace GRID3's required attribution.

---

# CRS and Data Preparation

This section summarises the coordinate reference system (CRS) standardisation, study-area extraction and preprocessing undertaken before spatial analysis.

## 1. Source Coordinate Reference System
- All source spatial layers were initially provided in **WGS 84 (EPSG:4326)**.

## 2. Study Area Extraction
- The study area was defined as **Kaduna South Local Government Area (LGA)**.
- The Kaduna South boundary was extracted from the GRID3 LGA GeoPackage dataset.

## 3. Clipping and Reprojection
- All relevant spatial layers were clipped to the Kaduna South study-area boundary.
- The clipped layers were subsequently reprojected to **WGS 84 / UTM Zone 32N (EPSG:32632)** to ensure consistency and support accurate spatial measurements.

## 4. Area Validation

| Parameter | Result |
|---|---:|
| Study area | Kaduna South LGA |
| Calculated area | **46.2 km²** |
| Reference | Published area figure |
| Validation | Matches published figure |

## 5. File Management
- Processed datasets are stored in `data/processed/`.
- Original source datasets are preserved in their raw form and remain unchanged.

---

**Preparation principle:** All spatial analysis uses the consistently clipped and reprojected working datasets, while the original source files are retained for data integrity and reproducibility.
