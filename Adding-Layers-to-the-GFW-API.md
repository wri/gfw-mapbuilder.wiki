# Adding Layers to the GFW API

MapBuilder stores its layer configurations in the GFW API so they can be centrally managed and reused across applications. This document provides a high-level overview of how to create and update datasets and layers through the API.

> **Related:** This page covers the API requests for creating and updating layers. For the account/token prerequisites and how a layer created here is referenced inside a MapBuilder config (via `type: "remoteDataLayer"` and its `uuid`), see the [remoteDataLayer section of the Layers page](https://github.com/wri/gfw-mapbuilder/wiki/Layers#remotedatalayer).

## Prerequisites

Before creating a layer, you must:

- **Obtain an API account and a bearer token.** Reach out to the GFW team admin to request access.
- **Create a dataset.** Every layer in the API is connected to a dataset, so the dataset must exist before the layer can be created.

## 1. Create a Dataset

Datasets are created with a `POST` request.

**Documentation:** https://resource-watch.github.io/doc-api/reference.html#creating-a-dataset

**Example request body:**

```json
{
  "dataset": {
    "name": "Forest carbon removals",
    "application": ["forest-atlas"],
    "connectorType": "wms",
    "provider": "wms",
    "connectorUrl": "https://tiles.globalforestwatch.org/gfw_forest_carbon_gross_removals/v20220309/tcd_{tcd}/{z}/{x}/{y}.png"
  }
}
```

Once the dataset is created, copy its `id` — you will need it to create the layer.

## 2. Create a Layer

Layers are created with a `POST` request to the dataset's layer endpoint.

**Documentation:** https://resource-watch.github.io/doc-api/reference.html#creating-a-layer

**Endpoint:**

```
POST https://api.resourcewatch.org/v1/dataset/{dataset_id}/layer
```

**Headers:**

- `Content-Type: application/json`
- `Authorization: Bearer {token}`

**Payload fields:**

| Field          | Type       | Description                                                                                       |
| -------------- | ---------- | ------------------------------------------------------------------------------------------------- |
| `name`         | `string`   | Name of the layer.                                                                                |
| `description`  | `string`   | Description of the layer.                                                                          |
| `application`  | `string[]` | List of applications the layer will be used in.                                                   |
| `layerConfig`  | `object`   | Layer configuration in JSON. Follow the guidelines in the [MapBuilder wiki](https://github.com/wri/gfw-mapbuilder/wiki). |
| `legendConfig` | `object`   | Legend configuration. Several legend types are supported — see the [legend documentation](https://github.com/wri/gfw-mapbuilder/wiki/Legends). |

**Example request body:**

```json
{
  "name": "Forest carbon gross removal",
  "application": ["forest-atlas"],
  "layerConfig": {
    "metadata": "https://api.resourcewatch.org/v1/gfw-metadata/gfw_forest_carbon_gross_removals",
    "id": "WRI_FOREST_CARBON_GROSS_REMOVALS",
    "type": "image",
    "url": "https://tiles.globalforestwatch.org/gfw_forest_carbon_gross_removals/v20220309/tcd_{tcd}/{z}/{x}/{y}.png",
    "technicalName": "wri_forest_carbon_gross_removals",
    "colormap": [
      [1, 0, 179, 0]
    ],
    "inputRange": [30, 101],
    "outputRange": [1],
    "opacity": 0.8,
    "label": {
      "en": "Forest carbon gross removals",
      "fr": "Couvert arboré",
      "es": "Cobertura arbórea",
      "pt": "cobertura arbórea",
      "id": "Tutupan Pohon",
      "zh": "森林覆盖",
      "ka": "ხე საფარი"
    },
    "sublabel": {
      "en": "(2020, 10m, Africa and Latin America)",
      "fr": "(2000, 30 m, mondiale, Hansen/UMD/Google/USGS/NASA)",
      "es": "(2000, 30 m, global, Hansen/UMD/Google/USGS/NASA)",
      "pt": "(2000, 30 m global, Hansen/UMD/Google/USGS/NASA)",
      "id": "(2000, 30m global, Hansen/UMD/Google/USGS/NASA)",
      "zh": "(2000年, 30米 全球覆盖, 汉森/马里兰大学/谷歌/美国地质测量局(USGS)/美国宇航局(NASA))",
      "ka": "(2000 წ, 30მ გლობალური, Hansen/UMD/Google/USGS/NASA)"
    }
  },
  "legendConfig": {
    "name": {
      "en": "Forest carbon gross removals",
      "fr": "Couvert arboré",
      "es": "cobertura arbórea",
      "pt": "cobertura arbórea",
      "id": "Tutupan Pohon",
      "zh": "森林覆盖",
      "ka": "ხე საფარი"
    },
    "type": "basic",
    "items": [{
      "outlineColor": "#555555",
      "color": "#2DBC27",
      "name": {
        "en": "Forest carbon gross removals",
        "fr": "Couvert arboré",
        "es": "cobertura arbórea",
        "pt": "cobertura arbórea",
        "id": "Tutupan Pohon",
        "zh": "森林覆盖",
        "ka": "ხე საფარი"
      }
    }]
  },
  "interactionConfig": {},
  "applicationConfig": {
    "analysisConfig": []
  },
  "staticImageConfig": {}
}
```

## 3. Update a Layer

Existing layers are updated with a `PATCH` request, using the same headers and body as creation with your modifications applied.

**Documentation:** https://resource-watch.github.io/doc-api/reference.html#updating-a-layer

**Endpoint:**

```
PATCH https://api.resourcewatch.org/v1/dataset/{dataset_id}/layer/{layer_id}
```
