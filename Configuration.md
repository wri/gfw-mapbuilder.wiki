## [Plain Attributes](https://github.com/wri/gfw-mapbuilder/wiki/plain-attributes)

Each application includes a set of attribute-value pairs which map builder users can customize by editing the values in the json file. Examples of features which can be edited include the title, subtitle, and logo for the application, the main language and alternative language for the application, the global GFW layers to include in the map, and the optional tabs to include in the application. Each plain attribute is either text, text url (url in quotes) or a Boolean (true/false).

## [Analysis Module](https://github.com/wri/gfw-mapbuilder/wiki/Analysis-Module-Configuration)

The Analysis module provides users with the opportunity to define additional custom analysis modules. These modules are dependent on the gfw widgets registered to the GFW API so users who would like to define a custom module must first create and register and widget.   

## [Layer Panel](https://github.com/wri/gfw-mapbuilder/wiki/Layer-Panel)

The layer panel provides additional options for customizing layers and grouping the layers included in your application.

## Base Configuration:

Below is an HTML file with the base configuration for mapbuilder which users can customize to meet their own needs. The configuration below reflects the latest version (v1.5) and will be updated to reflect the latest updates. The JSON configuration starts after the `config:` and users should reference the documentation on the Analysis Module, Layer Panel, and Plain Attributes to learn how to the edit the different components of the application.

