Attribute locations are manually set in order to allow uploading data as a separate step from the shader, as well as re-using attribute data across different shaders that would have otherwise given different indexes.

If using other shaders with Gltf, attributes must _also_ be set manually otherwise they will conflict with gltf.

This is simple - just append the new variable names to the `renderer.globalAttributeLocations` list _before_ creating the shader.