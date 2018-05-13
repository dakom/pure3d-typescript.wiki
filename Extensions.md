Extensions go through three general phases:

1. Load data assets

In Gltf-Parse-Data: GLTF_PARSE_LoadDataAssets()

Via a chained call at the end. A noop should return `Future.of(coreData)`

2. Create data from assets

In Gltf-Parse-Data: GLTF_Parse_CreateData()

Could check if assets exist or any other logic

Gets GltfData and would typically do nothing other than append an object to its `extensions`, however it is possible to add additional attributes, textures, etc. into the core data as well.

If so, add to the data.extensions object

3. Create scene settings

In Gltf-Bridge : getOriginalScene() OR Gltf-Parse-Nodes : GLTF_PARSE_getNodes()

Depends on if extension applies to scene as a whole, or per-node

_NOTE: The proprietary IBL extension goes through all these currently and can serve as an example_