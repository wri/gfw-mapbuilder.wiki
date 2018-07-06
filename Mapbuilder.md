## Overview

Map Builder is a configurable application which allows users to build their own mapping portal, by combining national data-sets with global GFW data. The application includes powerful analytical tools and customizable analysis and visualization options. Custom data layers are typically hosted on ArcGIS Online or an ARCGIS Enterprise Server as services and web maps which are then brought into the application. Map builder users a json. file and users with basic programming skills are able to customize the application by editing the value-attribute pairs in the json.   

## Main Properties

Each mapbuilder application includes configurable attributes which a user can define by editing the attribute-value pairs in the json file. The table below lists the main attributes which a user can configure. 

### General Settings

*Property* | *Explanation* | *Data type*|*example*
--- | --- | ---| ---
**title** ||*string*|
**subtitle** ||*string*|
**logoUrl** ||*string*|
**logolinkUrl** ||*string*|
**aboutLinkUrl** ||*string*|
**downloadLinkUrl** ||*string*|
**printServiceUrl** ||*string*|
**maskServiceUrl** ||*string*|
**mapThemeIds** ||*string*|
**mapThemes** ||*string*|
**narrative** ||*string*|
**hideHeader** ||*boolean*|
**hideFooter** ||*boolean*|
**includeMyGFWLogin** ||*boolean*|
**navLinksInNewTab** ||*boolean*|
**sharinghost** ||*text*|

### Language Settings

*Property* | *Explanation* | *Data type*|*example*
--- | --- | ---| ---
**language** ||*text*|
**useAlternativeLanguage** ||*boolean*|
**alternativeWebmap** ||*text*|
**alternativeLanguage** ||*text*|
**alternativeLanguageTitle** ||*text*|
**alternativeLanguageSubTitle** ||*text*|
**alternativeMapThemes** ||*text*|
**alternativeNarrative** ||*text*|
**alternativeWebmapMenuName** ||*text*|

### Tab Settings

*Property* | *Explanation* | *Data type*|*example*
--- | --- | ---| ---
**includeDocumentsTab** ||*boolean*|
**includeMeasurementTab** ||*boolean*|

### Layer / Analysis Settings

*Property* | *Explanation* | *Data type*|*example*
--- | --- | ---| ---
**iso** ||*text*|
**viirsFires** ||*boolean*|
**modisFires** ||*boolean*|
**intactForests** ||*boolean*|
**aboveGroundBiomass** ||*boolean*|
**landcover** ||*boolean*|
**mangroves** ||*boolean*|
**sadAlerts** ||*boolean*|
**gladAlerts** ||*boolean*|
**terraIAlerts** ||*boolean*|
**webmapMenuName** ||*boolean*|

## Analysis Moduale

The Analysis module provides users with the opportunity to define additional custom analysis modules. These modules are dependent on the gfw widgets registered to the GFW API so users who would like to define a custom module must firest create and register and widget.   

## Layer Groups

