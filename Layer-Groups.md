## Layer Group

A layer group refers to a group of layers which are sorted together based on a similar topic or theme. For instance, the default application configuration includes the land cover and land cover dynamics layer groups which contain data from the Global GFW application. Users have the ability to customize existing layer groups or add custom layers groups containing their own data. For instance, a user may wish to add a layer group with national data on Land Use or Biodiversity. Custom groups are object defined based on a unique key. The layer group configuration parameters are listed below:

*Property* | *Explanation* | *Data type*|*Example*
-------:|------|----------|----------
GroupType|Specifies the type of layer group: <ul><li>checkbox</li><li>radio</li><li>nested</li></ul>See detailed description below table |*string*|`"groupType": "checkbox",`
order|Specifies the order or the layer group in the layer tab|*Numeric*|`"order": 4,`
label|Contains a list of label objects|*[Label Objects](https://github.com/wri/gfw-mapbuilder/wiki/Label-Objects)*|```"label": {"en": "Protected Areas","fr": "Zones protégées","sp": "Áreas protegidas"},```
layers| Contains a list of layers contained inside the layer group|Layer list|
label|Contains a list of label objects|*[Label Objects](https://github.com/wri/gfw-mapbuilder/wiki/Label-Objects)*|```"label": {"en": "Protected Areas","fr": "Zones protégées","sp": "Áreas protegidas"},```

There are currently three types of layers to choose from. If you do not specify a type then the application will default to checkbox.

* **checkbox** - This is a standard group type with checkboxes to turn layers on and off. With this group type, more than one layer may be on at a time

* **radio** - This group contains raio buttons instead of checkboxes for the layer toggles. Only one layer may be on at a time within the same group. You may optionally choose to turn this group off when any other radio group is selected

* **nested** - This group allows for layers to be grouped further within a layer panel within an existing layer group.

### Sample code  

The code below provides an example of a layer group, with "GROUP_PA" as the unique layer object key. In this case, Group_PA is a unique layer object key to refer to a group which contains layers about protected areas. This layer group will appear third in the layer panel, and the type is radio. Label names are included in French, English, and Spanish.

```json.
"GROUP_PA": {
		"order": 3,
		"groupType": "radio",
		"label": {
			"en": "Protected Areas",
			"fr": "Zones protégées",
			"sp": "Áreas protegidas"
		},
		"Layers":[...]
``` 

The layer group contains layers. For information on layer configuration click here.