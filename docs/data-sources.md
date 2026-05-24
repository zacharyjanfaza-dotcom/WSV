# South Florida CRE — Data Sources & API Reference

## Overview

Three live county ArcGIS REST endpoints form the primary universe. All are free, require no API key, and support standard `query` operations with `resultOffset` pagination.

| County | co_no | Parcels (est.) | Source type | Parcel ID field | DOR code field |
|---|---|---|---|---|---|
| Miami-Dade | 23 | ~960K | ArcGIS FeatureServer | `FOLIO` (13-digit) | `DOR_CODE` |
| Broward | 16 | ~793K | ArcGIS FeatureServer (GeoHub) | `FOLIO` (10-digit) | `USE_CODE` |
| Palm Beach | 60 | ~659K | ArcGIS MapServer | `PCN` (17-char) | `USE_CODE` |

---

## Commercial Filter

Apply this `where` clause across all three endpoints to target commercial parcels:

```
DOR_CODE >= 10 AND DOR_CODE <= 49
```

Optionally extend:
- Add `OR DOR_CODE IN (3, 8)` for multifamily 5+ units
- Add `OR (DOR_CODE >= 70 AND DOR_CODE <= 79)` for institutional

**Key DOR use code buckets:**

| Range | Category | Notable codes |
|---|---|---|
| 10–19 | Retail / commercial | 10 vacant comm, 11 stores, 15 regional mall, 16 community shopping |
| 17–19 | Office | 17 office 1-story, 18 office multi-story, 19 professional services |
| 20–38 | Mixed commercial | 21 restaurant, 23 bank, 27 auto, 33 bar/nightclub, 38 golf |
| 39 | Hotel / motel | — |
| 40–49 | Industrial | 41 light mfg, 42 heavy industrial, 48 warehouse/distribution, 49 IOS/open storage |
| 3, 8 | Multifamily | 3 = 10+ units, 8 = <10 units |
| 70–79 | Institutional | 71 church, 72 private school, 73 private hospital |

**IOS refinement** (code 49 is broad): after ingest, flag true Industrial Outdoor Storage with:
```
land_sqft / NULLIF(bldg_sqft, 0) > 5  AND  bldg_sqft < 20000
```

---

## Miami-Dade County

### Endpoint

```
https://services.arcgis.com/8Pc9XBTAsYuxx9Ny/ArcGIS/rest/services/Property_Boundary_View/FeatureServer/0/query
```

- **Type:** ArcGIS FeatureServer
- **Auth:** None
- **MaxRecordCount:** 2000 (confirm via `/0?f=json` → `maxRecordCount`)
- **Geometry refresh:** Weekly (Saturday)

### Sample query

```
GET .../query
  ?where=DOR_CODE>=10 AND DOR_CODE<=49
  &outFields=FOLIO,SITE_ADDR,OWNER1,DOR_CODE,YEAR_BUILT,BLDG_SQFT,LAND_SQFT,SALE_AMT,SALE_DATE,JV
  &returnGeometry=true
  &resultOffset=0
  &resultRecordCount=2000
  &f=geojson
```

### Field mapping

| Source field | Target column | Notes |
|---|---|---|
| `FOLIO` | `parcel_id` | 13-digit; strip hyphens, zero-pad on normalize |
| `SITE_ADDR` | `site_addr` | |
| `OWNER1` | `owner_name` | `OWNER2` available for co-owner |
| `DOR_CODE` | `dor_uc` | Cast to int |
| `YEAR_BUILT` | `year_built` | |
| `BLDG_SQFT` | `bldg_sqft` | |
| `LAND_SQFT` | `land_sqft` | |
| `SALE_AMT` | `last_sale_price` | Most recent sale only |
| `SALE_DATE` | `last_sale_date` | String → date parse |
| `JV` | `just_value` | Assessed just value |

### Additional services on the same org

- `CommercialProperty_gdb` — commercial-only subset, may have additional attributes
- `Local_Business_Tax_Feature_Layer_View` — business license data, useful for tenant overlay
- Open Data Hub: `gis-mdc.opendata.arcgis.com` — same data as GeoJSON/CSV bulk download if REST pagination becomes unwieldy

