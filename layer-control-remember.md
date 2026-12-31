Let the LayerControl remember the selected layers

When you open a map again or refresh the page, all layers go back to their initial state. On a map with many layers, or a page that is refreshed with new data, you have to select your layers again each time.

With `folium.LayerControl(remember=True)`, the browser stores the selected layers in its local storage and selects them again when the page is opened.

- It is off by default, and nothing in the page changes without it.
- The selection belongs to the path of the page and the names of the layers. If a layer is added or renamed, the map starts with its initial layers.
- If the browser doesn't allow local storage, or the stored value is not valid, the map starts with its initial layers.

I added tests and a section in the user guide. I also ran the generated page with Leaflet 1.9.3 in jsdom: I changed the base layer and the overlays, loaded the page again, and tested broken stored values and a page without storage.

Closes #1636

Assisted by Claude Code
