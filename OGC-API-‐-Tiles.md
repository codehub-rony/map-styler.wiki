
The OGC VectorTile URL should be a tilejson url

[TO DO] Write docs

To include:
- Only single layer vector tiles are supported 
- The provided tilejson should include an attribute with `geometry_type`. In many cases the value is missing. Currently the app will give an error. It next version the user will be prompted to manually select the geometry type. 