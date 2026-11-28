---
type: llm
focus:
  source: file
  path: "BlazorMap/Components/Pages/Parcels.razor"
---

This is a Razor page for a .NET 8 Blazor Web App with a ThinkGeo map: a State Plane (EPSG:2276) parcel shapefile over a ThinkGeo Cloud basemap; clicking a parcel highlights it and shows OWNER_NAME.

PASS only if all of these hold:
- The page uses interactive server rendering (`@rendermode InteractiveServer` or equivalent) so the click event works.
- A `MapView` with `MapUnit` meters contains a Cloud basemap overlay using `ApiKey` (a placeholder or configuration value, never a ClientId/ClientSecret pair) and the parcels in one of two ways: a `VectorTileOverlay` whose `FeatureSources` holds a `ShapeFileFeatureSource` with `ProjectionConverter(2276, 3857)` and a style whose `"source-layer"` matches its key (ThinkGeo 15), or a `LayerOverlay` whose `Layers` holds a `ShapeFileFeatureLayer` with that converter (classic, ThinkGeo 14 and 15).
- The data path comes from the content root (for example `IWebHostEnvironment.ContentRootPath`), not a bare relative path or the current directory.
- `OnClick` takes `ClickedMapViewEventArgs`, builds a point from `WorldX`/`WorldY` without converting it manually, queries for features containing it with the OWNER_NAME column, and opens and closes the layer or source around the query.   With a `VectorTileOverlay`, the query goes through a source instance other than the one in its `FeatureSources`.
- The highlight goes into a separate layer or overlay, and the code calls `RedrawAsync()` on that overlay (through `@ref`) after changing it.

FAIL if any item is missing or wrong, or if the code uses a ThinkGeo API name that looks invented.
