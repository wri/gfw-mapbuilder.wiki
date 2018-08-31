# Overview

Map builder can be deployed and configured using several different approaches. Available Options include using registering mapbuilder as a configurable application in ArcGIS Online and configuring the application by preparing your own json file. Users can add html to the json file in order to embed the mapbuilder into your own website.

### Deployment through ArcGIS Online

The simplest way to deploy a map builder is to configure the application through ArcGIS Online. The Global Forest Watch project has prepared several [youtube videos](https://github.com/wri/gfw-mapbuilder/wiki/ArcGIS-Online-Deployment) which explain how to register the map builder template with your ArcGIS Online account and create maps and custom map builder applications.

### Edit the base configuration json file

As an alternative, users can configure mapbuilder by editing a json file. Below is the base configuration for the latest version of map builder (1.2.1). The code will be updated as new versions are released. Users should view the [configuration](https://github.com/wri/gfw-mapbuilder/wiki/Configuration) section of the wiki for additional information on how to configure map builder. When preparing a json users are advised to a json validator tool such as [json lint](https://jsonlint.com/) to make sure the json is valid. Notepad++ also includes a plugin called json viewer which can help users structure their json file. Json Viewer is available through the Notepad++ plugin manager.

`ADD CODE`

### Embedding Map builder in your own website

Users can embed Map builder into their own website by adding some simple HTML code. Click [here](https://github.com/wri/gfw-mapbuilder/wiki/Embed-Map-builder-in-your-website) for an overview of how to add map builder into your own website.