---
name: thinkgeo-blazor
description: Build Blazor map pages with ThinkGeo (ThinkGeo.UI.Blazor). Use this skill whenever the user mentions ThinkGeo Blazor, the Blazor MapView component, OverlaysSetting, VectorTileOverlay with FeatureSources or StyleJson, LayerOverlay in a .razor page, RedrawAsync, WhenReady or OnReady, OnClick with ClickedMapViewEventArgs, markers, popups, EditOverlay or BlazorTrackMode, WmtsTileOverlay, Blazor Server versus WebAssembly, Auto or Hybrid, render modes, or symptoms such as a map that never appears, layers that don't update after a change, clicks that do nothing, or a map that works in Blazor Server but not in WebAssembly.
---

# ThinkGeo for Blazor

`ThinkGeo.UI.Blazor` provides a `MapView` component for Razor pages.   Data uses the same `ThinkGeo.Core` API as the desktop products (feature sources, projections, queries).   What happens to the data depends on the version:

- **ThinkGeo 15:** the browser draws the map, with MapLibre GL when everything is in Web Mercator and OpenLayers otherwise.   A `VectorTileOverlay` cuts your `FeatureSources` into vector tiles and the browser draws them from a style document (`StyleJson` or a `MapStyle`).   Classic layers in a `LayerOverlay` still work; they are drawn into image tiles by SkiaSharp wherever the .NET code runs.
- **ThinkGeo 14 and earlier:** an OpenLayers-based client; ThinkGeo's own layers are drawn into tiles **on the server**.

Ask which version the project uses when it matters (check the `ThinkGeo.UI.Blazor` version in the `.csproj`), and default to ThinkGeo 15 for new code.   Search the official samples with `tg_search` in the `blazorHowDoI` namespace, and check names with `tg_api`.   The Blazor guides in the docs (Guides > Blazor: MapView and render modes, overlays and `RedrawAsync`, events, markers and popups, `VectorTileOverlay`, WebAssembly) explain each part.

## Where the code runs (ThinkGeo 15)

| Render mode | Your C# and feature sources run | `VectorTileOverlay` with `FeatureSources` | Classic `LayerOverlay` | Data files |
| --- | --- | --- | --- | --- |
| Interactive Server (Blazor Server, or a Blazor Web App with `@rendermode InteractiveServer`) | On the server | Tiles cut on the server, sent over the circuit | Drawn on the server (on Linux the server needs fontconfig) | Read on the server |
| WebAssembly (standalone, or `@rendermode InteractiveWebAssembly`) | In the browser | Tiles cut in the browser | Needs SkiaSharp's WebAssembly build: `SkiaSharp.NativeAssets.WebAssembly`, `<WasmBuildNative>true</WasmBuildNative>` and the `wasm-tools` workload.   So do `MapStyle` icons drawn from classic styles (`style.Images.Add(name, new PointStyle(...))`) | Downloaded by the app with `HttpClient` and written to its in-memory file system (`Path.GetTempPath()`) before a source opens them |
| Interactive Auto | On the server first, then in the browser | Both of the above | Both of the above | The page must load data in a way that works in both places |

- **WebAssembly limits:** formats that need a native library (GDAL formats, CAD, Esri File Geodatabase) and databases reached over the network (SQL Server, PostgreSQL, Oracle) don't run in the browser.   Keep those on a server and send the browser what it needs, through an API of the app's own or as vector tiles.   Web services (WFS, OGC API - Features) are requested by the browser itself, so they must allow your site's origin (CORS).
- **Secrets:** everything in a WebAssembly app is downloaded to the browser, so connection strings and credentials stay on a server.   A Cloud basemap key in the browser must be a JavaScript key restricted to your domain.
- **ThinkGeo 14:** `LayerOverlay` is not supported in WebAssembly or Hybrid; recommend Blazor Server for any map that shows the user's own data.

## Setup

