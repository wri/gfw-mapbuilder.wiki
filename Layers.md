A layer group contains a list of layers. Each layer group must include at least one layer, and the order at the layer level specifies how layers are organized within their group. Each layer must include a unique layer ID.

The table below outlined the available value attribute pairs for layers.

*Property* | *Explanation* | *Data type*|*Example*
| ------------- |:-------------:| -----:|
| "id":| Unique layer id | *string* |`"id": "GLAD",`
| "type":| Type of layer. Currently, the following layer types are supported<ul><li>tiled</li><li>webtiled</li><li>image</li><li>dynamic</li><li>feature</li><li>graphic</li><li>glad</li><li>terra</li></ul>     |*string* |`"type": "dynamic",`


