## Label Objects


The label objects specify the name of the layer or group layer. The label object is configured as a list of labels, and a value (the label) is specified for each property (the language). The property is specified using the two letter language ISO codes. Currently, the following languages are supported by the mapbuilder application.

1. English (en)
2. French (fr)
3. Spanish (es)
4. Portuguese (pt)
5. Indonesian (id)
6. Chinese (zh)
7. Georgian (ka)

### Sample code for label objects:

```json.
"label": {
	"en": "Land Cover Dynamics",
	"fr": "Evolution de la couverture des sols",
	"es": "Dinámica de la cobertura terrestre",
	"pt": "Dinâmica da Cobertura da Terra",
	"id": "Dinamika Tutupan Lahan",
	"zh":  "土地覆蓋動態"
	"ka": "მიწის საფარის დინამიკა"	
	}
```

### Sample code for label objects for group layers:

```json.

"GROUP_LCD": {
"order": 1,
"label": {
	"en": "Land Cover Dynamics",
	"fr": "Evolution de la couverture des sols",
	"es": "Dinámica de la cobertura terrestre",
	"pt": "Dinâmica da Cobertura da Terra",
	"id": "Dinamika Tutupan Lahan",
	"zh":  "土地覆蓋動態"
	"ka": "მიწის საფარის დინამიკა"	
	},
"Layers":[...]
}
```