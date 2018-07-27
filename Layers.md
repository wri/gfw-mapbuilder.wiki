## Layers

A layer group contains a list of layers. Each layer group must include at least one layer, and the order at the layer level specifies how layers are organized within their group. Each layer must include a unique layer ID.

The table below outlines the value attribute pairs which can be defined for layers.

*Property* | *Explanation* | *Data type*|*Example*
-------:|-----------------------------|----------|----------
id| Unique layer id | *string* |`"id": "GLAD",`
order| Controls the ordering othe  | *string* |`"order": 2,`
opacity|specifies the transparency of the layer upon load,value may range range from 0 to 1. If this value is not specified then the default is *(optional)* |*numeric*|`"opacity":0.5,`
type| Type of layer <p>The following layer types are currently supported<li>tiled</li><li>webtiled</li><li>image</li><li>dynamic</li><li>feature</li><li>graphic</li><li>glad</li><li>terra</li><li>loss</li><li>gain</li></ul></p>     |*string* |`"type": "dynamic",`
Url| Url for the service  | *string* |`"url": "https://gis-gfw.wri.org/arcgis/rest/services/forest_change/MapServer",`
LayerIDs|List of layers from service to include in layer in map (optional)| List |`"layerIds": [2],`
Technical Name| Technical name for the GFW Metadata API *(optional)* | *string* |`"id": "GLAD",`
Visible| Indicates if layer is visible when application opens, if the value is not specified the default is false *(optional)* |boolean |`"visible": true,`
LegendLayer| Layer id for an extra legend on GFW server, used to replace standard legends or add legends to layer which do not have one *(optional)*. | List |`"legendLayer": [0],`
label|Contains a list of label objects|*[Label Objects](https://github.com/wri/gfw-mapbuilder/wiki/Label-Objects)*|```"label": {"en": "Protected Areas","fr": "Zones protégées","sp": "Áreas protegidas"},```
LegendLayer| Layer id for an extra legend on GFW server, used to replace standard legends or add legends to layer which do not have one *(optional)*. | List |`"legendLayer": [0],`
Popup| Specifies the attributes will appear in the data tab when a user clicks on a polygon. *(optional)* Do not include if the layer does not need a popup | Title list and Content list |`"popup": {
						"title": {
							"en": "Active Fires"
						},
						"content": {
							"en": [{
									"label": "Brightness",
									"fieldExpression": "BRIGHTNESS"
								}, {
									"label": "Confidence",
									"fieldExpression": "CONFIDENCE"
								}, {
									"label": "Latitude",
									"fieldExpression": "LATITUDE"
								}, {
									"label": "Longitude",
									"fieldExpression": "LONGITUDE"
								}, {
									"label": "Acquisition Date",
									"fieldExpression": "ACQ_DATE: DateString(hideTime :true)"
								},
								{
									"label": "Acquisition Time",
									"fieldExpression": "ACQ_TIME"
								}
							]`

## Layer Types

<li><b>Tiled</b></li><li><b>Webtiled:</b> Use for layers which are hosted as webtiles, typically hosted in an AWS S3 bucket</li><li><b>Image:</b> Use for layers which are hosted on an Image Server</li><li><b>Dynamic:</b> Use for layers which are hosted on an Map Server, typically ESRI map image services </li><li><b>Feature:</b> Use for layers which are hosted as feature services</li><li><b>Loss: </b></li><li><b>Gain</b></li><li><b>Graphic</b></li><li><b>Glad</b></li><li><b>Terra</b></li></ul>

## Additional Parameters for specific layer types

For some layer types the user has the option to specify additional parameters in order to further customize the application. These parameters are specified below:

### Loss Layer Type

*Property* | *Explanation* | *Data type*|*Example*
-------:|------|----------|----------
MinYear| | *Numeric* |`"minYear": 1,`
MaxYear| | *Numeric* |`"maxYear": 17,`

### Webtiled Layer Type

*Property* | *Explanation* | *Data type*|*Example*
-------:|------|----------|----------
rasterId| | *string* |`"$568",`
bounds| | *List* |`"bounds": [1,16],`
subDomains| |*List* |`"subDomains": [0,1,2,3],`
classes|| *Class List* |  {"en": ["Irrigated croplands","Rainfed croplands","Cropland forest mosaic","Broadleaved evergreen or semi-deciduous forest","Broadleaved deciduous forest","Needleleaved evergreen or deciduous forest","Mixed broadleaved and needleleaved forest","Mosaic of forest, shrubland and grassland","Shrubland","Grassland","Sparse vegetation","Flooded broadleaved forest","Flooded vegetation","Artificial areas","Bare areas","Permanent snow and ice"],

### Image Layer Type

*Property* | *Explanation* | *Data type*|*Example*
-------:|------|----------|----------
Colormap||`List`|"colormap": `[[1,0,179,0]],`

### GLAD Layer Type

*Property* | *Explanation* | *Data type*|*Example*
-------:|------|----------|----------
MinDateValue||`numeric`|"minDateValue": 15e3,
MaxDateValue||`numeric`|"maxDateValue": 999999,
confidence||`List`| [0,1],

### Terra Layer Type

*Property* | *Explanation* | *Data type*|*Example*
-------:|------|----------|----------
MinDateValue||`numeric`|"minDateValue": 4e3,
MaxDateValue||`numeric`|"maxDateValue": 2e4,
MaxZoom||`numeric`| "maxZoom": 10,

## Layer Metadata:

* If the Technical name for a layer is specified then the metadata for the layer will be pulled from the GFW Metdata API
* If the technical name is not specified and the layer or service is hosted in ArcGIS Online or a ArcGIS Server then the metadata will be pulled from the layer description fields. 
* If advanced metadata is specified in ArcGIS Online or ArcGIS Server specified then the advanced metadata will be used.  