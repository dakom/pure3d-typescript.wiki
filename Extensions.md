Extensions must satisfy the `GLTF_PARSE_Extension` interface. See the [interface itself](https://github.com/dakom/pure3d/blob/master/src/lib/types/gltf/extensions/Gltf-Extensions-Types.ts#L17) for exact typing, what follows is the reason why and where comes into play.

Note that as of now, code for extensions must be built-in. Arbitrary extensions cannot be added on the fly (though this might change in the future)

## Setting Pure3D Scene/Nodes

The following functions are all about extracting the info from the GLTF `extensions` object (on nodes or scenes or root), and injecting it (with proprietary formatting) into the Pure3D Scene/Nodes objects so that the core pipeline does not need to hunt through the original GLTF at all.

Similarly, keep in mind that the `data` object cannot be passed over the wire - so for extensions to be usable where things are marshalled (wasm, workers, etc.) - the info must be on the pure3d scene, not original data.

### loadAssets()

If the extension needs external files - json, textures, etc., this happens at the same part of the pipeline as the main Gltf file loading. There's almost never a need to write to anywhere other than the `GltfDataAssets.extensions[name]` object. This happens immediately after the core `GltfDataAssets` is loaded.

### createData()

Appends the `GltfData` with extension-specific data, derived from the `GltfDataAssets`. There's almost never a need to write to anywhere other than the `GltfData.extensions[name]` object. This happens immediately after the core `GltfData` is created.

### createScene()

Typically this is only used for items that are defined in the `GltfScene` itself. Similar to the scene itself, the data must be simple primitives. This happens when `GltfBridge` is requested to create a scene.

### createNode()

Similar to `GltfScene`, but per-node, and it happens at original parsing time.

## Dynamic Shader Generation

The following are all about allowing extensions to modify the shaders, either at init or runtime.

`GltfShaderConfig` is an object that sits on each primitive and is used to signal that a shader requires re-generation.

In other words, if `GltfShaderConfig` has changed for any given primitive between ticks, then a new shader will be compiled.

### initialShaderConfig()

Appends the `GltfShaderConfig` option with custom shader config info. Only called once at init.

### runtimeShaderConfig()

Appends the `GltfShaderConfig` option with custom shader config info. Called at init, and then whenever `GltfBridge.updateShaderConfigs()` is called

### shaderSource()

Appends vertex and fragment shader sources, with the given config. Usually two techniques are used:

1. Generating `ifdefs`
2. Replacing placeholders (like `%LIGHTING_VARS%`)

Both of these require that the original shader code be written with these in place (in other words the original glsl shader code in pure3d must be written as so-called uber-shaders with the extension code opted-in via these techniques)

## Marshalling (TODO)

The following are to allow the extensions to be marshalled

5. marshallScene

TODO

6. unmarshallScene

TODO
