## Introduction

The layer panel is used to configure the layers groups, layers, and labels objects for layers. A layer groups contains multiple layers, and there are different types of layer group and layer types which a user can select from depending on the needs of the application.

## Layer Group

A layer group refers to a group of layer which are sorted together based on a similar topic in theme. For instance, the default application configuration includes the land cover, land cover dynamics, and basemap group layers which contain data from the Global GFW application. Users have the ability to customize these layer groups or add additional layers groups containing their own data. The layer group options are listed below:


*Property* | *Explanation* | *Data type*|*Example*
-------:|------|----------|----------
Group-type|Specifies the type of layer group: <ul><li>checkbox</li><li>radio</li><li>nested</li></ul> |*string*|`"groupType": "checkbox",`