```html
<!DOCTYPE html>
<html>
  <head>
    <script>
      (function(i, s, o, g, r, a, m) {
        i['GoogleAnalyticsObject'] = r;
        (i[r] =
          i[r] ||
          function() {
            (i[r].q = i[r].q || []).push(arguments);
          }),
          (i[r].l = 1 * new Date());
        (a = s.createElement(o)), (m = s.getElementsByTagName(o)[0]);
        a.async = 1;
        a.src = g;
        m.parentNode.insertBefore(a, m);
      })(
        window,
        document,
        'script',
        'https://www.google-analytics.com/analytics.js',
        'ga'
      );
    </script>
    <!-- End Google Analytics -->
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no"
    />
    <meta name="mobile-web-app-capable" content="yes" />
    <title>GFW Mapbuilder Library</title>
    <script defer src="https://cdn.jsdelivr.net/npm/vega@5"></script>
  <link rel="shortcut icon" href="https://wri-sites.s3.amazonaws.com/gfw-mapbuilder.org/library.gfw-mapbuilder.org/1.5.0/favicon.ico"></head>
  <body>
    <div id="root"></div>
  <script type="text/javascript" src="https://wri-sites.s3.amazonaws.com/gfw-mapbuilder.org/library.gfw-mapbuilder.org/1.5.0/library-bundle.js"></script><script type="text/javascript" src="https://wri-sites.s3.amazonaws.com/gfw-mapbuilder.org/library.gfw-mapbuilder.org/1.5.0/loader/1.5.0.js"></script></body>
  <script defer>
    const config = {"webmap": "de85e3fcc07948238aa6c1afd2a4ceb0",
	"title": "GFW Mapbuilder",
	"subtitle": "Make maps that matter",
	"webmapMenuName": "Land Use",
	"logoUrl": "https://my.gfw-mapbuilder.org/img/gfw-logo.png",
	"logoLinkUrl": "https://www.gfw-mapbuilder.org/",
	"printServiceUrl": "https://gis.forest-atlas.org/server/rest/services/print/ExportWebMap/GPServer/Export%20Web%20Map",
	"narrative": "",
	"useWebmapBasemap": true,
	"customColorTheme": "",
	"includeSubscribeButton": true,
	"language": "en",
	"useAlternativeLanguage": false,
	"alternativeWebmap": "",
	"alternativeLanguage": "",
	"alternativeLanguageTitle": "",
	"alternativeLanguageSubtitle": "",
	"alternativeMapThemes": "",
	"alternativeNarrative": "",
	"alternativeWebmapMenuName": "Land Use",
	"includeDocumentsTab": false,
	"includeMeasurementTab": false,
	"iso": "",
	"viirsFires": true,
	"modisFires": true,
	"intactForests": true,
	"primaryForests": true,
	"aboveGroundBiomass": true,
	"landCover": true,
	"mangroves": false,
	"sadAlerts": false,
	"gladAlerts": true,
	"terraIAlerts": true,
	"recentImagery": true,
	"sharinghost": "https://www.arcgis.com",
	"analyticsCode": "",
	"analysisModules": [{
			"analysisId": "TC_LOSS_GAIN",
			"chartType": "badge",
			"label": {
				"en": "Total tree cover loss/ gain",
				"fr": "Perte/gain total de la couverture arborée",
				"es": "Pérdida/ganancia de cobertura arbórea total",
				"pt": "Perda/ganho total de cobertura arbórea",
				"id": "Total kehilangan/perolehan tutupan pohon",
				"zh": "总森林覆盖减少/增加面积量",
				"ka": "ხის ვარჯის საერთო კარგვა / მატება",
				"hy": "Ընդհանուր ծառածածկույթի կորուստ / ավելացում",
				"az": "Ümumi ağac örtüyü itkisi / artımı",
				"nl": "Totaal afname / toenamevan boomdekking"
			},
			"title": {
				"en": "Total tree cover loss/ gain",
				"fr": "Perte/gain total de la couverture arborée",
				"es": "Pérdida/ganancia de cobertura arbórea total",
				"pt": "Perda/ganho total de cobertura arbórea",
				"id": "Total kehilangan/perolehan tutupan pohon ",
				"zh": "总森林覆盖减少/增加面积量",
				"ka": "ხის ვარჯის საერთო კარგვა / მატება",
				"hy": "Ընդհանուր ծառածածկույթի կորուստ / ավելացում",
				"az": "Ümumi ağac örtüyü itkisi / artımı",
				"nl": "Totaal afname / toenamevan boomdekking"
			},
			"description": {
				"en": "Select range and tree cover density for loss data then click the run analysis button to see results. Gain data is currently only available for 2000 – 2012 and the gain analysis will always reflect the full 12-year time-period.",
				"fr": "Sélectionner la plage et la densité de couverture arborée pour les données de perte, puis cliquer sur le bouton « lancer l’analyse » pour voir les résultats. Les données de gain ne sont actuellement disponibles que pour 2000 – 2012 et l’analyse de gain reflétera toujours la plage de 12 ans entière.",
				"es": "Para obtener los datos sobre pérdida, seleccione el rango y la densidad de la cobertura arbórea, después haga clic en el botón ejecutar análisis para ver los resultados. Los datos sobre ganancia actualmente solo están disponibles para los años 2000 a 2012 y el análisis de la ganancia siempre reflejará el periodo de 12 años completo.",
				"pt": "Selecione o período e a densidade de cobertura arbórea para dados de perda; em seguida, clique no botão para executar a análise e ver os resultados. Os dados de ganho estão disponíveis atualmente apenas para o período 2000 – 2012 e a análise de ganho sempre refletirá o período completo de 12 anos.",
				"id": "Pilih rentang dan kerapatan tutupan pohon untuk data yang hilang, kemudian klik tombol mulai analisis untuk melihat hasilnya. Data perolehan saat ini hanya tersedia untuk periode 2000 – 2012 dan analisis perolehan akan selalu mencerminkan periode waktu 12 tahun penuh.",
				"zh": "选择要考察减少量数据的范围和森林覆盖密度，然后点击“运行分析”按钮查看结果。目前仅有 2000 – 2012 年的增加量数据，增加分析始终反映这 12 年的完整情况。",
				"ka": "შეარჩიეთ საზღვრები და ხის ვარჯის სიხშირე კარგვის მონაცემებისთვის, შემდეგ დააჭირეთ ღილაკს ანალიზის  ჩატარება შედეგების სანახავად. მატების მონაცემები ამჟამად ხელმისაწვდომია 2000-2012 წლებისთვის და მატების ანალიზი ყოველთვის ასახავს სრულ 12-წლიან დროის პერიოდს.",
				"hy": "Կորստի տվյալները ստանալու և արդյունքները տեսնելու համար խնդրում ենք ընտրել միջակայք և ծառածածկույթի խտություն այնուհետև սեղմել ՛կատարել վերլուծությունը՛ կոճակը: Ավելացման տվյալները այժմ առկա են 2000-2012 թթ.-ի համար, հետևաբար ավելացման վերլուծությունը արտահայտում է 12 տարվա ամբողջական ժամանակահատվածը:",
				"az": "İtki ilə bağlı məlumatlar üçün diapazon və ağac örtüyü sıxlığını seçin və sonra nəticələri görmək üçün təhlilə başlamaq düyməsini klikləyin. Artıma dair məlumatlar hazırda yalnız 2000-2012-ci illər üçün mövcuddur və artımın təhlili həmişə tam 12-illik vaxt müddətini əks etdirəcəkdir.",
				"nl": "Selecteer het bereik en de dekkingsdichtheid van de boom voor de gegevens van afname  van boomdekking en klik vervolgens op de knop analyse uitvoeren om de resultaten te zien. Gegevens over boombedekking aantoenamezijn momenteel alleen beschikbaar voor 2000 - 2012 en de analyse van de toenamezal altijd de volledige periode van 12 jaar weergeven."
			},
			"useGfwWidget": true,
			"widgetId": "95c2c559-ca78-4b7a-b18b-7b2bca14ce83",
			"uiParams": [{
					"inputType": "rangeSlider",
					"startParamName": "period",
					"combineParams": true,
					"valueSeparator": ",",
					"bounds": [2001,
						2018
					],
					"valueType": "date",
					"label": {
						"en": "Select range for analysis:",
						"fr": "Sélectionner une plage pour l’analyse:",
						"es": "Seleccione un rango para el análisis:",
						"pt": "Selecione o período para análise:",
						"id": "Pilih rentang untuk analisis:",
						"zh": "选择分析范围:",
						"ka": "საზღვრების შერჩევა ანალიზისთვის:",
						"hy": "Ընտրել վերլուծության միջակայքը:",
						"az": "Təhlil üçün diapazonu seçin:",
						"nl": "Selecteer bereik voor analyse:"

					}
				},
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
						"ka": "ხის ვარჯის სიხშირის შერჩევა: ",
						"hy": "Ընտրել ծառածածկույթի խտությունը: ",
						"az": "Ağac örtüyü sıxlığını seçin: ",
						"nl": "Selecteer de dichtheid van de boombedekking: "
					}
				}
			]
		},
		{
			"analysisId": "TC_LOSS",
			"chartType": "bar",
			"label": {
				"en": "Annual Tree cover loss",
				"fr": "Pertes de la couverture arborée annuelles",
				"es": "Pérdida de cobertura arbórea anual",
				"pt": "Perda anual de cobertura arbórea",
				"id": "Kehilangan tutupan pohon tahunan",
				"zh": "年度森林覆盖减少量面积",
				"ka": "წლიური ხის ვარჯის კარგვა",
				"hy": "Ծառածածկույթի տարեկան կորուստ",
				"az": "İllik ağac örtüyü itkisi",
				"nl": "Jaarlijkse afname van boombedekking"
			},
			"title": {
				"en": "Annual Tree cover loss",
				"fr": "Pertes de la couverture arborée annuelles",
				"es": "Pérdida de cobertura arbórea anual",
				"pt": "Perda anual de cobertura arbórea",
				"id": "Kehilangan tutupan pohon tahunan",
				"zh": "年度森林覆盖减少量面积",
				"ka": "წლიური ხის ვარჯის კარგვა",
				"hy": "Ծառածածկույթի տարեկան կորուստ",
				"az": "İllik ağac örtüyü itkisi",
				"nl": "Jaarlijkse afname van boombedekking"
			},
			"description": {
				"en": "Select range and tree cover density then click the run analysis button to see results.",
				"fr": "Sélectionner la plage et la densité de couverture arborée, puis cliquer sur le bouton « Lancer l’analyse » pour voir les résultats.",
				"es": "Para ver los resultados, seleccione el rango y la densidad de la cobertura arbórea, después haga clic en el botón ejecutar análisis.",
				"pt": "Para ver os resultados, selecione o período e a densidade de cobertura arbórea; em seguida, clique no botão para executar a análise.",
				"id": "Pilih rentang dan kerapatan tutupan pohon kemudian klik tombol mulai analisis untuk melihat hasil.",
				"zh": "选择范围和森林覆盖密度，然后点击“运行分析”按钮查看结果。",
				"ka": "შეარჩიეთ საზღვრები და ხის ვარჯის სიხშირე, შემდეგ დააჭირეთ ღილაკს ანალიზის ჩატარება შედეგებს სანახავად.",
				"hy": "Կորստի տվյալները ստանալու և արդյունքները տեսնելու համար խնդրում ենք ընտրել միջակայք և ծառածածկույթի խտություն այնուհետև սեղմել ՛կատարել վերլուծությունը՛ կոճակը:",
				"az": "Diapazon və ağac örtüyü sıxlığını seçin, sonra isə nəticələri görmək üçün təhlilə başlamaq düyməsini klikləyin.",
				"nl": "Selecteer het bereik en de dichtheid van de boombedekking en klik op de knop Analyse uitvoeren om de resultaten te zien."
			},
			"useGfwWidget": true,
			"widgetId": "e53e541c-92cd-4b00-9aa7-2c7bb36d4697",
			"uiParams": [{
					"inputType": "rangeSlider",
					"startParamName": "period",
					"combineParams": true,
					"valueSeparator": ",",
					"bounds": [2001,
						2018
					],
					"valueType": "date",
					"label": {
						"en": "Select range for analysis",
						"fr": "Sélectionner une plage pour l’analyse:",
						"es": "Seleccione un rango para el análisis:",
						"pt": "Selecione o período para análise:",
						"id": "Pilih rentang untuk analisis:",
						"zh": "选择分析范围:",
						"ka": "საზღვრების შერჩევა ანალიზისთვის:",
						"hy": "Ընտրել վերլուծության միջակայքը:",
						"az": "Təhlil üçün diapazonu seçin:",
						"nl": "Selecteer bereik voor analyse:"
					}
				},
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
						"ka": "ხის ვარჯის სიხშირის შერჩევა: ",
						"hy": "Ընտրել ծառածածկույթի խտությունը: ",
						"az": "Ağac örtüyü sıxlığını seçin: ",
						"nl": "Selecteer de dichtheid van de boombedekking: "
					}
				}
			]
		},
		{
			"analysisId": "IFL",
			"chartType": "bar",
			"label": {
				"en": "Annual tree cover loss in IFL",
				"fr": "Perte annuelle de la couverture arborée en PFI",
				"es": "Pérdida de cobertura arbórea anual en IFL",
				"pt": "Perda anual de cobertura arbórea em IFL",
				"id": "Kehilangan tutupan pohon tahunan di IFL",
				"zh": "年度原生森林（IFL）覆盖减面积",
				"ka": "ყოველწლიური ხის ვარჯის კარგვა ხტლ-ში",
				"hy": "Ծառածածկույթի տարեկան կորուստ ԿԱԼ-ում",
				"az": "TMS-də illik ağac örtüyü itkisi",
				"nl": "Jaarlijkse afname van boomdekking in IFL"
			},
			"title": {
				"en": "Annual Tree Cover Loss in Intact Forest Landscapes (IFL)",
				"fr": "Perte annuelle de la couverture arborée en Paysage Forestier Intact (PFI)",
				"es": "Pérdida de cobertura arbórea anual en Paisajes Forestales Intactos (Intact Forest Landscapes, IFL)",
				"pt": "Perda anual de cobertura arbórea em paisagens florestais intactas (IFL)",
				"id": "Kehilangan Tutupan Pohon Tahunan di Lanskap Hutan Utuh (IFL)",
				"zh": "年度原生森林（IFL）树木覆盖减面积",
				"ka": "ყოველწლიური ხის ვარჯის კარგვა ხელუხლებელი ტყის ლანდშაფტებში (ხტლ)",
				"hy": "Ծառածածկույթի տարեկան կորուստ Կուսական անտառների լանդշաֆտներում (ԿԱԼ)",
				"az": "Toxunulmamış Meşə Sahələrində (TMS) İllik Ağac Örtüyü İtkisi",
				"nl": "Jaarlijks afname van boomdekking in intacte boslandschappen (IFL)"
			},
			"description": {
				"en": "Results will not be available if the area you selected does not include IFL. Select range and tree cover density then click the run analysis button to see results.",
				"fr": "Les résultats ne seront pas disponibles si la zone que vous avez sélectionnée n’inclut pas de PFI. Sélectionner la plage et la densité de couverture arborée, puis cliquer sur le bouton « Lancer l’analyse » pour voir les résultats.",
				"es": "Los resultados no estarán disponibles si el área que seleccionó no incluye IFL. Para ver los resultados, seleccione el rango y la densidad de la cobertura arbórea, después haga clic en el botón ejecutar análisis.",
				"pt": "Os resultados não estarão disponíveis se a área selecionada não for considerada IFL. Para ver os resultados, selecione o período e a densidade de cobertura arbórea; em seguida, clique no botão para executar a análise.",
				"id": "Hasil tidak akan tersedia jika kawasan yang Anda pilih tidak mencakup Lanskap Hutan Utuh (IFL). Pilih rentang dan kerapatan tutupan pohon kemudian klik tombol mulai analisis untuk melihat hasil.",
				"zh": "如果您选择的区域不包括原生森林，将不会提供结果。选择范围和森林覆盖密度，然后点击“运行分析”按钮查看结果。",
				"ka": "შედეგები არ იქნება ხელმისაწვდომი, თუკი თქვენ მიერ შერჩეული ფართობი არ შეიცავს ხტლ-ს. შეარჩიეთ საზღვრები და ხის ვარჯის სიხშირე, შემდეგ დააჭირეთ ღილაკს ანალიზის ჩატარება შედეგების სანახავად.",
				"hy": "Արդյունքները հասանելի չեն լինի, եթե Ձեր կողմից ընտրված տարծքումառկա չեն ԿԱԼ-ր: Արդյունքները տեսնելու համար խնդրում ենք ընտրել միջակայք և ծառածածկույթի խտություն այնուհետև սեղմել ՛կատարել վերլուծությունը՛ կոճակը:",
				"az": "Seçdiyiniz sahə TMS-yə daxil deyilsə, nəticələri əldə etmək mümkün olmayacaq. Diapazon və ağac örtüyü sıxlığını seçin və sonra nəticələr görmək üçün təhlilə başlamaq  düyməsini klikləyin.",
				"nl": "De resultaten zijn niet beschikbaar als het geselecteerde gebied geen IFL bevat. Selecteer het bereik en de dichtheid van de boombedekking en klik op de knop Analyse uitvoeren om de resultaten te zien."
			},
			"useGfwWidget": true,
			"widgetId": "2083a1bc-440d-43fe-8b50-ff9918a37c57",
			"params": [{
				"name": "layer",
				"value": "ifl2000"
			}],
			"uiParams": [{
					"inputType": "rangeSlider",
					"startParamName": "period",
					"combineParams": true,
					"valueSeparator": ",",
					"bounds": [2001,
						2018
					],
					"valueType": "date",
					"label": {
						"en": "Select range for analysis",
						"fr": "Sélectionner une plage pour l’analyse:",
						"es": "Seleccione un rango para el análisis:",
						"pt": "Selecione o período para análise:",
						"id": "Pilih rentang untuk analisis:",
						"zh": "选择分析范围:",
						"ka": "საზღვრების შერჩევა ანალიზისთვის:",
						"hy": "Ընտրել վերլուծության միջակայքը:",
						"az": "Təhlil üçün diapazonu seçin:",
						"nl": "Selecteer bereik voor analyse:"
					}
				},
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
						"ka": "ხის ვარჯის სიხშირის შერჩევა: ",
						"hy": "Ընտրել ծառածածկույթի խտությունը: ",
						"az": "Ağac örtüyü sıxlığını seçin: ",
						"nl": "Selecteer de dichtheid van de boombedekking: "
					}
				}
			]
		},
		{
			"analysisId": "Loss_LandCover",
			"chartType": "bar",
			"label": {
				"en": "Annual tree cover loss by land cover class",
				"fr": "Perte annuelle de la couverture arborée par catégorie de couverture terrestre",
				"es": "Pérdida de cobertura arbórea anual por clase de cobertura de tierra",
				"pt": "Perda anual de cobertura arbórea por classe de cobertura de terra",
				"id": "Kehilangan tutupan pohon tahunan berdasarkan  kelas tutupan lahan",
				"zh": "年度森林覆盖减少量（按土地覆盖分类）",
				"ka": "ყოველწლიური ხის ვარჯის კარგვა მიწის საფარის კლასის მიხედვით",
				"hy": "Ծառածածկույթի տարեկան կորուստ ըստ հողածածկ ի դասերի",
				"az": "Torpaq örtüyü sinfinə görə illik ağac örtüyü itkisi",
				"nl": "Jaarlijks afname van boombedekking per landbedekkingsklasse"
			},
			"title": {
				"en": "Annual tree cover loss by land cover class",
				"fr": "Perte annuelle de la couverture arborée par catégorie de couverture terrestre",
				"es": "Pérdida de cobertura arbórea anual por clase de cobertura de tierra",
				"pt": "Perda anual de cobertura arbórea por classe de cobertura de terra",
				"id": "Kehilangan tutupan pohon tahunan berdasarkan  kelas tutupan lahan",
				"zh": "年度森林覆盖减少量（按土地覆盖分类）",
				"ka": "ყოველწლიური ხის ვარჯის კარგვა მიწის საფარის კლასის მიხედვით",
				"hy": "Ծառածածկույթի տարեկան կորուստ ըստ հողածածկ ի դասերի",
				"az": "Torpaq örtüyü sinfinə görə illik ağac örtüyü itkisi",
				"nl": "Jaarlijks afname van boombedekking per landbedekkingsklasse"
			},
			"description": {
				"en": "Land cover data from 2000 and provided by the European Space Agency (ESA) and UCLouvain. Select range and tree cover density then click the run analysis button to see results.",
				"fr": "Données de couverture du sol datant de 2000 et fournies par l’Agence Spatiale Européenne (European Space Agency, ESA) et UCLouvain. Sélectionner la plage et la densité de couverture arborée, puis cliquer sur le bouton « Lancer l’analyse » pour voir les résultats.",
				"es": "Los datos de la cobertura de tierra son de 2000 y fueron proporcionados por la Agencia Espacial Europea (European Space Agency, ESA) y UCLouvain. Para ver los resultados, seleccione el rango y la densidad de la cobertura arbórea, después haga clic en el botón ejecutar análisis.",
				"pt": "Dados de cobertura de terra relativos ao período posterior a 2000 e fornecidos pela Agência Espacial Europeia (ESA) e pela Universidade Católica da Lovaina (UCLouvain). Para ver os resultados, selecione o período e a densidade de cobertura arbórea; em seguida, clique no botão para executar a análise.",
				"id": "Data tutupan lahan dari tahun 2000 dan disediakan oleh Badan Antariksa Eropa –(ESA) dan UCLouvain. Pilih rentang dan kerapatan tutupan pohon kemudian klik tombol mulai analisis untuk melihat hasil.",
				"zh": "自 2000 年以来的土地覆盖数据，由欧洲空间局 (ESA) 和 UCLouvain 提供。选择范围和森林覆盖密度，然后点击“运行分析”按钮查看结果。",
				"ka": "მიწის საფარის მონაცემები 2000 წლიდან მოწოდებულია ევროპული კოსმოსური სააგენტოს (ESA) და ლუვენის კათოლიკური უნივერსიტეტის (UCLouvain) მიერ. შეარჩიეთ საზღვრები და ხის ვარჯის სიხშირე, შემდეგ დააჭირეთ ღილაკს ანალიზის ჩატარება შედეგების სანახავად.",
				"hy": "Հողատարածքների վերաբերյալ տեղեկատվությունն առկա է 2000 թվականից սկսած և տրամադրվել է Տիեզերքի Եվրոպական Գործակալության (ESA) ու Լովեյնի համալսարանի (UCLouvain-ի) կողմից: Արդյունքները տեսնելու համար խնդրում ենք ընտրել միջակայք և ծառածածկույթի խտություն այնուհետև սեղմել ՛կատարել վերլուծությունը՛ կոճակը:",
				"az": "2000-ci ildən etibarən torpaq örtüyü məlumatları Avropa Kosmik Agentliyi (ESA) və UCLouvain tərəfindən təqdim edilmişdir. Diapazon və ağac örtüyü sıxlığını seçin və sonra nəticələri görmək üçün təhlilə başlamaq düyməsini klikləyin.",
				"nl": "Landbedekkingsgegevens uit 2000 en verstrekt door de European Space Agency (ESA) en UCLouvain. Selecteer het bereik en de dichtheid van de boombedekking en klik vervolgens op de knop Analyse uitvoeren om de resultaten te zien."
			},
			"useGfwWidget": true,
			"widgetId": "31f78466-fc0b-42f9-a7ae-bea8559740d8",
			"params": [{
				"name": "layer",
				"value": "gfw-landcover-2000"
			}],
			"uiParams": [{
					"inputType": "rangeSlider",
					"startParamName": "period",
					"combineParams": true,
					"valueSeparator": ",",
					"bounds": [2001,
						2018
					],
					"valueType": "date",
					"label": {
						"en": "Select range for analysis",
						"fr": "Sélectionner une plage pour l’analyse:",
						"es": "Seleccione un rango para el análisis:",
						"pt": "Selecione o período para análise:",
						"id": "Pilih rentang untuk analisis:",
						"zh": "选择分析范围:",
						"ka": "საზღვრების შერჩევა ანალიზისთვის:",
						"hy": "Ընտրել վերլուծության միջակայքը:",
						"az": "Təhlil üçün diapazonu seçin:",
						"nl": "Selecteer bereik voor analyse:"
					}
				},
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
						"ka": "ხის ვარჯის სიხშირის შერჩევა: ",
						"hy": "Ընտրել ծառածածկույթի խտությունը: ",
						"az": "Ağac örtüyü sıxlığını seçin: ",
						"nl": "Selecteer de dichtheid van de boombedekking: "
					}
				}
			]
		},
		{
			"analysisId": "BIO_LOSS",
			"chartType": "bar",
			"label": {
				"en": "CO2 emissions from biomass loss",
				"fr": "Émissions de Co2 de la perte de biomasse",
				"es": "Emisiones de CO2 provenientes de la pérdida de biomasa",
				"pt": "Emissões de CO₂ por perda de biomassa",
				"id": "Emisi CO2 dari kehilangan biomassa",
				"zh": "生物量损失导致的二氧化碳排放量",
				"ka": "CO2 ემისია ბიომასის კარგვის გამო",
				"hy": "Ծառածածկույթի տարեկան կորուստ ըստ հողածածկ ի դասերի",
				"az": "Biokütlə itkisindən CO2 emissiyaları",
				"nl": "CO2-uitstoot door verlies van biomassa"
			},
			"title": {
				"en": "Carbon Dioxide Emissions from Above Ground Live Woody Biomass Loss",
				"fr": "Émissions de dioxyde de carbone de la perte de biomasse ligneuse vivante aérienne",
				"es": "Emisiones de dióxido de carbono provenientes de la pérdida de biomasa leñosa viva en superficie",
				"pt": "Emissões de dióxido de carbono por perda de biomassa de vegetação lenhosa viva acima do solo",
				"id": "Emisi Karbon Dioksida dari kehilangan biomassa vegetasi berkayu di atas permukaan tanah",
				"zh": "地上活木生物量损失导致的二氧化碳排放",
				"ka": "ნახშირორჟანგის ემისია მიწისზედა ცოცხალი ბიომასის კარგვის გამო",
				"hy": "Վերգետնյա կենդանի փայտային կենսազանգվածի կորստից առաջացող ածխածնի երկօքսիդի արտանետումներ ",
				"az": "Torpaqüstü Canlı Ağac Bitkilərinin Biokütlə itkisindən Karbon Qazı Emissiyaları",
				"nl": "Kooldioxide Emissie afkomstig van Bovengronds Levend Hout Biomassadichtheid"
			},
			"description": {
				"en": "Emissions do not include carbon emissions from other sources besides woody biomass (tree cover) loss. Select range and tree cover density then click the run analysis button to see results.",
				"fr": "Les émissions n’incluent pas les émissions de carbone d’autres sources que la perte de biomasse (couverture arborée). Sélectionner la plage et la densité de couverture arborée, puis cliquer sur le bouton « Lancer l’analyse » pour voir les résultats.",
				"es": "Las emisiones no incluyen las emisiones de carbono de otras fuentes además de la pérdida de biomasa leñosa (cobertura arbórea). Para ver los resultados, seleccione el rango y la densidad de la cobertura arbórea, después haga clic en el botón ejecutar análisis.",
				"pt": "As estimativas não incluem emissões de carbono geradas por fontes diferentes de perda (de cobertura arbórea) de biomassa de material lenhoso. Para ver os resultados, selecione o período e a densidade de cobertura arbórea; em seguida, clique no botão para executar a análise.",
				"id": "Emisi tidak termasuk emisi karbon dari sumber lain selain kehilangan biomasa kayu (tutupan pohon). Pilih rentang dan kerapatan tutupan pohon kemudian klik tombol mulai analisis untuk melihat hasil.",
				"zh": "排放量不包括除树木生物量（森林覆盖）损失之外的其他来源导致的碳排放量。选择范围和森林覆盖密度，然后点击“运行分析”按钮查看结果。总碳排放量 (吨 二氧化碳)",
				"ka": "ემისიები არ შეიცავენ ნახშირის ემისიებს სხვა წყაროებიდან, გარდა ცოცხალი ბიომასის (ხის ვარჯი) კარგვის. შეარჩიეთ საზღვრები და ხის ვარჯის სიხშირე, შემდეგ დააჭირეთ ღილაკს ანალიზის ჩატარება შედეგების სანახავად.",
				"hy": "Արտանետումներում ներառված  չեն փայտանյութի կենսազանգվածի (ծառածածկույթի) կորստից բացի այլ աղբյուրներից ածխածնի արտանետումները: Արդյունքները տեսնելու համար խնդրում ենք ընտրել միջակայք և ծառածածկույթի խտություն այնուհետև սեղմել ՛կատարել վերլուծությունը՛ կոճակը:",
				"az": "Emissiyalara ağac biokütləsi (ağac örtüyü) itkisindən başqa digər mənbələrdən karbon emissiyaları daxil deyildir. Diapazon və ağac örtüyü sıxlığını seçin və sonra nəticələri görmək üçün təhlilə başlamaq  düyməsini klikləyin.",
				"nl": "Emissies zijn exclusief koolstofemissies uit andere bronnen dan het verlies van houtachtige biomassa (boombedekking). Selecteer het bereik en de dichtheid van de boombedekking en klik op de knop Analyse uitvoeren om de resultaten te zien."
			},
			"useGfwWidget": true,
			"widgetId": "ac38fdbd-fdb1-4d8e-9109-674013fb51a2",
			"uiParams": [{
					"inputType": "rangeSlider",
					"startParamName": "period",
					"combineParams": true,
					"valueSeparator": ",",
					"bounds": [2001,
						2018
					],
					"valueType": "date",
					"label": {
						"en": "Select range for analysis",
						"fr": "Sélectionner une plage pour l’analyse:",
						"es": "Seleccione un rango para el análisis:",
						"pt": "Selecione o período para análise:",
						"id": "Pilih rentang untuk analisis:",
						"zh": "选择分析范围:",
						"ka": "საზღვრების შერჩევა ანალიზისთვის:",
						"hy": "Ընտրել վերլուծության միջակայքը:",
						"az": "Təhlil üçün diapazonu seçin:",
						"nl": "Selecteer bereik voor analyse:"
					}
				},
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
						"ka": "ხის ვარჯის სიხშირის შერჩევა: ",
						"hy": "Ընտրել ծառածածկույթի խտությունը: ",
						"az": "Ağac örtüyü sıxlığını seçin: ",
						"nl": "Selecteer de dichtheid van de boombedekking: "
					}
				}
			]
		},
		{
			"analysisId": "GLAD_ALERTS",
			"chartType": "line",
			"label": {
				"en": "GLAD alerts per month",
				"fr": "Alertes GLAD par mois",
				"es": "Alertas GLAD por mes",
				"pt": "Alertas GLAD por mês",
				"id": "Peringatan GLAD per bulan",
				"zh": "每月 GLAD 预警",
				"ka": "GLAD შეტყობინებები",
				"hy": "GLAD ծանուցումներ ամսական կտրվածքով",
				"az": "Aylıq GLAD xəbərdarlıqları",
				"nl": "GLAD meldingen per maand"
			},
			"title": {
				"en": "GLAD alerts per month",
				"fr": "Alertes GLAD par mois",
				"es": "Alertas GLAD por mes",
				"pt": "Alertas GLAD por mês",
				"id": "Peringatan GLAD per bulan",
				"zh": "每月 GLAD 预警",
				"ka": "GLAD შეტყობინებები",
				"hy": "GLAD ծանուցումներ ամսական կտրվածքով",
				"az": "Aylıq GLAD xəbərdarlıqları",
				"nl": "GLAD meldingen per maand"
			},
			"description": {
				"en": "Count the number of GLAD tree cover loss alerts per month.",
				"fr": "Compte le nombre d’alertes GLAD de perte de la couverture arborée par mois.",
				"es": "Cuente el número de alertas GLAD sobre pérdida de cobertura arbórea por mes.",
				"pt": "Quantificação de alertas GLAD de perda de cobertura arbórea por mês.",
				"id": "Hitung jumlah peringatan kehilangan tutupan pohon GLAD per bulan.",
				"zh": "Count the number of GLAD tree cover loss alerts per month.",
				"ka": "Count the number of GLAD tree cover loss alerts per month.",
				"hy": "Հաշվարկել ծառածածկույթի կորստի մասին GLAD ծանուցումների քանակը վերջին երկու տարիների ընթացքում և համեմատել պատմական միջին  ցուցանիշների հետ",
				"az": "Son iki ildə hər ay GLAD ağac örtüyü itkisi xəbərdarlıqlarının sayını hesablayın və orta statistik  göstəricilərlə müqayisə edin",
				"nl": "Tel het aantal GLAD- meldingen over afname van boomdekking per maand over de afgelopen twee jaar en vergelijk deze met het historische gemiddelde"
			},
			"useGfwWidget": true,
			"widgetId": "0734ba0a-3a6c-4388-aa4a-5871791b1d1f",
			"uiParams": "none"
		},
		{
			"analysisId": "GLAD_ALERTS_Badge",
			"chartType": "badge",
			"label": {
				"en": "Total GLAD Alerts",
				"fr": "Total des alertes GLAD",
				"es": "Alertas GLAD totales",
				"pt": "Total de alertas GLAD",
				"id": "Total Peringatan GLAD",
				"zh": "GLAD 预警总数",
				"ka": "GLAD შეტყობინებები",
				"hy": "GLAD Ծանուցումների ընդհանուր քանակ",
				"az": "Ümumi GLAD Xəbərdarlıqları",
				"nl": "Totale GLAD meldingen"
			},
			"title": {
				"en": "Total GLAD Alerts",
				"fr": "Total des alertes GLAD",
				"es": "Alertas GLAD totales",
				"pt": "Total de alertas GLAD",
				"id": "Total Peringatan GLAD",
				"zh": "GLAD 预警总数",
				"ka": "Total GLAD Alerts",
				"hy": "GLAD Ծանուցումների ընդհանուր քանակ",
				"az": "Ümumi GLAD Xəbərdarlıqları",
				"nl": "Totale GLAD meldingen"
			},
			"description": {
				"en": "Count the number of GLAD alerts which occurred within the selected time range.",
				"fr": "Compte le nombre d’alertes GLAD durant la période sélectionnée.",
				"es": "Cuente el número de alertas GLAD que ocurrieron en el rango de tiempo seleccionado.",
				"pt": "Quantifica o número de alertas GLAD ocorridos em um período selecionado.",
				"id": "Hitung jumlah peringatan GLAD yang terjadi dalam rentang waktu yang dipilih.",
				"zh": "统计在所选时间范围内出现的 GLAD 预警次数。",
				"ka": "Count the number of GLAD tree cover loss alerts per month.",
				"hy": "Հաշվել ընտրված ժամանակահատվածում տեղի ունեցած GLAD ծանուցումների քանակը:",
				"az": "Seçilmiş vaxt müddətində baş verən GLAD xəbərdarlıqlarının sayını hesablayın.",
				"nl": "Tel het aantal GLAD meldingen dat binnen het geselecteerde tijdsbereik is opgetreden."
			},
			"useGfwWidget": true,
			"widgetId": "16ff6282-8ceb-4055-938a-43726a62b205",
			"uiParams": [{
				"inputType": "datepicker",
				"startParamName": "period",
				"combineParams": true,
				"valueSeparator": ",",
				"multi": true,
				"defaultStartDate": "2018-01-01",
				"minDate": "2015-01-01",
				"label": {
					"en": "Select range for analysis",
					"fr": "Sélectionner une plage pour l’analyse",
					"es": "Seleccione un rango para el análisis",
					"pt": "Selecione o período para análise",
					"id": "Pilih rentang untuk analisis",
					"zh": "选择分析范围",
					"ka": "საზღვრების შერჩევა ანალიზისთვის",
					"hy": "Ընտրել վերլուծության միջակայքը:",
					"az": "Təhlil üçün diapazonu seçin:",
					"nl": "Selecteer bereik voor analyse:"
				}
			}]
		},
		{
			"analysisId": "VIIRS_FIRES",
			"chartType": "badge",
			"label": {
				"en": "VIIRS Active Fires",
				"fr": "Feux actifs VIIRS",
				"es": "Incendios activos VIIRS",
				"pt": "Incêndios ativos VIIRS",
				"id": "Kebakaran Aktif VIIRS",
				"zh": "VIIRS 活跃火点",
				"ka": "VIIRS აქტიური ხანძრები",
				"hy": "VIIRS ակտիվ հրդեհներ",
				"az": "VIIRS Aktiv Yanğınlar",
				"nl": "VIIRS Actieve branden"
			},
			"title": {
				"en": "VIIRS Active Fires",
				"fr": "Feux actifs VIIRS",
				"es": "Incendios activos VIIRS",
				"pt": "Incêndios ativos VIIRS",
				"id": "Kebakaran Aktif VIIRS",
				"zh": "VIIRS 活跃火点",
				"ka": "VIIRS აქტიური ხანძრები",
				"hy": "VIIRS ակտիվ հրդեհներ",
				"az": "VIIRS Aktiv Yanğınlar",
				"nl": "VIIRS Actieve branden"
			},
			"description": {
				"en": "This analysis counts the number of VIIRS fire alert detections during the past 7 days",
				"fr": "Cette analyse compte le nombre d’alertes de détection d’incendies VIIRS durant les 7 derniers jours",
				"es": "Este análisis cuenta el número de detecciones de alertas de incendios VIIRS durante los últimos siete días",
				"pt": "Esta análise apresenta a quantidade de detecções de alertas de incêndio VIIRS nos últimos 7 dias",
				"id": "Analisis ini menghitung jumlah deteksi peringatan kebakaran VIIRS selama 7 hari terakhir",
				"zh": "此分析可统计过去 7 天 VIIRS 火警监测的次数。",
				"ka": "ეს ანალიზი თვლის VIIRS ხანძრის შეტყობინებების გამოვლენის რაოდენობას ბოლო 7 დღის განმავლობაში.",
				"hy": "Այս վերլուծությունը հաշվարկում է վերջին 7 օրվա ընթացքում VIIRS հրդեհների հայտնաբերման քանակը ",
				"az": "Bu təhlil son 7 gün ərzində VIIRS yanğın xəbərdarlıqlarının sayını hesablayır",
				"nl": "Deze analyse telt het aantal VIIRS-brandalarmdetecties gedurende de afgelopen 7 dagen"
			},
			"useGfwWidget": true,
			"widgetId": "5d696f96-e6c7-4323-8bda-4c99cd6b0cb4",
			"uiParams": "none"
		},
		{
			"analysisId": "LCC",
			"chartType": "pie",
			"label": {
				"en": "Land Cover Composition",
				"fr": "Composition de la couverture terrestre",
				"es": "Cobertura terrestre",
				"pt": "Cobertura do Solo",
				"id": "Komposisi tutupan lahan",
				"zh": "土地覆盖构成",
				"ka": "მიწის საფარის შემადგენლობა",
				"hy": "Հողածածկի կազմ",
				"az": "Torpaq örtüyünün tərkibi",
				"nl": "Samenstelling van landbedekking"
			},
			"title": {
				"en": "Land Cover Composition",
				"fr": "Composition de la couverture terrestre",
				"es": "Composición de la cobertura de tierra",
				"pt": "Composição da cobertura de terra",
				"id": "Komposisi tutupan lahan",
				"zh": "土地覆盖构成",
				"ka": "მიწის საფარის შემადგენლობა",
				"hy": "Հողածածկի կազմ",
				"az": "Torpaq örtüyünün tərkibi",
				"nl": "Samenstelling van landbedekking"
			},
			"description": {
				"en": "Land cover data is from 2015 and provided by the European Space Agency (ESA) and UCLouvain.",
				"fr": "Les données de la couverture terrestre datent de 2015 et sont fournies par l’Agence Spatiale Européenne (European Space Agency, ESA) et UCLouvain.",
				"es": "Los datos de la cobertura de tierra son de 2015 y fueron proporcionados por la Agencia Espacial Europea (European Space Agency, ESA) y UCLouvain. ",
				"pt": "Dados de cobertura de terra relativos ao período posterior a 2015 e fornecidos pela Agência Espacial Europeia (ESA) e pela UCLouvain.",
				"id": "Data tutupan lahan dari tahun 2015 yang disediakan oleh Badan Antariksa Eropa () dan UCLouvain.",
				"zh": "自 2015 年以来的土地覆盖数据，由欧洲空间局 (ESA) 和 UCLouvain 提供。 ",
				"ka": "მიწის საფარის მონაცემები 2015 წლის შემდეგაა და მოწოდებულია ევროპული კოსმოსური სააგენტოს (ESA)  და ლუვენის კათოლიკური უნივერსიტეტის (UCLouvain) მიერ.",
				"hy": "Հողածածկի վերաբերյալ տվյալները առկա են 2015 թվականի համար և տրամադրվել են Եվրոպական տիեզերական գործակալության  և  Լուվեյնի համալսարանի կողմից:",
				"az": "Torpaq örtüyü məlumatları 2015-ci ilə aiddir və Avropa Kosmik Agentliyi (ESA) və UCLouvain tərəfindən təmin edilir.",
				"nl": "De gegevens over de landbedekking zijn van 2015 en worden geleverd door de European Space Agency (ESA) en UCLouvain."
			},
			"useGfwWidget": true,
			"widgetId": "1b84364d-0efd-4d60-81ef-870f7d13ee7b",
			"uiParams": "none",
			"params": [{
				"name": "layer",
				"value": "gfw-landcover-2015"
			}]
		}
	],
	"layerPanel": {
		"GROUP_WEBMAP": {
			"order": 2,
			"label": {

			},
			"layers": []
		},
		"GROUP_LCD": {
			"grouptype": "default",
			"order": 1,
			"label": {
				"en": "Land Cover Dynamics",
				"fr": "Evolution de la couverture des sols",
				"es": "Dinámica de la Cobertura del Suelo",
				"pt": "Dinâmica de cobertura da terra",
				"id": "Land Cover Dynamics",
				"zh": "土地覆盖动态数据",
				"ka": "მიწის საფარის დინამიკა",
				"hy": "Հողի ծածկույթի դինամիկա",
				"az": "Torpaq örtüyünün dinamikası",
				"nl": "Dynamiek van de landbedekking "
			},
			"layers": [{
					"order": 1,
					"id": "TREE_COVER_LOSS",
					"type": "remoteDataLayer",
					"uuid": "2aed67b3-3643-40d3-9c1e-8af9afb5d9e2"
				},
				{
					"order": 2,
					"type": "remoteDataLayer",
					"id": "TREE_COVER_GAIN",
					"uuid": "cb016f17-f12d-463a-9dc2-aabcf5db566c"
				},
				{
					"order": 3,
					"type": "remoteDataLayer",
					"id": "IMAZON_SAD",
					"uuid": "3e9e86ae-e38d-4c59-8484-c8214ca5186a"
				},
				{
					"order": 4,
					"id": "GLAD_ALERTS",
					"type": "remoteDataLayer",
					"uuid": "356f862b-3e70-493a-997b-dc2a193410e9"
				},
				{
					"order": 5,
					"id": "TERRA_I_ALERTS",
					"type": "remoteDataLayer",
					"uuid": "1fc7b0c5-259a-4685-8665-b2f1ed3f808f"
				},
				{
					"order": 6,
					"id": "VIIRS_ACTIVE_FIRES",
					"type": "remoteDataLayer",
					"uuid": "6d316908-92c8-4f95-8598-f2a0c72786af"
				},
				{
					"order": 7,
					"id": "MODIS_ACTIVE_FIRES",
					"type": "remoteDataLayer",
					"uuid": "8ae39d34-a5e5-4742-b06e-6e913a8f1eb8"
				}
			]
		},
		"GROUP_LC": {
			"groupttype": "default",
			"order": 3,
			"label": {
				"en": "Land Cover",
				"fr": "Couverture des sols",
				"es": "Cobertura terrestre",
				"pt": "Cobertura do Solo",
				"id": "Land Cover",
				"zh": "土地覆盖",
				"ka": "მიწის საფარი",
				"hy": "Հողածածկ",
				"az": "Torpaq örtüyü",
				"nl": "Landbedekking"
			},
			"layers": [{
					"order": 1,
					"id": "GLOB_MANGROVE",
					"type": "remoteDataLayer",
					"uuid": "533cbe18-22a6-46ac-99ca-027c96f33ac3"
				},
				{
					"order": 2,
					"id": "IFL",
					"type": "remoteDataLayer",
					"uuid": "5f815a7d-457e-4eae-a8e5-8864a60696ad"
				},
				{
					"order": 3,
					"id": "PRIMARY_FORESTS",
					"type": "remoteDataLayer",
					"uuid": "edffb745-e523-462d-ad1e-3052006a3dbc"
				},
				{
					"order": 4,
					"id": "AG_BIOMASS",
					"type": "remoteDataLayer",
					"uuid": "04526d47-f3f5-4f76-a939-e5f7861fd085"
				},
				{
					"order": 5,
					"id": "LAND_COVER",
					"type": "remoteDataLayer",
					"uuid": "b8d3f175-0565-443f-839a-49eb890a4b3d"
				},
				{
					"order": 6,
					"id": "TREE_COVER",
					"type": "remoteDataLayer",
					"uuid": "2569adca-ef87-42c4-a153-57c5e8ba0ef7"
				}
			]
		},
		"GROUP_CLIMATE": {
		"groupType": "default",
		"order": 4,
		"label": {
			"en": "Climate",
			"fr": "Climat",
			"es": "Clima",
			"pt": "Clima",
			"id": "Iklim",
			"zh": "气候",
			"ka": "კლიმატი",
			"hy": "Կլիմա",
			"az": "İqlim",
			"nl": "Klimaat"
		},
		"layers": [
			{
			"id": "CARBON_SEQ",
			"order": 1,
			"type": "remoteDataLayer",
			"uuid": "e7208398-0acd-4f73-a824-c4fe1e356e0c"
			},
			{
			"id": "CARBON_EMISSIONS",
			"order": 2,
			"type": "remoteDataLayer",
			"uuid": "6d989ac9-ab57-4f95-8475-2e747a3adc10"
		}
    ]
  },
		"GROUP_IMAGERY": {
			"grouptype": "imagery",
			"order": 4,
			"label": {
				"en": "Recent Imagery",
				"fr": "Imagerie récente",
				"es": "Imágenes recientes",
				"pt": "Imagens recentes",
				"id": "Citra Satelit Terbaru",
				"zh": "Recent Imagery",
				"ka": "ბოლო გამოსახულება",
				"hy": "Վերջին նկարը",
				"az": "Son Təsvir",
				"nl": "Recente afbeeldingen"
			},
			"layers": [{
				"order": 1,
				"id": "RECENT_IMAGERY",
				"type": "imagery",
				"technicalName": "recent_satellite_imagery",
				"visible": false,
				"label": {
					"en": "Recent Imagery",
					"fr": "Imagerie récente",
					"es": "Imágenes recientes",
					"pt": "Imagens recentes",
					"id": "Citra Satelit Terbaru",
					"zh": "云层覆盖",
					"ka": "ბოლო გამოსახულება",
					"hy": "Վերջին նկարը",
					"az": "Son Təsvir",
					"nl": "Recente afbeeldingen"
				},
				"dynamicSublabel": {
					"en": "({DATE_TIME}, {CLOUD_COVERAGE}% Cloud coverage, {INSTRUMENT})",
					"fr": "({DATE_TIME}, {CLOUD_COVERAGE}% Couverture nuageuse, {INSTRUMENT})",
					"es": "({DATE_TIME}, {CLOUD_COVERAGE}% Cobertura de nubes, {INSTRUMENT})",
					"pt": "({DATE_TIME}, {CLOUD_COVERAGE}% Cobertura de nuvens, {INSTRUMENT})",
					"id": "({DATE_TIME}, {CLOUD_COVERAGE}% Tutupan Awan, {INSTRUMENT})",
					"zh": "({DATE_TIME}, {CLOUD_COVERAGE}% 近期图像, {INSTRUMENT})",
					"ka": "({DATE_TIME}, {CLOUD_COVERAGE}% ღრუბლიანობა, {INSTRUMENT})",
					"hy": "({DATE_TIME}, {CLOUD_COVERAGE}% Ամպային ծածկույթ, {INSTRUMENT})",
					"az": "({DATE_TIME}, {CLOUD_COVERAGE}% Bulud örtüyü, {INSTRUMENT})",
					"nl": "({DATE_TIME}, {CLOUD_COVERAGE}% Wolkendekking, {INSTRUMENT})"
				}
			}]
		},
		"GROUP_BASEMAP": {
			"groupType": "basemap",
			"order": 6,
			"label": {
				"en": "Basemap",
				"fr": "Basemap",
				"es": "Basemap",
				"pt": "Basemap",
				"id": "Basemap",
				"zh": "Basemap",
				"ka": "საბაზო რუკა",
				"hy": "Հիմնական քարտեզ",
				"az": "Əsas xəritə",
				"nl": "Basiskaart"
			},
			"layers": [{
					"id": "landsat",
					"thumbnailUrl": "https://my.gfw-mapbuilder.org/img/basemaps-sdd18a411a3-5bf18f445e58b8766f773184b7741c67.png",
					"templateUrl": "https://d2h71bpqsyf4vw.cloudfront.net/2016/${level}/${col}/${row}.png",
					"years": ["2000",
						"2001",
						"2002",
						"2003",
						"2004",
						"2005",
						"2006",
						"2007",
						"2008",
						"2009",
						"2010",
						"2011",
						"2012",
						"2013",
						"2014",
						"2015",
						"2016",
						"2017"
					],
					"title": {
						"en": "Landsat",
						"fr": "Landsat",
						"es": "Landsat",
						"pt": "Landsat",
						"id": "Landsat",
						"zh": "Landsat",
						"ka": "Landsat",
						"hy": "Landsat",
						"az": "Landsat",
						"nl": "Landsat"
					}
				},
				
				{
					"id": "wri_mono",
					"thumbnailUrl": "https://my.gfw-mapbuilder.org/img/wri_mono.png",
					"title": {
						"en": "WRI Mono",
						"fr": "WRI Mono",
						"es": "WRI Mono",
						"pt": "WRI Mono",
						"id": "WRI Mono",
						"zh": "WRI Mono",
						"ka": "WRI Mono",
						"hy": "WRI Mono",
						"az": "WRI Mono",
						"nl": "WRI Mono"

					}
				},
				{
					"id": "planet",
					"thumbnailUrl": "https://my.gfw-mapbuilder.org/img/wri_mono.png",
					"url": "https://tiles.globalforestwatch.org/planet/v1/planet_medres_normalized_analytic/{z}/{x}/{y}.png",
					"apiKey": "90f59f82-8d32-46e4-accb-f8d7f35b309a",
					"title": {
						"en": "Planet",
						"fr": "Planet",
						"es": "Planet",
						"pt": "Planet",
						"id": "Planet",
						"zh": "Planet",
						"ka": "Planet"
					}
				},
				
				{
					"id": "wri_contextual",
					"thumbnailUrl": "https://my.gfw-mapbuilder.org/img/wri_contextual.png",
					"title": {
						"en": "WRI Contextual",
						"fr": "WRI Contextual",
						"es": "WRI Contextual",
						"pt": "WRI Contextual",
						"id": "WRI Contextual",
						"zh": "WRI Contextual",
						"ka": "WRI Contextual",
						"hy": "WRI Contextual",
						"az": "WRI Contextual",
						"nl": "WRI Contextual"
					}
				}
			]
		},
		"extraLayers": [{
				"id": "MASK",
				"type": "dynamic",
				"order": 10000,
				"url": "https://gis.forest-atlas.org/server/rest/services/country_masks/country_mask_global/MapServer",
				"opacity": 0.35,
				"layerIds": [0]
			},
			{
				"id": "LEGEND_LAYER",
				"type": "dynamic",
				"url": "https://gis-gfw.wri.org/arcgis/rest/services/legends/MapServer",
				"visible": false,
				"opacity": 0,
				"layerIds": []
			},
			{
				"id": "USER_FEATURES",
				"type": "graphic",
				"visible": true}]}};
    const gfwLib = new MapBuilderLoader({ el: 'root', config: config});
  </script>
</html>

```
