Extensions should supply the following functions (with the naming specific to each extension):

1. GLTF_PARSE_loadDataAssets

Loads the assets required - json, textures, etc. returns a Future of `GltfDataAssets` where the new assets are set - usually via mixing a new object into the `extensions` object of `GltfDataAssets`

2. GLTF_PARSE_createData

Uses the assets to setup any required data. Returns a new GltfData object where the new data is set - usually via mixing in a new object into the `extensions` object of `GltfData`

3. GLTF_createScene

Gets the `GltfData`, the original scene from the GLTF, and a `GltfScene` and returns a new `GltfScene`. This is called upon initial scene creation via the `GltfBridge`. The new data is set in the scene - in this case it may be via setting data at _any_ level, and often the nodes themselves are modified (in essence, replacing the `extensions` setting in the original nodes)

4. GLTF_createNode

Gets the original GLTF, the original node from the GLTF, and the current `GltfNode`. Expects a new `GltfNode` to be filled in
