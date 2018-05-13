Extensions must satisfy the `GLTF_PARSE_Extension` interface. See the interface itself for exact typing, what follows is the reason why and where comes into play:

1. loadAssets

If the extension needs external files - json, textures, etc., this happens at the same part of the pipeline as the main Gltf file loading. There's almost never a need to write to anywhere other than the `GltfDataAssets.extensions[name]` object. This happens immediately after the core `GltfDataAssets` is loaded.

2. createData

Appends the `GltfData` with extension-specific data, derived from the `GltfDataAssets`. There's almost never a need to write to anywhere other than the `GltfData.extensions[name]` object. This happens immediately after the core `GltfData` is created.

3. createScene

Typically this is only used for items that are defined in the `GltfScene` itself. Similar to the scene itself, the data must be simple primitives. This happens when `GltfBridge` is requested to create a scene.

4. createNode

Similar to `GltfScene`, but per-node, and it happens at original parsing time.

5. marshallScene

TODO

6. unmarshallScene

TODO
