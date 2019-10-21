### Esri Basemaps
GFW MapBuilder supports a variety of Esri Basemap choices. Esri Vector Basemaps are not supported. Currently supported basemaps include: 

1. Topographic
2. Imagery
3. Imagery with labels
4. Streets
5. Dark gray canvas
6. Light gray canvas
7. National Geographic
8. Terrain with labels
9. Oceans
10. OpenStreetMap
11. USGS national map
12. USA topo maps

![2019-10-16_18-15-54](https://user-images.githubusercontent.com/13664037/66963188-12c5bc80-f041-11e9-8b03-6043bffb5024.png)

### WRI Basemaps
GFW MapBuilder supports two [WRI Basemaps](https://github.com/wri/basemaps):

Basemap name | Description | Mapbox ID
-- | -- | --
WRI Mono | Plain canvas backdrop | wri.c974eefc
WRI Contextual | Contextual backdrop | wri.b71b0f45

![2019-10-16_18-22-32](https://user-images.githubusercontent.com/13664037/66963596-0ee66a00-f042-11e9-9e9c-b5e345cc3d47.png)


### Using Your Own Basemap
In addition to the Esri and WRI basemaps, you can also use your own custom basemap.

Workflow
1. Create an ArcGIS Online Web Map that uses your desired basemap.
2. In the GFW MapBuilder resources file, update the property `useWebmapBasemap: true`