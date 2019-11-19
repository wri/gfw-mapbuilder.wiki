## Tree Cover Density (TCD)

This UI Element allows the user to select the TCD value. Use this if your analysis depends on TCD values.

## What it looks like

![tcd](https://wri-sites.s3.amazonaws.com/gfw-mapbuilder.org/wiki/tcd_modal.png)

Clicking on the yellow button opens the modal:

![tcd-modal](https://wri-sites.s3.amazonaws.com/gfw-mapbuilder.org/wiki/tcd_modal_open.png)

## How to use this UI Element
`inputType: 'tcd'`

## Required Properties

### `name` [String]
This is the TCD parameter name. The parameter which is passed to the VEGA API call will have this name. 

Typically, the name should be set to `tresh` since this is the name of the tcd parameter which the GFW API expects to receive. Thus, the parameter passed to the API would be set to tresh=30 if the user selected 30 as the tree cover threshold.

Below is an example analysis UI param analysis module configuration which uses the tree cover density selector. 

```JSON
			{
				"name": "thresh",
				"inputType": "tcd",
				"label": {
					"en": "Select tree cover density: ",
					"fr": "Sélectionner la densité de couverture arborée: ",
					"es": "Seleccione la densidad de la cobertura arbórea: ",
					"pt": "Selecione a densidade de cobertura arbórea: ",
					"id": "Pilih kerapatan tutupan pohon: ",
					"zh": "选择森林覆盖密度: ",
					"ka": "ხის ვარჯის სიხშირის შერჩევა: "
				}
			}
```