- Package: `ThinkGeo.UI.Blazor`, plus any extension packages the data needs, all at the same version (see `thinkgeo-code-example/references/package-map.md`).   ThinkGeo 15 targets .NET 8 and .NET 10.
- `_Imports.razor`: `@using ThinkGeo.Core` and `@using ThinkGeo.UI.Blazor`.
- **Interactivity:** in a .NET 8+ Blazor Web App, the page (or the app, in `App.razor`) needs an interactive render mode, for example `@rendermode InteractiveServer`; without it the map renders statically and stays empty.   The older Blazor Server structure (`Startup.cs`, `_Host.cshtml`) is interactive by default.
- **Client assets load automatically** (since 14.5) from `_content/ThinkGeo.UI.Blazor/`.   Remove old `cdn.thinkgeo.com/blazor/1.0.0/` script and stylesheet tags when upgrading to 15.
- Licensing depends on the version.   ThinkGeo 15 and later: the build checks the developer's Web key (`web.thinkgeokey`) and the server needs nothing.   ThinkGeo 14 and earlier: same Product Center tab as desktop, and a server needs a runtime license.   See `thinkgeo-code-example/references/licensing.md`.
- ThinkGeo Cloud basemaps take a JavaScript-type `ApiKey`, restricted to your domain (see the `thinkgeo-cloud-maps` skill).

## A map page (ThinkGeo 15)

Parcels from a State Plane shapefile, drawn in the browser; a click highlights the parcel and shows its owner.

```razor
@page "/parcels"
@rendermode InteractiveServer
@inject IWebHostEnvironment Env
@using System.Collections.ObjectModel

<MapView Id="map" MapUnit="GeographyUnit.Meter" Zoom="14"
         Center="@(new PointShape(-10778000, 3912000))"
         Width="100" Height="100" MapViewSizeUnitType="MapViewSizeUnitType.Percentage"
         OnClick="OnMapClick">
    <OverlaysSetting>
        <ThinkGeoCloudVectorMapsOverlay Id="basemap" ApiKey="@cloudApiKey" MapType="ThinkGeoCloudVectorMapsMapType.Light" />
        <VectorTileOverlay Id="parcels" FeatureSources="@parcels" StyleJson="@parcelsJson" />
        <VectorTileOverlay Id="highlight" @ref="highlightOverlay" FeatureSources="@highlight" StyleJson="@highlightJson" />
    </OverlaysSetting>
</MapView>

<p>@ownerName</p>

@code {
    private readonly string cloudApiKey = "YOUR_API_KEY";   // load from configuration in a real app
    private GeoCollection<FeatureSource> parcels = null!;
    private ShapeFileFeatureSource parcelQuery = null!;
    private readonly InMemoryFeatureSource highlighted = new();
    private GeoCollection<FeatureSource> highlight = null!;
    private VectorTileOverlay highlightOverlay = null!;   // set by @ref after the first render
    private string? ownerName;

    // Each key is the "source-layer" the style's layers name.
    private const string parcelsJson = """{ "layers": [ { "type": "line", "source-layer": "parcels", "paint": { "line-color": "#696969", "line-width": 1 } } ] }""";
    private const string highlightJson = """{ "layers": [ { "type": "fill", "source-layer": "highlight", "paint": { "fill-color": "rgba(255,165,0,0.3)", "fill-outline-color": "#FFA500" } } ] }""";

    private ShapeFileFeatureSource ParcelSource() =>
        new(Path.Combine(Env.ContentRootPath, "App_Data", "Parcels.shp")) { ProjectionConverter = new ProjectionConverter(2276, 3857) };

    protected override void OnInitialized()
    {
        parcels = new() { { "parcels", ParcelSource() } };
        parcelQuery = ParcelSource();   // the overlay owns its source; query through another
        highlight = new() { { "highlight", highlighted } };
    }

    private async Task OnMapClick(ClickedMapViewEventArgs e)
    {
        var clicked = new PointShape(e.WorldX, e.WorldY);   // map coordinates (3857 here)
        Collection<Feature> hits;
        parcelQuery.Open();
        try { hits = parcelQuery.SpatialQuery(clicked, QueryType.Contains, new[] { "OWNER_NAME" }); }
        finally { parcelQuery.Close(); }

        highlighted.InternalFeatures.Clear();
        foreach (var f in hits) highlighted.InternalFeatures.Add(f);
        ownerName = hits.FirstOrDefault()?.ColumnValues["OWNER_NAME"];

        await highlightOverlay.RedrawAsync();   // a collection changed, not a parameter: redraw
    }
}
```

## A map page with classic layers (ThinkGeo 14, still supported in 15)

