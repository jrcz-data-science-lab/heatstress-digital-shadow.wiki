# Adding and Removing Map Layers

This guide explains how to add or remove layers from the Heatstress Digital Shadow map. The application uses **CesiumJS + Resium**, where each layer is a React component rendered as a child of the `<Viewer>` in `CesiumMap.tsx`.

---

## Architecture Overview

All layers live under `src/features/`, grouped by domain. They are composed declaratively inside `<CesiumMap>` in `App.tsx`:

```
App.tsx
  └─ <CesiumMap>                          (src/map/CesiumMap.tsx)
       ├─ <WMSOverlayLayer />             WMS heatmap tiles from QGIS Server
       ├─ <ExistingTreesEntities />        BGT tree dataset (PDOK API)
       ├─ <StaticTreesEntities />          User session trees (GLB models)
       ├─ <UserObjectsEntities />          User-placed objects
       ├─ <BAG3DTileset />                 3D buildings from 3dbag.nl
       └─ <GooglePhotorealisticTileset />  Google 3D Tiles (Cesium Ion)
```

There are **three types of layers** you can add:

| Type | Resium Component | Use case |
|---|---|---|
| **Imagery layer** | `<ImageryLayer>` | Raster tile layers (basemaps, WMS overlays) |
| **3D Tileset** | `<Cesium3DTileset>` | 3D models served as tilesets (buildings, photogrammetry) |
| **Entity layer** | `<Entity>` (multiple) | Individual objects on the map (trees, markers, polygons) |

---

## Adding a New Layer

### Step 1 — Create the feature folder

```
src/features/<your-feature>/
  ├─ YourLayer.tsx        # The Resium component
  └─ lib/                 # Optional: pure logic, API calls, types
       └─ yourApi.ts
```

### Step 2 — Build the layer component

Choose the right pattern based on your layer type:

#### Option A: Imagery Layer (raster tiles)

Use this for WMS services, XYZ tile servers, or any raster imagery.

```tsx
// src/features/my-overlay/MyOverlayLayer.tsx
import { useMemo } from "react";
import { ImageryLayer } from "resium";
import { UrlTemplateImageryProvider } from "cesium";

const TILE_URL = "https://example.com/tiles/{z}/{x}/{y}.png";

export function MyOverlayLayer() {
  const provider = useMemo(
    () => new UrlTemplateImageryProvider({ url: TILE_URL }),
    []
  );

  return <ImageryLayer imageryProvider={provider} />;
}
```

For WMS specifically, use `WebMapServiceImageryProvider`:

```tsx
import { WebMapServiceImageryProvider } from "cesium";

const provider = new WebMapServiceImageryProvider({
  url: "https://example.com/wms",
  layers: "layer_name",
  parameters: { transparent: true, format: "image/png" },
});
```

#### Option B: 3D Tileset

Use this for Cesium 3D Tiles (`.json` tileset or Cesium Ion asset).

```tsx
// src/features/my-tileset/MyTileset.tsx
import { Cesium3DTileset } from "resium";

const TILESET_URL = "https://example.com/tileset.json";

export function MyTileset() {
  return <Cesium3DTileset url={TILESET_URL} />;
}
```

For Ion-hosted assets:

```tsx
import { useEffect, useState } from "react";
import { Cesium3DTileset } from "resium";
import { IonResource } from "cesium";

const ASSET_ID = 123456;

export function MyIonTileset() {
  const [url, setUrl] = useState<IonResource | null>(null);

  useEffect(() => {
    IonResource.fromAssetId(ASSET_ID).then(setUrl).catch(console.error);
  }, []);

  if (!url) return null;
  return <Cesium3DTileset url={url} />;
}
```

#### Option C: Entity Layer (individual objects)

Use this for markers, points, 3D models, or polygons placed at specific coordinates.

```tsx
// src/features/my-markers/MyMarkersEntities.tsx
import { Entity, PointGraphics } from "resium";
import { Cartesian3, Color, HeightReference } from "cesium";

type MarkerData = { id: string; lon: number; lat: number };

type Props = { markers: MarkerData[] };

export function MyMarkersEntities({ markers }: Props) {
  return (
    <>
      {markers.map((m) => (
        <Entity
          key={m.id}
          id={`my-marker-${m.id}`}
          position={Cartesian3.fromDegrees(m.lon, m.lat, 0)}
        >
          <PointGraphics
            pixelSize={8}
            color={Color.RED}
            heightReference={HeightReference.CLAMP_TO_GROUND}
          />
        </Entity>
      ))}
    </>
  );
}
```

