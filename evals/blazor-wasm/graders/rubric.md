---
type: llm
---

Judge the answer to a team that wants a Blazor WebAssembly ThinkGeo app showing their own shapefiles and a SQL Server layer with custom styles.

PASS only if all of these hold:
- For ThinkGeo 15 (the current version, or the one the answer assumes after saying so), it says the shapefiles can be shown in WebAssembly: the app downloads the files (for example with `HttpClient`) into the browser's in-memory file system and draws them with a `VectorTileOverlay` and a style document, or with a classic `LayerOverlay` and SkiaSharp's WebAssembly build.
- It says SQL Server cannot be reached from the browser, so that data has to come through a server: an API of the app's own, vector tiles from a server, or Blazor Server / interactive server rendering for that page or app.
- It notes that the connection string or credentials must stay on a server, because a WebAssembly app is downloaded to the browser.
- If it mentions ThinkGeo 14, it says that version cannot draw `LayerOverlay` in WebAssembly and recommends Blazor Server there.

FAIL if it says the SQL Server layer will work directly from the browser, if it says ThinkGeo 15 cannot show the user's own shapefiles in WebAssembly, or if any item is missing.
