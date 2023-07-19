The style JSON's created with MapStyler can be used to style the data in openlayers using the [`ol-mapbox-style`](https://github.com/openlayers/ol-mapbox-style) library


### Code example

```
import { stylefunction } from "ol-mapbox-style";

const source = new OGCVectorTile({
  url: <url>,
  format: new MVT(),
});
const vectorLayer = new VectorTileLayer({
  source: source,
});

stylefunction(vectorLayer, styleJSON, 'buidlings'

```