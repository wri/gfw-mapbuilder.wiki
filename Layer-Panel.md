## Introduction

The layer panel is used to configure the layers groups, layers, and labels objects for layers. A layer groups contains multiple layers, and there are different types of layer group and layer types which a user can select from depending on the needs of the application.

## Layer Group

A layer group refers to a group of layers which are sorted together based on a similar topic in theme. For instance, the default application configuration includes the land cover, land cover dynamics which contain data from the Global GFW application. Users have the ability to customize these layer groups or add additional layers groups containing their own data. The layer group configuration options are listed below:


*Property* | *Explanation* | *Data type*|*Example*
-------:|------|----------|----------
GroupType|Specifies the type of layer group: <ul><li>checkbox</li><li>radio</li><li>nested</li><li>See detailed description below</li></ul> |*string*|`"groupType": "checkbox",`
order|Specifies the order or the layer group in the layer tab|*Numeric*|`"order": 4`