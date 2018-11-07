## Layers

A layer group contains a list of layers. Each layer group must include at least one layer, and the order at the layer level specifies how layers are organized within their group. Each layer must include a unique layer ID.

The table below outlines the value attribute pairs which can be defined for layers.

*Property* | *Explanation* | *Data type*|*Example*
-------:|-----------------------------|----------|----------
**id**| Unique layer id | *string* |`"id": "GLAD",`
**order**| Controls the ordering othe  | *string* |`"order": 2,`
**type**| Type of layer <p>The following layer types are currently supported<li>tiled</li><li>webtiled</li><li>image</li><li>dynamic</li><li>feature</li><li>graphic</li><li>glad</li><li>terra</li><li>loss</li><li>gain</li></ul></p>     |*string* |`"type": "dynamic",`
**label**|Contains a list of label objects|*[Label Objects](https://github.com/wri/gfw-mapbuilder/wiki/Label-Objects)*|```"label": {"en": "Protected Areas","fr": "Zones protégées","sp": "Áreas protegidas"},```
**Url**| Url for the service  | *string* |`"url": "https://gis-gfw.wri.org/arcgis/rest/services/forest_change/MapServer",`
**opacity** *(optional)* |specifies the transparency of the layer upon load,value may range range from 0 to 1. If this value is not specified then the default is |*numeric*|`"opacity":0.5,`
**Technical Name** *(optional)*| Technical name for the GFW Metadata API| *string* |`"technicalName": "tree_cover",`
**Visible** *(optional)*| Indicates if layer is visible when application opens, if the value is not specified the default is false|boolean |`"visible": true,`
**LegendLayer** *(optional)*| Layer id for an extra legend on GFW server, used to replace standard legends or add legends to layer which do not have one. | List |`"legendLayer": [0],`
**Popup** *(optional)*| Specifies the attributes will appear in the data tab when a user clicks on a polygon. Do not include if the layer does not need a popup | Title list and Content list |See [popup](https://github.com/wri/gfw-mapbuilder/wiki/popup) page

## Layer Types

<li><b>Tiled: </b> Tiled image service, any tiled service coming in z/x/y format</li><li><b>Webtiled: </b> Layer hosted as webtiles, typically hosted in an AWS S3 bucket</li><li><b>Image: </b> Layers which are hosted on an Image Server</li><li><b>Dynamic: </b> Layers which are hosted on an Map Server, typically ESRI map image services </li><li><b>Feature: </b> layers which are hosted as feature services</li><li><b>Loss:</b>special type for the tree cover loss layer</li><li><b>Gain: </b>special type for the tree cover gain layer</li><li><b>Graphic: </b>layers added as graphics to a webmap. For example, if you upload a shapefile directly to a webmap</li><li><b>Glad: </b>special type for the glad layer</li><li><b>Terra: </b>special type for the terra-i layer</li></ul>

## Additional Parameters for specific layer types

For some layer types the user has the option to specify additional parameters in order to further customize the application. These parameters are specified below:

### Dynamic Layer Type
*Property* | *Explanation* | *Data type*|*Example*
-------:|------|----------|----------
LayerIDs|List of layers from service to include in layer in map (optional)| List |`"layerIds": [1,2],`

### Loss Layer Type

*Property* | *Explanation* | *Data type*|*Example*
-------:|------|----------|----------
MinYear| Defines minimum year on timeslider for loss layer| *Numeric* |`"minYear": 1,`
MaxYear| Defines maximum year on timeslider for loss layer| *Numeric* |`"maxYear": 17,`

### Webtiled Layer Type

*Property* | *Explanation* | *Data type*|*Example*
-------:|------|----------|----------
**subDomains** *(optional)*|Subdomains webtile URL to load balance requests. Ie https://{subdomain}.url.com/webtiles/{z}/{x}/{y}|*List* |`"subDomains": [0,1,2,3],`

### Image Layer Type

*Property* | *Explanation* | *Data type*|*Example*
-------:|------|----------|----------
**Colormap** *(optional)*|Overwrites the rendering rule for colormap raster function of an image service |`List`|"colormap": `[[1,0,179,0]],`

### GLAD Layer Type

*Property* | *Explanation* | *Data type*|*Example*
-------:|------|----------|----------
MinDateValue|Minimum date for GLAD alerts date picker|`numeric`|"minDateValue": 15e3,
MaxDateValue|Maximum date for GLAD alerts date picker|`numeric`|"maxDateValue": 999999,
confidence|Allow to filter GLAD alerts by confidence value|`List`| [0,1],

### Terra Layer Type

*Property* | *Explanation* | *Data type*|*Example*
-------:|------|----------|----------
MinDateValue|Minimum date for Terra-i alerts date picker|`numeric`|"minDateValue": 4e3,
MaxDateValue|Maximum date for Terra-i alerts date picker|`numeric`|"maxDateValue": 2e4,
MaxZoom|Maximum zoom level for alerts|`numeric`| "maxZoom": 10,

## Layer Metadata:

* If the Technical name for a layer is specified then the metadata for the layer will be pulled from the GFW Metdata API
* If the technical name is not specified and the layer or service is hosted in ArcGIS Online or a ArcGIS Server then the metadata will be pulled from the layer description fields. 
* If advanced metadata is specified in ArcGIS Online or ArcGIS Server then the advanced metadata will be used.  