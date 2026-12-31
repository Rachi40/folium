Add a Legend plugin

There is no simple way to explain the colors of markers, lines or areas on a map. A colormap is meant for a range of numbers, so for categories people write their own HTML and add it to the figure, as in the example with pie chart icons in our docs.

This adds a `Legend` plugin:

```python
from folium.plugins import Legend

Legend({"Park": "green", "Water": "#3388ff"}, title="Land use").add_to(m)
```

- It is a Leaflet control, so it is part of the map: it moves aside for other controls in the same corner, and it works with several maps on a page and in `DualMap`.
- When you add it to a layer, such as a `FeatureGroup`, it is only shown while that layer is on the map, like the legend of a colormap.
- `shape` shows the colors as a square, a circle or a line, and `position` sets the corner.
- Labels are added as text, so they can contain any character.
- A long legend gets a scroll bar.

I added tests and a page in the user guide. I also ran the generated page with Leaflet 1.9.3 in jsdom, to check that legends in shown and hidden layers appear and disappear with them. I have not looked at it in a real browser yet.

Closes #528
Closes #1079

Assisted by Claude Code