```razor
@page "/parcels"
@rendermode InteractiveServer
@inject IWebHostEnvironment Env

<MapView Id="map" MapUnit="GeographyUnit.Meter" Zoom="12"
         Center="@(new PointShape(-10776838, 3912346))"
         Width="100" Height="100" MapViewSizeUnitType="MapViewSizeUnitType.Percentage"
         OnClick="OnMapClick">
    <OverlaysSetting>
        <ThinkGeoCloudVectorMapsOverlay Id="basemap" ApiKey="@cloudApiKey" MapType="ThinkGeoCloudVectorMapsMapType.Light" />
        <LayerOverlay Id="parcels" Layers="@parcelLayers" />
        <LayerOverlay Id="highlight" @ref="highlightOverlay" Layers="@highlightLayers" />
    </OverlaysSetting>
</MapView>

<p>@ownerName</p>

@code {
    private readonly string cloudApiKey = "YOUR_API_KEY";   // load from configuration in a real app
    private GeoCollection<LayerBase> parcelLayers = new();
    private GeoCollection<LayerBase> highlightLayers = new();
    private LayerOverlay highlightOverlay = null!;     // set by @ref after the first render
    private ShapeFileFeatureLayer parcels = null!;
    private InMemoryFeatureLayer highlight = null!;
    private string? ownerName;

    protected override void OnInitialized()
    {
        parcels = new ShapeFileFeatureLayer(Path.Combine(Env.ContentRootPath, "App_Data", "Parcels.shp"));
        parcels.FeatureSource.ProjectionConverter = new ProjectionConverter(2276, 3857);
        parcels.ZoomLevelSet.ZoomLevel01.DefaultAreaStyle = AreaStyle.CreateSimpleAreaStyle(GeoColors.Transparent, GeoColors.DimGray, 1);
        parcels.ZoomLevelSet.ZoomLevel01.ApplyUntilZoomLevel = ApplyUntilZoomLevel.Level20;
        parcelLayers.Add(parcels);

        highlight = new InMemoryFeatureLayer();
        highlight.ZoomLevelSet.ZoomLevel01.DefaultAreaStyle = AreaStyle.CreateSimpleAreaStyle(GeoColor.FromArgb(80, GeoColors.Orange), GeoColors.Orange, 2);
        highlight.ZoomLevelSet.ZoomLevel01.ApplyUntilZoomLevel = ApplyUntilZoomLevel.Level20;
        highlightLayers.Add(highlight);
    }

    private async Task OnMapClick(ClickedMapViewEventArgs e)
    {
        var clicked = new PointShape(e.WorldX, e.WorldY);   // map coordinates (3857 here)
        parcels.Open();
        Collection<Feature> hits;
        try { hits = parcels.QueryTools.GetFeaturesContaining(clicked, new[] { "OWNER_NAME" }); }
        finally { parcels.Close(); }

        highlight.InternalFeatures.Clear();
        foreach (var f in hits) highlight.InternalFeatures.Add(f);
        ownerName = hits.FirstOrDefault()?.ColumnValues["OWNER_NAME"];

        await highlightOverlay.RedrawAsync();   // the map doesn't redraw on its own after data changes
    }
}
```

## Rules

