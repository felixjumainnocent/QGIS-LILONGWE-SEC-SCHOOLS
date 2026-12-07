# Lilongwe Secondary Schools Spatial Project
## Professional QGIS-Ready Dataset

**Project Title:** Spatial Distribution of Secondary Schools in Lilongwe, Malawi  
**Purpose:** Education planning, school accessibility analysis, resource allocation, and competitive GIS portfolio / academic submission  
**Date:** December 2026  
**Coordinate Reference System:** EPSG:4326 (WGS 84) for data; map visuals in UTM Zone 36S (EPSG:32736)

---

### 1. Key Findings (Official Statistics – EMIS 2023/24)

| Administrative Unit          | Public | Private | **Total Secondary Schools** |
|-----------------------------|--------|---------|-----------------------------|
| Lilongwe City               | 56     | 71      | **127**                     |
| Lilongwe Rural East         | 49     | 12      | **61**                      |
| Lilongwe Rural West         | 58     | 11      | **69**                      |
| **Lilongwe Combined**       | —      | —       | **≈257**                    |

Lilongwe City has the highest number of secondary schools in Malawi, reflecting its status as the capital and largest urban centre.

**OSM Mapped Secondary Schools in this project:** 29 features (name-keyword filtered). Coverage is incomplete, especially in rural Traditional Authorities — typical of volunteered geographic information.

---

### 2. Project Contents

```
Lilongwe_Secondary_Schools_QGIS/
├── secondary_schools_osm.gpkg          # Point layer – identified secondary schools
├── all_education_facilities_lilongwe.gpkg  # All OSM education features in Lilongwe areas
├── lilongwe_districts.gpkg             # Admin Level 2 (Lilongwe City + Lilongwe Rural)
├── lilongwe_traditional_authorities.gpkg # Admin Level 3 (TAs / Areas)
├── secondary_schools_summary_official_vs_osm.csv
├── Lilongwe_Secondary_Schools_Map.png  # High-resolution overview map
├── Lilongwe_Secondary_Schools_Map.pdf
├── styles/                             # QML style files (see below)
└── README.md                           # This file
```

---

### 3. How to Open in QGIS (Professional Workflow)

1. Open QGIS 3.28+ (LTR recommended).
2. **Browser → GeoPackage** → drag the four `.gpkg` files into the map canvas.
3. Recommended layer order (bottom → top):
   - `lilongwe_traditional_authorities` (light grey fill, thin grey outline)
   - `lilongwe_districts` (categorized by `adm2_name`: City = light blue, Rural = light green)
   - `all_education_facilities_lilongwe` (optional, small grey points, filtered or categorized by `school_level`)
   - `secondary_schools_osm` (red circle markers, size 4–6 mm, white outline)
4. Apply labels:
   - Districts: `adm2_name` (bold)
   - Secondary schools: `school_name` (only at larger scales, or use rule-based)
5. Add a **Print Layout**:
   - Title: “Secondary Schools in Lilongwe, Malawi”
   - Legend, scale bar (metric), north arrow
   - Source citation box (see map PDF)
   - Grid (UTM or lat/long graticule)
6. Optional advanced analyses (ready-to-run):
   - **Heatmap** of secondary schools (Kernel Density)
   - **Distance to nearest secondary school** (NN analysis / GRASS v.distance)
   - **Count per Traditional Authority** (Join attributes by location → Aggregate)
   - **Service area** buffers (1 km, 3 km, 5 km) for accessibility

---

### 4. Data Sources & Attribution

- **Education Facilities:** Humanitarian OpenStreetMap Team (HOT) export via HDX – “Education Facilities of Malawi” (GeoPackage).  
  Licence: ODbL.  
  URL: https://data.humdata.org/dataset/hotosm_mwi_education_facilities
- **Administrative Boundaries:** National Statistics Office of Malawi – Common Operational Dataset (COD-AB) v02 via OCHA HDX.  
  URL: https://data.humdata.org/dataset/cod-ab-mwi
- **Official School Counts:** Malawi Ministry of Education – Annual School Census / EMIS Report 2023/24.

---

### 5. Methodology Notes (for reports / viva / portfolio)

- Secondary schools were identified from OSM using keyword matching on the `name` field (Secondary, CDSS, Academy, High School, etc.).
- Polygons converted to centroids for point analysis.
- Spatial join possible against Admin3 for TA-level counts.
- Gap analysis: Official 127 schools in Lilongwe City vs ~15–18 OSM secondary features → highlights under-mapping and value of ground-truthing / official EMIS integration.
- Recommended next step for production use: request EMIS school list with coordinates from Ministry of Education or District Education Offices.

---

### 6. Competitive Tips

- Add population data (school-age 14–17) from NSO census / HDX COD-PS for pupil–school ratios.
- Create a dashboard in QGIS or export to web (QGIS2Web / Felt / ArcGIS Online).
- Include a short methods section + limitations in any submission — this demonstrates professional GIS maturity.

**Prepared for professional, academic, and competitive use.**