### Parcel ID normalization

MDC folio format: `XX-XXXX-XXX-XXXX` (13 digits with hyphens in some exports). Normalize to bare 13-digit string, zero-padded.

```
parcel_uid = f"23_{folio.replace('-','').zfill(13)}"
```

---

## Broward County

### Endpoint

Broward County GeoHub (county-operated, not BCPA):

```
https://geohub-bcgis.opendata.arcgis.com
```

> **Action required before coding:** The exact FeatureServer URL must be confirmed by browsing the GeoHub. Navigate to the Parcels dataset and copy the ArcGIS REST API URL from the dataset page. Expected pattern:
> ```
> https://services{N}.arcgis.com/{orgId}/arcgis/rest/services/{ServiceName}/FeatureServer/0
> ```
> Confirm `orgId` and `ServiceName` by opening the dataset on `geohub-bcgis.opendata.arcgis.com` and clicking **I want to use this → ArcGIS REST API**.

- **Type:** ArcGIS FeatureServer (hosted on ArcGIS Online)
- **Auth:** None (public dataset)
- **MaxRecordCount:** Typically 1000–2000 (confirm via `/0?f=json`)

### Sample query (template — substitute real URL)

```
GET {broward_feature_server_url}/query
  ?where=USE_CODE>=10 AND USE_CODE<=49
  &outFields=FOLIO,SITE_ADDR,OWNER_NAME,USE_CODE,YEAR_BUILT,BUILDING_SF,LAND_SIZE,SALE_DATE,SALE_AMT,JUST_VALUE
  &returnGeometry=true
  &resultOffset=0
  &resultRecordCount=1000
  &f=geojson
```

> **Note:** Field names on the GeoHub layer may differ. Run `/0?f=json` on the FeatureServer to get the real field list before coding the mapper.

### Field mapping (expected — verify against schema)

| Source field | Target column | Notes |
|---|---|---|
| `FOLIO` | `parcel_id` | 10-digit |
| `SITE_ADDR` | `site_addr` | May be `SITEADDRESS` or `PROP_ADDR` |
| `OWNER_NAME` | `owner_name` | May be split `OWNER1`/`OWNER2` |
| `USE_CODE` | `dor_uc` | Cast to int |
| `YEAR_BUILT` | `year_built` | |
| `BUILDING_SF` | `bldg_sqft` | |
| `LAND_SIZE` | `land_sqft` | May be in acres — convert: `acres * 43560` |
| `JUST_VALUE` | `just_value` | |
| `SALE_DATE` | `last_sale_date` | |
| `SALE_AMT` | `last_sale_price` | |

### Known limitation

BCPA does not publish a free full-roll CSV. The GeoHub geometry layer has parcel polygons and basic attributes but **may lag BCPA's own web app by up to 24–72 hours**. For annual attribute depth, supplement with **Florida DOR NAL** filtered to `CO_NO = 16` (free, released October).

### Parcel ID normalization

Broward folio: 10-digit numeric, sometimes formatted as `XX-XXXX-XX-XXXX`.

```
parcel_uid = f"16_{folio.replace('-','').zfill(10)}"
```

---

## Palm Beach County

### Endpoint

```
https://maps.co.palm-beach.fl.us/arcgis/rest/services/Parcels/Parcels/MapServer/0/query
```

- **Type:** ArcGIS MapServer (not FeatureServer — note the difference for geometry format)
- **Auth:** None
- **MaxRecordCount:** 1000 per query (hard limit from server)

### Sample query

```
GET .../query
  ?where=USE_CODE >= '40' AND USE_CODE <= '49'
  &outFields=PCN,SITUS_ADDR,OWNER,USE_CODE,JV,LND_VAL,IMPRV_VAL,BLDG_SF,YR_BLT
  &returnGeometry=true
  &resultOffset=0
  &resultRecordCount=1000
  &f=geojson
```

> **Note:** `USE_CODE` may be stored as a string in this layer — use string comparison or cast: `CAST(USE_CODE AS INTEGER) >= 10`.

### Field mapping

