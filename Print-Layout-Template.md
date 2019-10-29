The print layout template specifies the ArcGIS Geo-processing print service which is used to print your map as a PDF. The steps below outline how to download the default MapBuilder printlayout template, customize it, and publish your own version to your own ArcGIS Server.

1. Download the [Layout Template MXD](http://wri-sites.s3.amazonaws.com/forest-atlas.org/assets.forest-atlas.org/shared/help/GFW_Mapbuilder_Landscape.mxd), modify as needed and save it in an empty folder on your ArcGIS server.

2. Run the Export Web Map tool from the Server ToolBox

![Export webmap](http://wri-sites.s3.amazonaws.com/forest-atlas.org/assets.forest-atlas.org/shared/help/export_webmap.png)

3. Select the folder with the MXD as Layout Template Folder and the MXD itself as Layout Template. Pick an output folder in which the export files shall be saved

![Export webmap dialog](http://wri-sites.s3.amazonaws.com/forest-atlas.org/assets.forest-atlas.org/shared/help/export_webmap_dialog.png)

4. Open the result window and share the Export Web Map tool as geoprocessing service

![Export webmap results](http://wri-sites.s3.amazonaws.com/forest-atlas.org/assets.forest-atlas.org/shared/help/export_webmap_results.png)

5. Make sure your service executes Synchronous

![Export webmap service](http://wri-sites.s3.amazonaws.com/forest-atlas.org/assets.forest-atlas.org/shared/help/export_webmap_service.png)