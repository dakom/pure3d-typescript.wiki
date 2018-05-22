`GltfBridge` is the transition point between the internal library and the outside world. See the [interface itself](https://github.com/dakom/pure3d/blob/master/src/lib/types/gltf/Gltf-Bridge.ts#L13) for exact typing, what follows is the reason why and where comes into play

## Init/Load

The typical pipeline is `loadFile -> loadAssets -> start`. These are separated to allow for use-cases where we might already have some gltf data in memory, and to keep the code separated by concern.

There is a convenience method to call all 3 via `gltf_load()` which is not part of `GltfBridge`, and rather returns a new `GltfBridge` after everything is loaded.

### loadFile()

Loads a `GLTF` File, but not all the associated data in that file

### loadAssets()

Loads all the associated data in the loaded GLTF (i.e. result of loadFile), but does not initialize it

### start()

Initializes all the loaded assets/file and creates the internal `GltfData` etc.

## Tick

### renderScene

The main workhorse for output - this renders the given `GltfScene`, using the bridges internal `GltfData` etc.

### updateShaderConfigs()

Will recursively step through each primitive and update its shader config by calling both the core method and each extensions `runtimeShaderConfig` method. This is usually super fast so it _can_ be called every tick but it's not always needed, therefore it's up to the caller to either skip it or call it every tick.

This will automatically update the `shaderKey` values, so `updateShaderKeys()` should _not_ be called after this method.

### updateShaderKeys()

Since `shaderConfig` can be set manually on each primitive, without going through the entire `updateShaderConfigs()` loop, the lookup keys must be updated too. `updateShaderKeys()` does this for every primitive

## Data Retrieval

### getOriginalScene()

This is usually called to kick off a render cycle. Retrieves a Pure3D scene based on the original loaded data

### getOriginalCameras()

Same as above but just the cameras

### getAllNodes()

Typically _not_ called (rather get nodes via scene) but can be used externally to get the original loaded nodes without differentiating by node type etc.

### getData()

Convenience method to inspect the `GltfData` from the outside caller.

### renderer

Convenience to get the renderer that was used to create the bridge.
