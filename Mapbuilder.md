## Overview

Map Builder is a configurable application which allows users to build their own mapping application, by combining national data-sets with global GFW data. The application includes powerful forest and land cover analysis tools and customizable analysis and visualization options. National data layers are typically hosted on ArcGIS Online or an ARCGIS Enterprise Server as services and web maps which are then brought into the application using the service or map url. Map builder uses a json. file and users with basic programming skills are able to customize the application by editing the value-attribute pairs in the json.

-## [Plain Attributes](https://github.com/wri/gfw-mapbuilder/wiki/plain-attributes)
-Each application includes a set of attribute-value pairs which map builder users can customize by editing the values in the json file. Examples of features which can be edited include the title, subtitle, and logo for the application, the main language and alternative language for the application, which GFW global layers to include in the map, abnd which optional tabs are included in the application. Each plain attribute is either text, text url (url in quotes) or a Boolean (true/false).

## [Analysis Module](https://github.com/wri/gfw-mapbuilder/wiki/Analysis-Module-Configuration)

The Analysis module provides users with the opportunity to define additional custom analysis modules. These modules are dependent on the gfw widgets registered to the GFW API so users who would like to define a custom module must firest create and register and widget.   

## [Layer Panel](https://github.com/wri/gfw-mapbuilder/wiki/Layer-Panel)

The layer panel provides additional options for customizing the layers and grouping of layers included in your application.



