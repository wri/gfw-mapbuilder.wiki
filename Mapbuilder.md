## Overview

Map Builder is a configurable application which provides an easy means for users to build their own custom mapping applications by combining user data with global GFW data. The application includes powerful forest and land cover analysis tools and customizable analysis and visualization options. User defined data layers are typically hosted on ArcGIS Online or an ArcGIS Portal as services. However, data can also be hosted in other environments such as Map Server or GeoServer. Users who select this hosting approach can register their services with a free ArcGIS online account. Map builder also supports OGC standards such as WMS and Tile Services. 

Map builder is configured through a json. file and users with json. formatting skills can customize the application by editing the value-attribute pairs in the json. Alternatively, users can also configure the application through ArcGIS Online by building a customized application using a form like interface. However, editing the .json file directly provides the user with additional options and greater customization.

## [Plain Attributes](https://github.com/wri/gfw-mapbuilder/wiki/plain-attributes)

Each application includes a set of attribute-value pairs which map builder users can customize by editing the values in the json file. Examples of features which can be edited include the title, subtitle, and logo for the application, the main language and alternative language for the application, the global GFW layers to include in the map, and the optional tabs to include in the application. Each plain attribute is either text, text url (url in quotes) or a Boolean (true/false).

## [Analysis Module](https://github.com/wri/gfw-mapbuilder/wiki/Analysis-Module-Configuration)

The Analysis module provides users with the opportunity to define additional custom analysis modules. These modules are dependent on the gfw widgets registered to the GFW API so users who would like to define a custom module must first create and register and widget.   

## [Layer Panel](https://github.com/wri/gfw-mapbuilder/wiki/Layer-Panel)

The layer panel provides additional options for customizing layers and grouping the layers included in your application.



