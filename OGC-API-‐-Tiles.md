Currently in development

To include:
- Vector tile layers can include mulitple vector_layers which are shown in the tilejson. Currently we don't support multi layered vector tiles due to implemetnation complexity. (include solution)
- The tilejson has an attribute for geometry_type which defines the type of geomtries that are included in the vector layer. This geometry type is currently required for initializing the default style. This style is different for every geometry type. In some cases the geomtry type is missing and as a result the app will fail to load the vectortile. A possible solutions would be to detect a missing geometry_type in the tilejson and dynamically add additional input values. 