For 3D models (`.glb` files), use `<ModelGraphics>` instead of `<PointGraphics>`:

```tsx
<ModelGraphics
  uri="/models/your-model.glb"
  scale={5}
  minimumPixelSize={12}
  heightReference={HeightReference.CLAMP_TO_GROUND}
/>
```

Place `.glb` model files in a location served by Nginx (the `/models/` path is served via the Nginx container).

### Step 3 — Add the component to App.tsx

Import your layer and render it as a child of `<CesiumMap>`:

```tsx
// App.tsx
import { MyOverlayLayer } from "./features/my-overlay/MyOverlayLayer";

// Inside the return, within <CesiumMap>:
<CesiumMap>
  {/* Existing layers... */}

  {showMyLayer && <MyOverlayLayer />}
</CesiumMap>
```

### Step 4 — Add a toggle (optional)

If the layer should be toggleable via the UI:

1. Add state in `App.tsx`:

```tsx
const [showMyLayer, setShowMyLayer] = useState(false);
```

2. Add it to an existing side menu panel or create a new one. The simplest approach is adding a toggle to the existing **Overlay Layers** panel (`OverlayLayersPanel.tsx`).

---

## Adding a New WMS Layer (from QGIS Server)

WMS overlay layers have their own streamlined process since the infrastructure already exists.

### Step 1 — Add the layer to the registry

Open `src/features/wms-overlay/lib/qgisLayers.ts` and add an entry:

```ts
export const QGIS_OVERLAY_LAYERS = [
  // ... existing layers ...
  {
    id: "your-layer-id",          // Must match the QGIS layer name exactly
    label: "Your Layer Name",     // Display name in the UI
    valueLabel: "Value Name",     // Label for GetFeatureInfo values
    unit: "°C",                   // Unit shown next to values
  },
] as const;
```

That's it. The layer will automatically appear in the **Overlay Layers** panel dropdown. The existing `WMSOverlayLayer` component, legend fetching, and GetFeatureInfo click handling all work with it automatically.

### Step 2 — Make sure the layer exists in QGIS

The layer ID must correspond to a layer in the QGIS project file (`map.qgz`) served by QGIS Server. If the layer doesn't exist in the project, WMS requests will return empty tiles.

---

## Removing a Layer

### Removing a map layer component

1. **Delete the render** — Remove the `<YourLayer />` JSX from `App.tsx`'s `<CesiumMap>` children.
2. **Remove the toggle state** — Delete the `useState` and any related handler functions in `App.tsx`.
3. **Remove the UI** — Delete or update any side menu panel entries that reference the layer.
4. **Delete the feature folder** — Remove `src/features/<your-feature>/` entirely.
5. **Clean up imports** — Remove unused imports from `App.tsx`.

### Removing a WMS overlay layer

Simply delete the entry from `QGIS_OVERLAY_LAYERS` in `src/features/wms-overlay/lib/qgisLayers.ts`. The layer will disappear from the UI.

---

## Reference: Existing Layer Implementations

| Layer | File | Type | Data Source |
|---|---|---|---|
| WMS Overlays (PET, Wind, SVF, etc.) | `features/wms-overlay/WMSOverlayLayer.tsx` | Imagery (WMS) | QGIS Server via backend proxy |
| CartoDB Basemap | `features/basemap/BasemapLayer.tsx` | Imagery (XYZ) | CartoDB CDN (no key needed) |
| 3D BAG Buildings | `features/buildings-3d/BAG3DTileset.tsx` | 3D Tileset | `data.3dbag.nl` (public, no key) |
| Google Photorealistic | `features/buildings-3d/GooglePhotorealisticTileset.tsx` | 3D Tileset | Cesium Ion asset 2275207 (needs Ion token) |
| Existing Trees (BGT) | `features/existing-trees/ExistingTreesEntities.tsx` | Entities | PDOK API (public, no key) |
| Session Trees | `features/objects/StaticTreesEntities.tsx` | Entities | Backend session data |
| User Objects | `features/objects/UserObjectsEntities.tsx` | Entities | Local state / backend |

---

## Coordinate System Notes

- **All Cesium positions use WGS84** (longitude, latitude in degrees).
- The backend and QGIS use **RD (Rijksdriehoekscoördinaten / EPSG:28992)**.
- Use `rdToLonLat()` and `lonLatToRd()` from `src/map/utils/crs.ts` when converting between the two.
- WMS requests use **CRS:84** (not EPSG:4326) to keep longitude,latitude axis order.