# Adding / Removing Pages

> **Prerequisite:** QGIS must be installed for this.

## Adding Your Own Map

1. Open the file `starting-map.qgz` (located at `root → data → server`).
2. Import your map into the QGIS file and save.
   - Don't worry about the other layers — you can just select **"Keep unavailable layers"**.
3. The layer you are importing must always be placed in the `server` folder — the same folder where `starting-map.qgz` is located.
4. Add the layer to the code in [qgisLayers.ts](../frontend/src/features/wms-overlay/lib/qgisLayers.ts) file like this:

   ```ts
   { id: "layer_name", label: "label_name" },
   ```

   - The `id` must match the **layer name** in QGIS exactly.
   - The `label` is what's displayed in the frontend.

5. Make sure the correct **style** is applied to the layer.
6. Make sure the **session folder** is empty.
7. **Restart all Docker containers.**

## Adding a WFS/WMS Layer

Follow the same process:

1. Follow the standard QGIS steps for adding a WFS/WMS layer.
2. Then repeat the same steps listed above (import, add to `qgisLayers.ts`, apply style, clear session folder, restart containers).


## Removing a map.

To remove a map simply remove the map from the starting map and restart all services.

