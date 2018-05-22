Various helpers and utility functions are exported to make working with the data a bit more efficient or easier. Conceptually, these aren't part of the core engine- rather they are like sugar or shortcuts over working with the data the engine expects.

### Gltf_updateShaderKey()

Like `GltfBridge.updateShaderKeys`, but only on a single primitive and returns a new primitive (it's up to the caller to mix this into `GltfScene`)