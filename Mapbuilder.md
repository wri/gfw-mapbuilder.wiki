## Overview

Map Builder is a configurable application which allows users to build their own mapping application, by combining national data-sets with global GFW data. The application includes powerful forest and land cover analysis tools and customizable analysis and visualization options. National data layers are typically hosted on ArcGIS Online or an ARCGIS Enterprise Server as services and web maps which are then brought into the application using the service or map url. Map builder uses a json. file and users with basic programming skills are able to customize the application by editing the value-attribute pairs in the json.

## Plain Attributes

Each application includes a set of attribute-value pairs which map builder users can customize by editing the values in the json file. Examples of features which can be edited include the title, subtitle, and logo for the application, the main language and alternative language for the application, which GFW global layers to include in the map, abnd which optional tabs are included in the application. Each plain attribute is either text, text url (url in quotes) or a Boolean (true/false).

## Main Properties

Each mapbuilder application includes configurable attributes which a user can define by editing the attribute-value pairs in the json file. The table below lists the main attributes which a user can configure. 

### General Settings

*Property* | *Explanation* | *Data type*|*Example*
--- | --- | ---| ---
**webmap**|ID from ArcGIS Online or Server for web map to use in the mapbuilder application |*string*|`"webmap": "627f5acea77342048f96b470abbdfa4b",`
**title** |Title for the mapbuilder application|*string*|`"title":"My mapbuilder application",`
**subtitle** |Subtitle for mapbuilder application |*string*|`"subtitle":"Make amazing maps",`
**logoUrl** |Url for an image of your organization's logo|*string*|`logoUrl: https://my.gfw-mapbuilder.org/img/gfw-logo.png,`
**logolinkUrl** |Url for the website your application will link to when users click on your organization logo|*string*|`"logoLinkUrl": "https://www.gfw-mapbuilder.org/",`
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
**includeDocumentsTab** |Include documents tab in application|*boolean*|`"includeDocumentsTab":true,`
**includeMeasurementTab** |Include the measurement tab in application|*boolean*|`"includeMeasurementTab":true,`

### Layer / Analysis Settings

*Property* | *Explanation* | *Data type*|*example*
--- | --- | ---| ---
**iso** ||*text*|
**viirsFires** |If true then the viirsFires layer from NASA will be included in the map|*boolean*|`"viirsFires":true,`
**modisFires** |If true then the modisFires layer from NASA will be included in the map|*boolean*|`"modisFires":true,`
**intactForests** |If true then the Intact forests layer which identifies the world’s last remaining unfragmented forest landscapes, will be included in the map|*boolean*|`"intactForests":true,`
**aboveGroundBiomass** |If true then the above ground biomass layer which shows carbon density values of aboveground live woody biomass across the tropics will be included in the map|*boolean*|`"aboveGroundBiomass":true,`
**landcover** |If true then the global land cover layer will be included in the map|*boolean*|`"landcover":true,`
**mangroves** |If true then the global mangrove forest layer will be included in the map|*boolean*|`"mangroves":true,`
**sadAlerts** |If true then the sad alerts layer will be included in the map|*boolean*|`"sadAlerts":true,`
**gladAlerts** |If true then the glad alerts layer will be included in the map|*boolean*|`"gladAlerts":true,`
**terraIAlerts** |If true then the terraIAlerts alerts layer will be included in the map|*boolean*|`"terraIAlerts":true,`
**webmapMenuName** |Heading in menu for user defined group of layers|*text*|`"webmapMenuName":true,`

### Example Code

```json
{
  "webmap": "627f5acea77342048f96b470abbdfa4b",
  "title": "French Title",
  "subtitle": "French Subtitle",
  "logoUrl": "./css/images/gfw-logo.png",
  "logoLinkUrl": "https://www.gfw-mapbuilder.org/",
  "aboutLinkUrl": "",
  "downloadLinkUrl": "",
  "printServiceUrl": "https://gis.forest-atlas.org/server/rest/services/print/ExportWebMap/GPServer/Export%20Web%20Map",
  "maskServiceUrl": "",
  "mapThemeIds": "",
  "mapThemes": "",
  "narrative": "French narrative",
  "includeSubscribeButton": true,
  "includeMyGFWLogin": true,
  "navLinksInNewTab": false,
  "language": "fr",
  "useAlternativeLanguage": true,
  "alternativeWebmap": "6d8d979c2cb54083ba8569b96b6b0f6f",
  "alternativeLanguage": "en",
  "alternativeLanguageTitle": "English Title",
  "alternativeLanguageSubtitle": "English Subtitle",
  "alternativeMapThemes": "",
  "alternativeNarrative": "English Narrative",
  "alternativeWebmapMenuName": "English Menu Title",
  "includeDocumentsTab": true,
  "iso": "COD",
  "activeFires": true,
  "intactForests": true,
  "aboveGroundBiomass": true,
  "landCover": true,
  "mangroves": true,
  "sadAlerts": true,
  "gladAlerts": true,
  "terraIAlerts": true,
  "webmapMenuName": "French Menu title",
  "sharinghost": "https://www.arcgis.com",
  "analyticsCode": "",
}
```


## [Analysis Module](https://github.com/wri/gfw-mapbuilder/wiki/Analysis-Module-Configuration)

The Analysis module provides users with the opportunity to define additional custom analysis modules. These modules are dependent on the gfw widgets registered to the GFW API so users who would like to define a custom module must firest create and register and widget.   

## [Layer Panel](https://github.com/wri/gfw-mapbuilder/wiki/Layer-Panel)

The layer panel provides additional options for customizing the layers and grouping of layers included in your application.



