GFW has created a version of the MapBuilder template which is publicly available on ArcGIS Online. To use this application template, follow the directions in our How to guides:

* [Organization Account](http://s3.amazonaws.com/gfw.blog/Training%20Guides/GFW%20MapBuilder%20-%20Organization%20Account%20Tutorial_FINAL.pdf)
* [Public Account](http://s3.amazonaws.com/gfw.blog/Training%20Guides/GFW%20MapBuilder%20-%20Free%20Public%20Account%20Tutorial_FINAL.pdf)

Users who have created their own MapBuilder configuration can elect to deploy the MapBuilder application as an [ArcGIS Online Application Template](https://doc.arcgis.com/en/arcgis-online/create-maps/create-app-templates.htm). This allows users to create customized versions of the MapBuilder instance without manipulating a configuration file. When MapBuilder is deployed as an application template users will only be able to modify the plain [attribute settings](https://github.com/wri/gfw-mapbuilder/wiki/Plain-Attributes).  To start, you must first host your MapBuilder application on your own web server. MapBuilder applications created using the WRI CMS can also be deployed as application templates in ArcGIS Online.

To create your MapBuilder application template:

1) Sign in to your ArcGIS Online Organization account

2) Click add item, and select an application

3) Complete the form to create your template as shown in the screenshoot below.
* For the application purpose, select configurable and select Javascript as the API as shown below.
* Copy the Url for your MapBuilder application which is hosted on your own server. 
   * For example, the url for the GFW MapBuilder application is http://my.gfw-mapbuilder.org/v1.latest/
   * https://cod.forest-atlas.org/map would be an example of a MapBuilder application created through the CMS
* Give your new MapBuilder application a title and relevant tags then click add item

![](https://wri-sites.s3.amazonaws.com/gfw-mapbuilder.org/wiki/mapbuilder_apptemplate.png)

4) To make the application configurable, go to the settings tab of your item in ArcGIS Online and update the configuration parameters. The default configuration panel can be copied from the WRI githhub repository and is located here: https://github.com/wri/gfw-mapbuilder/blob/master/config-panels/standardConfigurationPanel.json

5) You may wish to modify the configuration settings to only make certain customization settings configurable. By default, the configuration panel includes options for customizing most of the settings in the [plain attribute settings](https://github.com/wri/gfw-mapbuilder/wiki/Plain-Attributes).

6) In order to make your application template available to the public through ArcGIS Online it must be shared publicly.

The following steps will need to be performed by a Administrator on your ArcGIS Online Account. These steps will allow anyone in your Organization to easily access and use your MapBuilder application template.  

1) Your new application template should be added to a custom group containing your Organization's Configurable application templates. First, we must create a new group.

* create a group to house your configurable applications. To do this, click “Groups” then click “+ Create Group” in the upper left corner.
* Name your Group application templates and add any applicable tags and modify group settings based on your Organization's needs. **Note:** Group membership should be limited to your organization. Group members should only be able to edit their
own items.
* Click create group

2) Next, add your MapBuilder application template to the **Application Templates** group by clicking share on the items page and sharing the application template with your group as shown below.

![](https://wri-sites.s3.amazonaws.com/gfw-mapbuilder.org/wiki/Application_template.png)

3) Lastly, designate the application template group you created as the default group for configurable applications. To perform this step.

* Click “Organization” then click “Settings” and select the “Map” section of settings

![](https://wri-sites.s3.amazonaws.com/gfw-mapbuilder.org/wiki/Applicationtemplate_settings%20.png)

* Scroll down to the “Configurable Apps” section of settings. From the drop-down, select the group that you created in Step 1. Check the box to “Share the Esri default configurable apps to this group when you click Save.”

![](https://wri-sites.s3.amazonaws.com/gfw-mapbuilder.org/wiki/Configurableapps.png)