1. **Declare overlays in markup, data in code.** `MapView` holds settings blocks: `OverlaysSetting` (basemaps, `VectorTileOverlay`s and `LayerOverlay`s, drawn in order, the first at the bottom), `MarkerOverlaySetting`, `PopupOverlaySetting`, `EditOverlaySetting`, `MapToolsSetting`, and `AdornmentOverlaySetting`.   Give every overlay a unique `Id`.
2. **Two kinds of change.** A changed parameter value (`IsVisible`, `StyleJson`, a new `FeatureSources` collection) is applied when the page renders; nothing else to call.   A change inside an object the overlay already holds (features added to a source, a style object edited, layer features or styles changed) is invisible to it: keep a reference with `@ref` and call `await overlay.RedrawAsync()`.   Redraw only the overlay that changed, once per batch of changes.   Put changing data (highlights, results) in its own overlay so the static data isn't redrawn too.
3. **Wait for the map before redrawing.** `MapView` methods (`ZoomToAsync`, `SetCenterAsync`, `GetCurrentExtentAsync`, ...) wait for the map on their own.   An overlay's `RedrawAsync` throws *The Overlay is not initialized yet* until the map is ready: `await map.WhenReady` first when the call can come early (from `OnAfterRenderAsync(firstRender)`, a timer, a button clicked before the map loads), or react to the map's `OnReady`.   Calls from outside a Blazor event handler (timers, `Task.Run`, message handlers) go through `InvokeAsync`.
4. **Click coordinates are in map units.** `ClickedMapViewEventArgs.WorldX` and `WorldY` are in the map's `MapUnit` (meters for Spherical Mercator).   A source or layer with a `ProjectionConverter` takes those coordinates directly in its queries; don't convert them yourself.
5. **Projection:** cloud basemaps and most web tiles are Spherical Mercator, so use `GeographyUnit.Meter` and give every source in another projection a `ProjectionConverter(dataEpsg, 3857)`.
6. **Set the map's size.** `Width` and `Height` with `MapViewSizeUnitType` (`Pixel`, `Percentage`, or `Em`), or size its container with CSS.   A map whose container has no height doesn't appear.
7. **Vector tiles (ThinkGeo 15):** `VectorTileOverlay` takes `FeatureSources` (a `GeoCollection<FeatureSource>` keyed by the style's `"source-layer"` names) and a style: `StyleJson` (text or a URL) or `Style` (a `MapStyle`), not both.   A style layer whose `"source-layer"` matches no key draws nothing.   In-memory sources up to `PushThreshold` (5000) features are handed to the browser whole.   A source given to a `VectorTileOverlay` belongs to it: query through a second instance of the source.   `FeatureSources` need the MapLibre renderer (Web Mercator, `MapViewRenderer.Auto` or `MapLibre`).   A `StyleJson` the browser can't read leaves the overlay undrawn and says why in the browser console.
8. **Markers and popups:** a `SimpleMarkerOverlay` in `MarkerOverlaySetting` holds `Marker`s in its `Markers` collection (add, then `RedrawAsync`) or renders one per item of `MarkerSource` through a `MarkersSetting` template; its `OnClick` reports `ClickedMarkerOverlayEventArgs.ClickedMarker`.   Setting `Marker` parameters in code raises the BL0005 analyzer warning, which is safe to suppress there.   A `Popup` inside a `PopupOverlay` is on the map for as long as it is in the markup: put it in an `@if` and clear the field in `OnClose`.   See the "Markers", "Popups" and "Mark the Places" samples.
9. **Drawing and editing:** `EditOverlay` sets `TrackMode` (`BlazorTrackMode.Point`, `LineString`, `Polygon`, `Circle`, `Rectangle`, `Modify`, `None`) and reports results through `OnFeatureDrawn`, `OnFeatureModified`, and `OnFeatureClick`.   Check the event argument types with `tg_api` and the "Edit Features" sample before writing handlers.
10. **Navigation from code:** use the `MapView` methods `ZoomToAsync`, `ZoomToExtentAsync`, `SetCenterAsync`, `ZoomToCenterAsync`, `PanToAsync`, `ZoomInAsync`, `ZoomOutAsync`, and `GetCurrentExtentAsync` through an `@ref` to the map.   `Center` and `Zoom` are read once, when the map is created.
11. **ThinkGeo 14 vector tiles:** `VectorTileOverlay` there takes only a MapLibre Style JSON URL or text in `StyleJson` and has no server tile cache; `MvtTilesAsyncLayer` in a `LayerOverlay` is drawn on the server and supports caching.   Don't mix `VectorTileOverlay` and `WmtsTileOverlay` in one 14.x map: they use different renderers and misalign at world zoom.

## Troubleshooting quick list

| Symptom | Check first |
| --- | --- |
| Map never appears | Interactive render mode; container height (rule 6); browser console errors |
| Data doesn't show | `"source-layer"` names against the `FeatureSources` keys (rule 7); `ProjectionConverter` (rule 5); data path from the content root; for classic layers, zoom-level styles with `ApplyUntilZoomLevel.Level20` |
| Changes don't appear | `RedrawAsync` on the overlay (rule 2) |
| *The Overlay is not initialized yet* | `RedrawAsync` before the map was ready (rule 3) |
| Clicks do nothing | Interactive render mode; `OnClick` declared on the `MapView` tag and taking `ClickedMapViewEventArgs` |
| Works on Blazor Server, blank in WebAssembly | ThinkGeo 15: the data wasn't downloaded into the browser, the format needs a native library or a database server, or a `LayerOverlay` without SkiaSharp's WebAssembly build.   ThinkGeo 14: `LayerOverlay` isn't supported in WebAssembly |
| Watermark | ThinkGeo 15: built without a key (a `TG0001` trial build), so rebuild with the key.   ThinkGeo 14: the runtime license on the server (`licensing.md`) |