| Source field | Target column | Notes |
|---|---|---|
| `PCN` | `parcel_id` | 17-char: `XX-XX-XX-XX-XXXX-XXXX` |
| `SITUS_ADDR` | `site_addr` | |
| `OWNER` | `owner_name` | |
| `USE_CODE` | `dor_uc` | Cast to int |
| `JV` | `just_value` | |
| `LND_VAL` | `land_value` | |
| `IMPRV_VAL` | `assessed_value` | Improvement value |
| `BLDG_SF` | `bldg_sqft` | |
| `YR_BLT` | `year_built` | |

### Flat file supplement (free, richer attributes)

PBCPAO publishes free downloadable flat files at `pbcpao.gov/departments/public_services.htm` — updated August and November. These contain data the MapServer layer truncates:

| File | Contents | Format |
|---|---|---|
| CAMA PAS405E | All 8 record types per parcel (building detail, land, extras, sales) | CSV + fixed-width |
| NAL-AA 701E | Real property roll (REC10/20/35/36/40) | Fixed-width |
| DR 590 NAL | One record per parcel, variable length | CSV |
| Situs File | Street addresses | CSV |
| All Ownership | Non-confidential owner names | CSV |

Use the ArcGIS MapServer for live/geometry queries; pull flat files quarterly for full attribute depth on PBC.

### Parcel ID normalization

PBC PCN format: `XX-XX-XX-XX-XXXX-XXXX` (17 chars with hyphens) or bare 18-digit.

```
parcel_uid = f"60_{pcn.replace('-','')}"
```

---

## Florida Statewide Fallback (FGIO)

Use this as a validation layer or when a county endpoint is down:

```
https://services9.arcgis.com/Gh9awoU677aKree0/arcgis/rest/services/Florida_Statewide_Cadastral/FeatureServer/0/query
```

- Covers all ~10.8M Florida parcels with FDOR NAL attributes joined
- Free, no auth
- Filter: `CO_NO=16 AND DOR_UC>=10 AND DOR_UC<=49` (substitute county)
- Use field `DOR_UC` (not `DOR_CODE`) in this layer

---

## Pagination Strategy

All three endpoints use the same ArcGIS REST pagination pattern:

1. **Get total count** first:
   ```
   ?where=...&returnCountOnly=true&f=json  →  { "count": 84321 }
   ```

2. **Page through** with `resultOffset`:
   ```
   resultOffset=0    resultRecordCount=1000  →  records 1–1000
   resultOffset=1000 resultRecordCount=1000  →  records 1001–2000
   ...
   ```

3. **Check `exceededTransferLimit`** in each response — if `true`, the server hit its hard cap before reaching `resultRecordCount`; reduce page size.

4. **Stop condition:** when `features` array is empty OR `offset >= total_count`.

**Recommended page sizes:**
- Miami-Dade: 2000 (confirm MaxRecordCount)
- Broward: 1000
- Palm Beach: 1000 (hard cap)

---

## Refresh Cadence

| Source | Recommended pull | Strategy |
|---|---|---|
| Miami-Dade ArcGIS | Weekly | `WHERE SALE_DATE > {last_run}` OR `last_edited_date > {last_run}` for incremental |
| Broward GeoHub | Weekly | Full re-pull (no reliable delta field confirmed yet) |
| Palm Beach MapServer | Weekly | Full re-pull |
| Palm Beach flat files | Quarterly (Aug, Nov, Apr) | Full replace on PBC attributes |
| Florida FGIO statewide | Annual fallback | Pull when county endpoint is unresponsive for >48h |

---

## Open Questions

- [ ] **Broward GeoHub URL** — confirm exact FeatureServer path and field names from the GeoHub dataset page
- [ ] **Broward delta field** — does the GeoHub layer expose a `last_edited_date` or `SALE_DATE` that supports incremental pulls?
- [ ] **Miami-Dade `CommercialProperty_gdb`** — worth checking if this service has deeper commercial attributes than `Property_Boundary_View`
- [ ] **Palm Beach `USE_CODE` type** — string or integer? Affects `where` clause syntax
- [ ] **Geometry type** — MDC and Broward likely return `MultiPolygon`; PBC MapServer may return `Polygon`. Confirm and handle both in the ingestor
