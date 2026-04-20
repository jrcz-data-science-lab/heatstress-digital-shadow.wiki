# 🏙️ Buildings & Energy Labels

> **Who is this for?**
> Future developers or researchers working on the Heatstress Digital Shadow project who need to understand how 3D buildings are rendered and how energy label data is fetched, combined, and displayed.

---

## Table of Contents

1. [Overview](#overview)
2. [3D BAG — The Building Layer](#3d-bag--the-building-layer)
   - [What is it?](#what-is-it)
   - [Why do we use it?](#why-do-we-use-it)
   - [How to render it](#how-to-render-it)
   - [Building selection & click handling](#building-selection--click-handling)
   - [What data is available directly from the tile?](#what-data-is-available-directly-from-the-tile)
3. [EP-Online — Energy Performance Labels](#ep-online--energy-performance-labels)
   - [What is it?](#what-is-it-1)
   - [Why do we use it?](#why-do-we-use-it-1)
   - [How to call the API](#how-to-call-the-api)
   - [What data do we extract?](#what-data-do-we-extract)
4. [Putting It All Together — The Full Data Flow](#putting-it-all-together--the-full-data-flow)
5. [Backend Architecture](#backend-architecture)
6. [Gotchas & Things to Watch Out For](#gotchas--things-to-watch-out-for)
7. [Key Files Reference](#key-files-reference)

---

## Overview

When a user clicks a building on the map, the application does quite a bit under the hood. It pulls data from **three separate external sources** and combines them into a single response:

| Source | What it provides |
|---|---|
| **3D BAG** (TU Delft) | 3D building geometry streamed as Cesium tiles |
| **Kadaster LVBAG API** | Official registration data: address, construction year, units |
| **EP-Online API** (Rijksoverheid) | Energy performance certificates per unit |

The goal is to give policymakers a rich, contextual view of any building — from its physical shape to how energy-efficient it is — all without leaving the map.

---

## 3D BAG — The Building Layer

### What is it?

The [3D BAG](https://3dbag.nl) is an open dataset maintained by TU Delft. It combines two Dutch national datasets:

- **BAG** (Basisregistratie Adressen en Gebouwen) — the official building and address registry from Kadaster
- **AHN** (Actueel Hoogtebestand Nederland) — a nationwide LiDAR point cloud

Together they produce detailed 3D building models at **LoD2.2** (Level of Detail 2.2), meaning buildings have realistic roof shapes — not just flat-topped blocks. The data is served as **Cesium 3D Tiles**, a streaming format that only loads the tiles currently visible in the viewport.

**License:** CC BY 4.0 — free to use, attribution required.

### Why do we use it?

The project is about urban heat stress. For policymakers to understand *their* city, the buildings need to be recognisable and spatially accurate. The 3D BAG is:

- **Free and nationally complete** — covers all of the Netherlands
- **Already formatted for Cesium** — no conversion needed
- **Attribute-rich** — each tile feature contains useful building properties (height, floor count, roof type, volume, etc.) that are available immediately on click without any extra API call

### How to render it

The tileset is loaded in `BAG3DTileset.tsx` using the Resium `<Cesium3DTileset>` component:

```tsx
// BAG3DTileset.tsx
const LOD22_URL =
  "https://data.3dbag.nl/v20250903/cesium3dtiles/lod22/tileset.json";

<Cesium3DTileset
  url={LOD22_URL}
  style={style}
  modelMatrix={modelMatrix}
  colorBlendMode={Cesium3DTileColorBlendMode.REPLACE}
/>
```

> ⚠️ **Note:** The URL contains a version date (`v20250903`). When TU Delft releases a new version of the 3D BAG, this URL needs to be manually updated.

The building layer is **off by default** (`showBuildings = false`) and only mounts the tileset component when the user enables it. This keeps the initial page load fast.

### Building selection & click handling

When a user clicks a building, Cesium's `ScreenSpaceEventHandler` (in `CesiumMap.tsx`) fires and reads two things **directly from the clicked tile feature** — no API call needed at this point:

1. The **BAG ID** (`identificatie` property on the tile feature)
2. The **`b3_` geometry attributes** (height, floors, roof type, volume, etc.)

The clicked building is then visually highlighted yellow by injecting a conditional `Cesium3DTileStyle`:

```tsx
// BAG3DTileset.tsx
const fullId = `NL.IMBAG.Pand.${selectedBagId}`;

new Cesium3DTileStyle({
  color: {
    conditions: [
      [`\${identificatie} === '${fullId}'`, "color('yellow')"],
      ["true", "color('rgb(200, 205, 212)')"],
    ],
  },
});
```

> ⚠️ **Note:** Inside the tile, the BAG ID is stored as `NL.IMBAG.Pand.0687100000000001` (with the prefix). When passing it to the LVBAG API or EP-Online, only the numeric part (`0687100000000001`) is used. The frontend strips the prefix before making any backend call.

### What data is available directly from the tile?

These `b3_` attributes are baked into every tile feature and are read at click time — they never require a network request:

| Attribute | Description |
|---|---|
| `b3_h_maaiveld` | Ground level (m above NAP) |
| `b3_h_dak_50p` | Median roof height (m above NAP) |
| `b3_dak_type` | Roof type (`slanted`, `horizontal`, `multiple horizontal`) |
| `b3_bouwlagen` | Number of floors |
| `b3_volume_lod22` | Building volume in m³ |
| `b3_opp_grond` | Ground floor area in m² |
| `b3_opp_dak_plat` | Flat roof area in m² |
| `b3_opp_dak_schuin` | Slanted roof area in m² |
| `b3_hellingshoek` | Roof slope in degrees |
| `b3_rmse_lod22` | Reconstruction accuracy in metres |

---

## EP-Online — Energy Performance Labels

### What is it?

[EP-Online](https://www.ep-online.nl) is the official Dutch register for energy performance certificates (energieprestatie-certificaten), maintained by the Rijksoverheid (Dutch national government). Whenever a building receives an energy label — at construction, sale, or rental — the label and all its associated measurements are registered in EP-Online.

The data is publicly accessible via a **free REST API** documented at `https://public.ep-online.nl/swagger`. You do need to request a free API key from RVO (Rijksdienst voor Ondernemend Nederland).

**License:** Open Government License — free to use.

### Why do we use it?

Buildings with a lower energy label are generally less well insulated and radiate more heat into their surroundings — directly contributing to the Urban Heat Island effect. A building with high heat demand consumes more energy to stay at temperature, meaning more heat is released into the environment.

By combining EP-Online energy data with the PET (Physiological Equivalent Temperature) heatmap, policymakers can identify exactly where climate adaptation measures are most urgently needed. EP-Online provides standardised, per-building energy data that would otherwise be very difficult to obtain at scale.

### How to call the API

The lookup is done **per VBO** (verblijfsobject — a unit within a building). A single house is one VBO; an apartment block might have 30. The endpoint takes the 16-digit BAG VBO ID:

```
GET https://public.ep-online.nl/api/v5/PandEnergielabel/AdresseerbaarObject/{vbo_id}
Authorization: <your-api-key>
```

The API returns a list of certificate records for that unit. We always take the **most recent one**, sorted by `Registratiedatum`.

To add your API key, set it as an environment variable in your backend:

```env
EP_ONLINE_API_KEY=your_key_here
```

> ⚠️ **Note:** If `EP_ONLINE_API_KEY` is not set, the EP-Online enrichment step is silently skipped. The rest of the building data (address, construction year, etc.) will still be returned normally. Units will show "No energy label registered" in the UI.

### What data do we extract?

We extract data at two levels from each EP-Online response:

**Per unit (VBO level):**

| Field | Description |
|---|---|
| `Energieklasse` | Energy label class (A+++ to G) |
| `Energie_Index` | Numeric energy performance index |
| `Energiebehoefte` | Energy demand in kWh/m²/year |
| `Warmtebehoefte` | Heat demand in kWh/m²/year |
| `Primaire_fossiele_energie` | Primary fossil energy use in kWh/m²/year |
| `Aandeel_hernieuwbare_energie` | Renewable energy share in % |
| `Gebouwklasse` | W = residential, U = utility |
| `Registratiedatum` | Date the certificate was registered |
| `Geldig_tot` | Certificate expiry date |

**Per building (pand level) — same value for all units in the building:**

| Field | Description |
|---|---|
| `Pand_energieklasse` | Building-level energy label class |
| `Pand_gebouwtype` | Building type (e.g. "Appartement") |
| `Pand_gebouwklasse` | W = residential, U = utility |
| `Pand_projectnaam` | Project name (if applicable) |
| `Pand_energiebehoefte` | Building energy demand in kWh/m² |
| `Pand_eis_energiebehoefte` | Legally required maximum energy demand |

> The `Pand_eis_energiebehoefte` field is particularly useful — it shows the legal maximum energy demand for this building type. If the actual demand exceeds it, the building does not meet current standards.

---

## Putting It All Together — The Full Data Flow

Here is what happens from the moment a user clicks a building to the moment data appears in the panel:

```
User clicks a building on the map
         │
         ▼
ScreenSpaceEventHandler fires (CesiumMap.tsx)
  → reads BAG ID from tile feature
  → reads b3_ geometry attributes from tile feature
         │
         ├──► Building turns yellow immediately (BAG3DTileset.tsx)
         │
         └──► GET /backend/3dbag/pand/{bagId}
                       │
                       ▼
                  FastAPI Backend
                       │
             ┌─────────┴─────────┐
             │  parallel (asyncio.gather)
             ├── GET panden/{bagId}                           → Kadaster LVBAG API
             ├── GET verblijfsobjecten?pandId={bagId}&expand  → Kadaster LVBAG API
             └── GET adressen?pandId={bagId}                  → Kadaster LVBAG API
                       │
                       ▼
              Metadata3DBagMapper
              Raw JSON → PandData + VboData + AddressData
                       │
             ┌─────────┴─────────┐
             │  parallel (asyncio.gather) — one request per VBO
             └── GET /PandEnergielabel/AdresseerbaarObject/{vboId}  → EP-Online API
                       │
                       ▼
              Most recent certificate selected per VBO
              VBO-level fields extracted → EnergieLabel model
              Pand-level fields extracted → PandEnergieData model
                       │
                       ▼
              AggregatedBagResponse returned as JSON
                       │
                       ▼
              BuildingsPanel renders:
              ├── Address + BAG status
              ├── Energy performance (pand level)
              ├── 3D geometry (from tile — no extra call)
              └── Per unit: address + colour-coded energy label badge
```

---

## Backend Architecture

The backend follows a clean layered structure for this feature:

```
router.py                     ← FastAPI routes
    └── Metadata3DBagService  ← orchestration: calls LVBAG + EP-Online, combines results
          ├── Metadata3DBagClient   ← async HTTP client for Kadaster LVBAG API
          ├── EpOnlineClient        ← async HTTP client for EP-Online API
          └── Metadata3DBagMapper   ← maps raw JSON to Pydantic models
```

There are two routes, depending on what information is available at click time:

| Route | When used |
|---|---|
| `GET /backend/3dbag/pand/{bag_id}` | Preferred — BAG ID is read directly from the clicked tile |
| `GET /backend/3dbag/search-pand?x_coord=&y_coord=` | Fallback — spatial search by RD coordinates when no BAG ID is available |

In practice, the tile-based route is almost always used since the 3D BAG tileset always exposes the `identificatie` as a feature property.

---

## Gotchas & Things to Watch Out For

**BAG ID format mismatch**
The 3D BAG tile stores the ID as `NL.IMBAG.Pand.0687100000000001`. The LVBAG API and EP-Online only accept the numeric part. Always strip the prefix before making API calls.

**Not every building has an energy label**
Many buildings — especially older ones that haven't been sold or rented recently — are simply not in EP-Online. This is expected behaviour, not a bug. The UI will show "No energy label registered" for those units.

**VBO vs. Pand distinction**
EP-Online works at the **VBO level** (individual unit), not the building level. A single detached house has one VBO; an apartment block might have dozens, each with its own certificate. The `Pand_*` fields in the response are the same across all VBOs in a building and are stored once as `PandEnergieData`.

**Parallel fetching is intentional**
EP-Online calls are made in parallel using `asyncio.gather` — one call per VBO. Do not convert this to sequential calls; for large apartment blocks it would make the response unacceptably slow.

**3D BAG version in the URL**
The tileset URL contains a hardcoded version date:
```
https://data.3dbag.nl/v20250903/cesium3dtiles/lod22/tileset.json
```
When TU Delft publishes a new release, update this in `BAG3DTileset.tsx`.

**EP-Online API key is required in production**
Without `EP_ONLINE_API_KEY` set in the backend environment, energy labels will never load. The application will not crash — it just silently skips the enrichment step.

---

## Key Files Reference

| File | What it does |
|---|---|
| `frontend/src/features/buildings-3d/BAG3DTileset.tsx` | Renders the Cesium 3D tileset, manages the yellow highlight style |
| `frontend/src/features/buildings-3d/useBuildingHighlight.ts` | Hook that handles click events and manages building info state |
| `frontend/src/features/buildings-3d/lib/buildingMetadataApi.ts` | Frontend API client functions + all TypeScript types |
| `frontend/src/components/panels/BuildingsPanel.tsx` | UI component that renders all building data including energy labels |
| `backend/src/api/services/ep_online_client.py` | Async HTTP client for the EP-Online REST API |
| `backend/src/api/services/metadata_3dbag_service.py` | Main orchestration: fetches LVBAG + EP-Online data and combines them |
| `backend/src/api/services/metadata_3dbag_client.py` | Async HTTP client for the Kadaster LVBAG API |
| `backend/src/api/mappers/metadata_3dbag_mapper.py` | Maps raw LVBAG JSON responses to Pydantic models |
| `backend/src/api/models/metadata_3dbag_model.py` | All Pydantic data models for this feature |
| `backend/src/api/router.py` | FastAPI route definitions for `/3dbag/pand/{bag_id}` and `/3dbag/search-pand` |

---

*This wiki page was written for the Heatstress Digital Shadow project — Joint Research Center Zeeland & HZ University of Applied Sciences.*
